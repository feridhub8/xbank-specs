# Proposal

## Why

Every XBank service stores its data in PostgreSQL, so the database server has to run before the first service can. It is the first tool in `xbank-infrastructure` and sets the layout that later tools follow.

## What Changes

- Add PostgreSQL to `xbank-infrastructure`: its Docker setup in `postgres/` and a root `docker-compose.yml` that includes it.
- Make the server reachable at `postgres:5432` inside `xbank_network` and at `localhost:5433` on the host machine.
- Keep its data in a named volume.
- Read the admin user and password from `postgres/.env`, which is not committed.
- Add automated tests in `tests/`, run as containers.
- Document starting, stopping, and testing in `README.md`.
- Remove the rule that every container has a memory limit from `openspec/config.yaml` in `xbank-specs`. This edit is already made and is committed with this change.

Out of scope: service databases and their users, and the `postgres-init` container that will create them. Both arrive with the first service database.

## Capabilities

### New Capabilities

- `database-server`: the shared PostgreSQL server: where it can be reached, who can connect, and how long its data lasts.

### Modified Capabilities

None.

## Impact

- **`xbank-infrastructure`**: new `docker-compose.yml`, `postgres/`, and `tests/`; updated `README.md`.
- **`xbank-specs`**: one line in `openspec/config.yaml`.
- **Host machine**: port 5433 is used. Port 5432 is left to other projects.
- **Requires**: the external Docker network `xbank_network`.
