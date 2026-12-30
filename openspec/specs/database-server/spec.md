# database-server Specification

## Purpose

Provides the one PostgreSQL server that all XBank services share, reachable from containers and from the development machine, with data that outlives its container.

## Requirements

### Requirement: Access from containers
The database server SHALL accept connections at `postgres:5432` from containers on `xbank_network`.

#### Scenario: Container connects with the admin credentials
- **WHEN** a container on `xbank_network` connects to `postgres:5432` with the configured admin user and password
- **THEN** the connection succeeds and queries return results

### Requirement: Access from the host machine
The database server SHALL accept connections on port 5433 of the host machine, so that services started from the IDE can use it.

#### Scenario: Connection through the host port
- **WHEN** a client connects to port 5433 of the host machine with the configured admin user and password
- **THEN** the connection succeeds and queries return results

### Requirement: Password required
The database server SHALL reject every network connection that does not present a valid password.

#### Scenario: Wrong password
- **WHEN** a client connects over the network as the admin user with a wrong password
- **THEN** the server refuses the connection with an authentication error

### Requirement: Data outlives the container
The database server SHALL keep its data when its container is removed and a new one is created.

#### Scenario: Container is replaced
- **WHEN** data is written, the container stops, and a new container starts with the same data volume
- **THEN** the new container returns the data that was written
