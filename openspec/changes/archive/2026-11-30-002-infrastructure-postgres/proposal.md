# Proposal

## Why

Keycloak (next change) and later services need databases. XBank has no database server yet.

## What Changes

- In `xbank-infrastructure`: `postgres/` folder with the PostgreSQL docker setup, and a root `docker-compose.yml` that includes it.
- No databases besides the server default; each consumer adds its own database in its own change.
- `tests/` folder whose tests run as a container with docker compose and check the setup.

## Capabilities

### New Capabilities
- `database-server`: the shared PostgreSQL server and the databases it provides to XBank components.

### Modified Capabilities

None.

## Impact

- Docker: external network `xbank_network`, a named volume for PostgreSQL data, host port 5432 (for services started from the IDE).
- Secrets come from `postgres/.env` (never committed); `.env.example` lists the keys with empty values.
