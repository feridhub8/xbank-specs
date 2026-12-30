# Tasks

All paths are relative to `xbank-ms-customer`, which sits next to `xbank-specs`.

## 1. Image

- [x] 1.1 Add the two-stage `Dockerfile` from `design.md` and a `.dockerignore` with `build/`, `.gradle/`, `.git/`, `.idea/`, `.claude/`, `graphify-out/`, and `tests/`; verify `docker build .` succeeds and the image runs as the user `app`

## 2. Environments

- [x] 2.1 Add `docker-compose.yml` with `ms-customer` and `docker-compose.dev.yml` with `ms-customer-dev` as described in `design.md`; verify both start together after `xbank_network` is checked, their logs show the profiles `prod` and `dev`, and `docker port` lists nothing for either
- [x] 2.2 Add `tests/docker-compose.yml` and `tests/connection.sh` covering scenarios "Prod service answers on the network" and "Dev service answers on the network"; verify `docker compose -f tests/docker-compose.yml run --rm tests` exits with 0 while both run, and fails while dev is stopped
- [x] 2.3 Document in `README.md` the `xbank_network` requirement, a table of the local, dev, and prod environments, the commands to start and stop dev and prod and to run the tests, and the `--remove-orphans` warning; verify each documented command runs as written

## 3. Integration check

- [x] 3.1 Verify that `./gradlew build` still passes, that `xbank-postgres-1` is still running, and that `git status --short -uall` lists only `README.md`, `Dockerfile`, `.dockerignore`, the two compose files, and the two files in `tests/`

## Workflow follow-up

- After review and approval, commit `xbank-ms-customer`; push it after a separate approval.
- Archive the change with `/openspec-archive-change`, then commit `xbank-specs` with approval.
