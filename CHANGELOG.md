# Changelog

## 0.4.0

- Crash recovery now uses the rollback hook and run id recorded by the run that died, not the current config. Exits 2 if that hook no longer exists.
- Hooks get `DEPLOYGUARD_RUN_ID`, and `$1` is always the absolute target path.
- Failed rollbacks are retried (`rollback_attempts`, `rollback_retry_interval_seconds`).
- Separate timeout for health checks (`health_check_timeout_seconds`).
- `kill_grace_seconds` sets the delay between SIGTERM and SIGKILL.
- `--report <file>` writes a JSON summary.
- Log file rotates at 10 MiB.
- `cmake --install`, dependencies pinned to commits.
- Demo hooks tag backups with the run id.

## 0.3.1

- More unit tests (134 total), coverage job in CI (89%).
- Small clang-tidy fixes.

## 0.3.0

- Demo hooks: atomic backups, hidden files included, empty target dirs work, pid file instead of `pkill -f`, app fully detached so it doesn't die from SIGPIPE.
- Health check moved into its own hook so it can be retried. v2.0 now starts but fails its health check. Added v1.1 and `scripts/demo.sh`.
- `deploy-cli` deletes an old backup before writing `INSTALLING`.
- 6 integration test suites, CI on GCC/Clang/macOS with ASan + UBSan and shellcheck.
- Added `docs/DESIGN.md`.

## 0.2.0

- Fixed the CI build (yaml-cpp 0.8.0 -> 0.9.0).
- `flock()` per target: a second run gets exit 3 instead of rolling back the first one.
- Per-hook timeout; hooks run in their own process group.
- Ctrl+C / SIGTERM / SIGHUP cancel and roll back.
- Pre-flight checks, new exit code 3.
- Atomic, fsync'd state file next to the target.
- Optional health check, `--dry-run`, `--timeout`, `--log-file`.
- Split into one header per component; 107 unit tests.

## 0.1.0

- First version: runs `deploy.sh`, runs `rollback.sh` if it fails, keeps an `INSTALLING`/`ROLLING_BACK` state for crash recovery, YAML config, exit codes 0/1/2.
