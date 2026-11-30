# identity-provider Specification

## Purpose

Provides the Keycloak identity provider that handles XBank registration and login, with environments separated by realm.

## Requirements

### Requirement: Keycloak runs with docker compose
The infrastructure SHALL start Keycloak with docker compose from the infrastructure repo root, attached to `xbank_network`, storing its data in the `keycloak` database, and reachable from the host on port 8080.

#### Scenario: Keycloak starts after the database
- **WHEN** `docker compose up -d` is run in the infrastructure repo root with a filled `.env`
- **THEN** Keycloak starts only after PostgreSQL is healthy and reports itself ready on its health endpoint

### Requirement: Per-environment realms
Keycloak SHALL have two realms: `xbank` for production and `xbankDev` for the dev and local environments. Both are created from committed realm files on first startup and contain no clients, roles or users yet.

#### Scenario: Both realms are available
- **WHEN** Keycloak is ready
- **THEN** the OpenID discovery document is served for realm `xbank` and for realm `xbankDev`

#### Scenario: Unknown realm is not served
- **WHEN** the OpenID discovery document is requested for a realm that does not exist
- **THEN** Keycloak responds with 404

### Requirement: Admin credentials come from environment
The Keycloak admin account SHALL be created from username and password values in `.env`; no credentials are committed.

#### Scenario: Admin can log in
- **WHEN** a token is requested from the `master` realm with the admin username and password from `.env`
- **THEN** Keycloak issues an access token

### Requirement: Realms survive restarts
Keycloak SHALL keep realms in the database, so a restart does not reset them or fail on the existing realms.

#### Scenario: Restart keeps realms
- **WHEN** the containers are stopped with `docker compose down` (without `-v`) and started again
- **THEN** Keycloak starts successfully and both realms are still served
