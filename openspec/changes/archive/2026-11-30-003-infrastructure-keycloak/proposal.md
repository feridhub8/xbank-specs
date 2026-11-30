# Proposal

## Why

xbank-ms-auth needs an identity provider for registration and login, with dev and prod separated by realm.

## What Changes

- In `xbank-infrastructure`: `keycloak/` folder with the Keycloak docker setup, included in the root `docker-compose.yml`.
- New `keycloak` database and dedicated `keycloak` user on the PostgreSQL server from 002-infrastructure-postgres; Keycloak stores its data there.
- Two empty realms imported on startup: `xbank` (prod) and `xbankDev` (dev and local). Clients, roles and users come with the auth changes.
- Keycloak tests added to `tests/`.

## Capabilities

### New Capabilities
- `identity-provider`: the Keycloak instance and its per-environment realms.

### Modified Capabilities
- `database-server`: adds the `keycloak` database and user.

## Impact

- Docker: host port 8080 (for services started from the IDE).
- Secrets come from `keycloak/.env` (never committed); `.env.example` lists the keys with empty values.
- Depends on 002-infrastructure-postgres.
