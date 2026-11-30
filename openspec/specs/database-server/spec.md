# database-server Specification

## Purpose

Provides the single PostgreSQL server that XBank components use for persistent storage, with one database per consumer.

## Requirements

### Requirement: PostgreSQL server runs with docker compose
The infrastructure SHALL start a PostgreSQL server with docker compose from the infrastructure repo root, attached to the `xbank_network` network and reachable from the host on port 5432.

#### Scenario: Server starts and accepts connections
- **WHEN** `docker compose up -d` is run in the infrastructure repo root with a filled `.env`
- **THEN** the PostgreSQL server becomes healthy and accepts connections on `postgres:5432` inside `xbank_network` and on `localhost:5432` from the host

### Requirement: Connections require a password
The server SHALL require password authentication for network connections. The admin password comes from `.env`; no credentials are committed.

#### Scenario: Wrong password is refused
- **WHEN** a client connects as the admin user with a wrong password
- **THEN** the connection is refused with an authentication error

### Requirement: Data survives restarts
The server SHALL keep its data in a named Docker volume, so stopping and starting the containers does not lose data.

#### Scenario: Restart keeps data
- **WHEN** data is written, the containers are stopped with `docker compose down` (without `-v`) and started again
- **THEN** the data is still present

### Requirement: Keycloak database exists
The server SHALL provide a database named `keycloak`, owned by a dedicated `keycloak` user whose password comes from `.env`. The user has no access to other databases.

#### Scenario: Keycloak user can connect to its database
- **WHEN** a client connects to database `keycloak` as user `keycloak` with the password from `.env`
- **THEN** the connection succeeds

#### Scenario: Keycloak database is created on an existing server
- **WHEN** the stack is started on a PostgreSQL volume that was created before the `keycloak` database existed
- **THEN** the `keycloak` user and database are created without deleting existing data
