# Design notes

Why `deploy-cli` works the way it does. The README covers usage.

## Goal

Whatever goes wrong during a deployment on one machine, the target should end up on the new version (exit 0) or back on the old one (exit 1). If neither works, say so clearly (exit 2) and let the next run pick up where this one stopped.

Out of scope: copying files, remote machines, multiple hosts. That belongs in the hook scripts or a bigger system. Keeping `deploy-cli` to control flow keeps it small enough to reason about.

## Components

Each one has its own header in `include/deployguard/` and its own unit tests.

- `DeployController`: the state machine (lock, recover, pre-flight, deploy, health check, commit or roll back)
- `ProcessManager`: runs one hook (fork/exec, output, timeout, cancel)
- `StateStore`: reads and writes the crash-recovery state file
- `FileLock`: one deployment per target at a time
- `ConfigParser`, `ArgumentParser`: YAML and command line into a checked `Config`
- `Logger`, `signals`, `report`

`DeployController` gets its logger and process manager through the constructor, so tests can run it against tiny throwaway scripts.

## State file

Only two states are ever written: `INSTALLING` and `ROLLING_BACK`. No file means stable. The state is written before the hook starts and deleted only after it succeeds, so if the process dies at any point, the file says "something may be half done".

The file also records which rollback hook to use and the run id:

```
INSTALLING
rollback=/srv/hooks/rollback.sh
run_id=20261124T054012Z-4242-1
pid=4242
updated_at=2026-11-24T05:40:12Z
```

Recovery uses the recorded hook, not whatever `deploy.yaml` says now. People often edit the config after a crash, and a different rollback hook might not know how to undo what the dead run did. If they differ, `deploy-cli` warns. If the recorded hook is gone, it exits 2 instead of guessing.

A failed rollback is retried a few times (default 3, 5 s apart) before giving up, since rollbacks often fail for temporary reasons like a port that isn't free yet. That's only safe because rollback hooks have to be idempotent anyway.

Writing the file safely:
1. write `state.tmp` and `fsync()` it
2. `rename()` it over `state` (atomic: a reader sees the old file or the new one, never half of each)
3. `fsync()` the directory so the rename survives a power cut

On macOS `fsync()` only reaches the drive's cache, so it uses `fcntl(F_FULLFSYNC)`. A state file that can't be read is an error (exit 2). Treating it as "nothing was going on" could skip a rollback that was needed.

The file sits next to the target (`/srv/.deploy_guard_app.state` for `/srv/app`), not inside it, because a deploy hook may delete or replace the whole target directory.

## Lock

Recovery assumes a leftover `INSTALLING` means the earlier run is dead. That's only true if no other run is alive. Version 0.1 had no lock, and a second run started during a slow deployment would "recover" it and roll it back underneath the first one.

Now every run takes an exclusive `flock()` first. The kernel releases a `flock()` lock when the process exits for any reason, including SIGKILL, so "I got the lock and the state says INSTALLING" really means the other run is gone. I looked at a PID file (PIDs get reused) and an `O_EXCL` lock file (it survives a crash and blocks every later run until someone deletes it). Both break in exactly the crash case.

The lock file is opened with `O_CLOEXEC`, otherwise a daemon started by the deploy hook would inherit it and keep the target locked forever. It's never deleted, so two processes can't end up locking two different files with the same name.

## Backups (done by the hooks)

`deploy-cli` doesn't copy files, but the bundled hooks follow one rule: don't touch the target until a complete backup exists (copy to `backup.tmp`, then `mv` to `backup`). So if a backup exists it's complete, and if it doesn't, the target wasn't changed.

A leftover backup from an older deployment would be a problem, since recovery could restore it and go back two versions. Two things prevent that: `deploy-cli` deletes the backup dir before writing `INSTALLING`, and the demo hooks tag each backup with the run id so the rollback only restores its own.

## Running hooks

- `fork` + `execvp`, no shell. The target path is just `argv[1]`, so a name like `x'; rm -rf / #` is an odd directory name, not a command. `system()` would run it.
- Wait for the child, not for EOF. Output is read with `poll()` while `waitpid(WNOHANG)` is checked every 50 ms. A deploy script that starts a daemon passes our pipes on to it, so waiting for EOF would block as long as the daemon lives.
- Own process group. The child calls `setpgid(0, 0)` (the parent does too, to avoid a race), so on timeout or cancel `kill(-pgid, ...)` reaches the script and everything it started: SIGTERM, then SIGKILL after `kill_grace_seconds`.
- Separate time limits: deploy and rollback get `timeout_seconds` (600), each health check gets `health_check_timeout_seconds` (30). With one limit, a hung health check would cost 3 x 10 minutes.
- "Couldn't start" vs "exited 127": a close-on-exec pipe sends `errno` back if `execvp()` fails. If exec works, the pipe just closes.
- stdin is `/dev/null`, extra file descriptors are closed, SIGPIPE is reset to default and the signal mask is cleared before exec.

## Signals

- The handlers for SIGINT, SIGTERM and SIGHUP only store the signal number in a `volatile sig_atomic_t`. The main loop checks it, stops the hook and rolls back.
- No `SA_RESTART`, so a blocking `poll()` returns right away with `EINTR`.
- If SIGINT or SIGHUP was already ignored at startup (that's what `nohup` does), it stays ignored. Otherwise closing a terminal could cancel a deployment someone deliberately put in the background.
- The rollback itself is never cancelled. Stopping it halfway is the worst possible state. If someone uses `kill -9` anyway, the state file still says `ROLLING_BACK` and the next run continues it.
- SIGPIPE is ignored so `deploy-cli ... | head` can't kill it mid-deployment.

## Exit codes

The exit code is what the pipeline sees, so each code answers "what state is the target in?" rather than "what went wrong?". Version 0.1 returned 1 for config errors too, which looked the same as "deployed and rolled back". That's why 3 exists.

## Logs and report

The log file has every line from `deploy-cli` and the hooks (stdout and stderr) with a millisecond timestamp. It rotates to `<file>.1` at 10 MiB. `--report` writes a JSON summary, atomically, for every outcome.

## Testing

- 164 doctest unit tests. Each test gets its own temp directory with small `/bin/sh` scripts, so `ctest -j` can run them in parallel. They cover the state machine, process handling (timeouts, process group kills, exec errors, fd inheritance) and the parsers.
- 6 bash integration suites that run the real binary. Some things only show up there: exit codes, real signals, and the kernel releasing the lock of a process that was SIGKILLed mid-deploy.
- The whole suite also runs under ASan + UBSan in CI.
- Coverage is about 90% of `src/`. Most of what's missing is error handling for failing system calls and the child side of `fork()`, which gcov can't record.
- Not tested: a real power cut (the fsync order is reasoned about, not tested) and network file systems.

## Limitations / ideas

- Single machine, and `flock()` isn't reliable on NFS
- No overall deadline for a run, only per-hook limits
- Run ids are unique per machine, not globally
- Retries use a fixed interval; exponential backoff would be better for flaky networks
