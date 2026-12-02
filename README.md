# DeployGuard (deploy-cli)

[![CI](https://github.com/mitchee30/deploy-rollback-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/mitchee30/deploy-rollback-cli/actions/workflows/ci.yml)

`deploy-cli` is a small C++17 command-line tool that runs a deploy script and, if anything goes wrong, runs a rollback script. "Wrong" covers a script that exits non-zero, crashes, hangs, gets Ctrl+C'd, or deploys something that then fails its health check. If `deploy-cli` itself gets killed halfway through (`kill -9`, power loss), the next run notices and rolls the half-done deployment back first.

It's meant for a CI pipeline or release script on a single Linux or macOS machine. The exit code tells the caller what happened.

## Try it

```bash
scripts/build.sh
scripts/demo.sh
```

The demo installs v1.0, deploys v1.1 (works), then deploys v2.0, which starts but fails its health check with a database schema error. Shortened output of the last step:

```text
[deploy.sh] v2.0 is running
[app v2.0] FATAL ERROR: Database schema mismatch! (column 'avatar_url' is missing in table 'users')
[WARN]    Health check failed (attempt 1/3); retrying in 1s.
...
[ERROR]   Health check failed after 3 attempt(s).
[WARN]    Rolling back: the health check failed.
[rollback.sh] rollback complete: version 1.1 is running and healthy
-> deploy-cli exit code: 1
```

## Exit codes

| Code | Meaning | Target is now |
|---|---|---|
| 0 | deployed (and passed the health check, if there is one) | on the new version |
| 1 | deploy failed / timed out / was cancelled / failed the health check, and the rollback worked | on the old version |
| 2 | the rollback failed every attempt, or the state file is corrupt | unknown, someone needs to look |
| 3 | nothing was done: bad config, a missing or non-executable hook, or another run holds the lock | unchanged |

## How it works

1. Take an exclusive `flock()` on the target, so two runs can't deploy to it at once.
2. If a state file from an earlier run is still there, that run died. Run its rollback first.
3. Check the target exists and the hooks are executable.
4. Write `INSTALLING` to the state file, then run the deploy hook.
5. Run the health check (a few attempts).
6. Success: delete the state file, exit 0. Failure: write `ROLLING_BACK`, run the rollback hook (retried a few times), exit 1, or 2 if it keeps failing.

`deploy-cli` never copies files itself. It only decides when the hooks run, makes sure they can't hang forever, and keeps enough state on disk to finish an interrupted job. [docs/DESIGN.md](docs/DESIGN.md) explains the details (atomic state file, process groups, signals).

## Usage

```text
deploy-cli --config <deploy.yaml> [options]
deploy-cli --path <target_dir> [options]      # uses the hooks in ./scripts/

  -c, --config <file>      YAML config
  -p, --path <dir>         target directory
  -t, --timeout <seconds>  time limit per deploy/rollback run (0 = none)
      --log-file <file>    log file (default deploy_guard.log, "" = off)
      --report <file>      write a JSON summary of the run
  -n, --dry-run            check everything, run nothing
  -h, --help
  -V, --version
```

Example `deploy.yaml` (only `target_path`, `deploy` and `rollback` are required, the rest show the defaults):

```yaml
deployment:
  target_path: "./test_app_target"
  scripts:
    deploy: "./scripts/deploy.sh"
    rollback: "./scripts/rollback.sh"
    health_check: "./scripts/health_check.sh"
  timeout_seconds: 600
  health_check_timeout_seconds: 30
  health_check_attempts: 3
  health_check_interval_seconds: 2
  rollback_attempts: 3
  rollback_retry_interval_seconds: 5
  kill_grace_seconds: 5      # SIGTERM, then SIGKILL after this many seconds
```

### Hooks

A hook is any executable. It gets the absolute target path as `$1` and these environment variables:

- `DEPLOYGUARD_PHASE`: `deploy`, `health_check` or `rollback`
- `DEPLOYGUARD_TARGET`: same as `$1`
- `DEPLOYGUARD_RUN_ID`: one id per deployment, also used when a later run recovers it
- `DEPLOYGUARD_BACKUP_DIR`: where the deploy hook can keep a backup for the rollback hook
- `DEPLOYGUARD_ATTEMPT`: attempt number for health checks and rollbacks

stdin is `/dev/null`, and each hook runs in its own process group so a timeout can kill everything it started.

A rollback hook has to work no matter how far the deploy hook got, and it has to be safe to run more than once. The bundled `scripts/deploy.sh` and `scripts/rollback.sh` show one way: the deploy hook only touches the target after a full backup is in place (copy to a temp dir, then rename), and it tags the backup with the run id so the rollback only restores the right one.

### JSON report

`--report result.json` writes the outcome, exit code, reason, run id and every hook run with its result and duration. It's written for every outcome, including bad config, so a pipeline can read it instead of parsing logs.

## Build and test

Needs a C++17 compiler and CMake 3.16+. yaml-cpp and doctest are downloaded by CMake.

```bash
scripts/build.sh                 # or: cmake -S . -B build && cmake --build build
cd build
ctest --output-on-failure        # everything, about 30 s
ctest -L unit                    # 164 doctest unit tests
ctest -L integration             # 6 bash suites that run the real binary
```

The integration tests cover the important cases end to end: `kill -9` in the middle of a deploy and of a rollback, two runs at once, Ctrl+C / SIGTERM, timeouts, and the demo. Line coverage of `src/` is about 90%. CI runs GCC and Clang on Linux, Clang on macOS, an ASan/UBSan build, shellcheck and the demo.

Install with `cmake --install build --prefix /usr/local`.

## Layout

```text
include/deployguard/   one header per component (deploy_controller.h is the state machine)
src/                   implementations and main.cpp
tests/                 unit tests and tests/integration/
scripts/               demo hooks, demo.sh, build.sh
releases/              demo app versions v1.0, v1.1, v2.0
docs/DESIGN.md         design notes
```

## Limitations

- Single machine only, it's not a distributed deploy system.
- `flock()` isn't reliable on network file systems like NFS, so keep targets on a local disk.
- Linux and macOS only.
- It can only be as good as your rollback hook. It makes sure the hook runs when it should, not that the hook restores everything.

## License

MIT
