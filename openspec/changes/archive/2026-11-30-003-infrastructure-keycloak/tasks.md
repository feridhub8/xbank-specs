# Tasks

## 1. Keycloak database

- [x] 1.1 Add idempotent `postgres-init` one-shot service and `postgres/init/01-keycloak.sh`, `KEYCLOAK_DB_PASSWORD=` in `postgres/.env.example`; extend `tests/postgres.sh` with the keycloak user check; verify tests pass on the existing 002 volume (no `down -v`) and on a fresh one

## 2. Keycloak

- [x] 2.1 Add `keycloak/docker-compose.yml` (pinned tag, `start --import-realm`, DB settings, health enabled, depends on healthy postgres, port 8080), `.env.example` with empty keys, and empty `xbank` / `xbankDev` realm files; add it to root `include:`; verify `docker compose config` succeeds
- [x] 2.2 Add `tests/keycloak.sh` covering: health ready, discovery document for `xbank` and `xbankDev`, 404 for an unknown realm, admin token from `master` with `.env` credentials; verify the tests pass
- [x] 2.3 Verify restart: `docker compose down` (no `-v`), `up -d`, all tests pass again; update README
- [x] 2.4 Stop for review; commit and push after approval

## Workflow follow-up

- Archive the change in xbank-specs and commit it.
