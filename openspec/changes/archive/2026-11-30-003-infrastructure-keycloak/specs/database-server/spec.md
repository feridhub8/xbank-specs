# Spec Delta

## ADDED Requirements

### Requirement: Keycloak database exists
The server SHALL provide a database named `keycloak`, owned by a dedicated `keycloak` user whose password comes from `.env`. The user has no access to other databases.

#### Scenario: Keycloak user can connect to its database
- **WHEN** a client connects to database `keycloak` as user `keycloak` with the password from `.env`
- **THEN** the connection succeeds

#### Scenario: Keycloak database is created on an existing server
- **WHEN** the stack is started on a PostgreSQL volume that was created before the `keycloak` database existed
- **THEN** the `keycloak` user and database are created without deleting existing data
