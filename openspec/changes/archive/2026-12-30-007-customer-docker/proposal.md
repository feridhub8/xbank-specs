# Proposal

## Why

`xbank-ms-customer` runs only from the IDE or with Gradle. The dev and prod environments run in Docker, and later parts such as the gateway need the service on the shared network. Adding this before the first feature keeps every later feature deployable.

## What Changes

- Add a `Dockerfile` that builds the service and runs it on a Java 25 runtime as a non-root user, and a `.dockerignore`.
- Add `docker-compose.yml` for prod (`ms-customer`) and `docker-compose.dev.yml` for dev (`ms-customer-dev`), each with its own Spring profile.
- Keep both containers reachable only inside `xbank_network`; no port is opened on the host machine.
- Add an automated test in `tests/`, run as a container.
- Document the network requirement, the environments, and the Docker and test commands in `README.md`.

Out of scope, each added when first needed: `.env` files, a health check, and profile-specific configuration files.

## Capabilities

### New Capabilities

- `customer-containers`: where the containers of the customer service can be reached in each Docker environment.

### Modified Capabilities

None.

## Impact

- **`xbank-ms-customer`**: new `Dockerfile`, `.dockerignore`, two compose files, and `tests/`; updated `README.md`. No Java code changes.
- **Requires**: the external Docker network `xbank_network`.
- **Host machine**: port 8081 stays free for the service started from the IDE.
