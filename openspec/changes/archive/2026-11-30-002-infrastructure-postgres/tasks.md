# Tasks

## 1. PostgreSQL

- [x] 1.1 Add `postgres/docker-compose.yml` (pinned tag, `xbank_network`, named volume, port 5432, `pg_isready` healthcheck), `.env.example` with empty keys; add root `docker-compose.yml` with `include:`; verify `docker compose config` succeeds
- [x] 1.2 Add `tests/docker-compose.yml` runner and `tests/postgres.sh` covering: server accepts connections, wrong password is refused, data present; verify the tests pass against a fresh stack
- [x] 1.3 Verify restart: `docker compose down` (no `-v`), `up -d`, tests pass again; document start, stop, test and restart in README
- [x] 1.4 Stop for review; commit and push after approval

## Workflow follow-up

- Archive the change in xbank-specs and commit it.
