# Tasks

Paths in groups 1 and 2 are relative to `xbank-infrastructure`, which sits next to `xbank-specs`.

## 1. PostgreSQL server

- [x] 1.1 Create `postgres/docker-compose.yml` as described in `design.md` (image `postgres:18.7`, `env_file`, port `127.0.0.1:5433:5432`, volume `postgres_data`, health check, restart policy, external network `xbank_network`), `postgres/.env.example` with empty `POSTGRES_USER` and `POSTGRES_PASSWORD`, and the root `docker-compose.yml` that includes it; verify `docker compose config --quiet` succeeds once `postgres/.env` exists
- [x] 1.2 Create the local `postgres/.env` with a generated password; verify `git check-ignore postgres/.env` matches it
- [x] 1.3 Check that `xbank_network` exists, creating it if missing, and start the server; verify `docker compose up -d --wait` reports it healthy
- [x] 1.4 Document in `README.md` how to create `postgres/.env`, start and stop the server, and connect from a container and from the host, with the warnings about `down -v` and changing the password; verify each documented command runs as written, except `down -v`

## 2. Tests

- [x] 2.1 Add `tests/persistence.sh` and the `persistence-write` and `persistence-read` services in `tests/docker-compose.yml`; verify scenario "Container is replaced" passes, and fails when the volume path is temporarily changed
- [x] 2.2 Add `tests/connection.sh` and the `tests` service covering scenarios "Container connects with the admin credentials", "Connection through the host port", and "Wrong password"; verify `docker compose -f tests/docker-compose.yml run --rm tests` exits with 0
- [x] 2.3 Document in `README.md` how to run the tests and clean up after them, with the `--remove-orphans` warning; verify the clean-up leaves the server running and the `xbank_postgres_data` volume in place

## 3. Integration check

- [x] 3.1 Verify that `git status --short -uall` in `xbank-infrastructure` lists only `README.md`, `docker-compose.yml`, `postgres/docker-compose.yml`, `postgres/.env.example`, and the three files in `tests/`
- [x] 3.2 Verify that `openspec validate 004-postgres --strict` passes and that `openspec/config.yaml` in `xbank-specs` no longer mentions a memory limit

## Workflow follow-up

- After review and approval, commit `xbank-infrastructure`; push it after a separate approval.
- Archive the change with `/openspec-archive-change`, then commit `xbank-specs` with approval.
