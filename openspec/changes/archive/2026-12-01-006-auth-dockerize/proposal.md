# Proposal

## Why

xbank-ms-auth must run in Docker for the dev and prod environments and from the IDE for local, with a health check that Docker and later the gateway can rely on. The port scheme for all XBank applications is also settled here.

## What Changes

- Web server and actuator added to xbank-ms-auth; health exposed at `/actuator/health`.
- `server.port` 9001 for xbank-ms-auth in every environment.
- Multi-stage `Dockerfile` (build with the Gradle wrapper inside Docker, run on a JRE image).
- Two compose files in xbank-ms-auth: `docker-compose.yml` starts prod (`ms-auth`, host 9201, profile `prod`), `docker-compose.dev.yml` starts dev (`ms-auth-dev`, host 9101, profile `dev`); both on `xbank_network`, with a healthcheck.
- XBank port scheme recorded in the project config: local `90NN`, dev `91NN`, prod `92NN`; gateway `NN = 00`, auth `01`, next services `02`, `03`...
- README: how to run local, dev and prod.

Out of scope: Keycloak integration, profile-specific configuration files (added when a profile first needs a different value), OpenAPI (added with the first endpoint).

## Capabilities

### New Capabilities
- `auth-deployment`: how xbank-ms-auth runs in the local, dev and prod environments and reports its health.

### Modified Capabilities

None.

## Impact

- `xbank-ms-auth`: new dependencies (`spring-boot-starter-web`, `spring-boot-starter-actuator`), `Dockerfile`, `docker-compose.yml`, `docker-compose.dev.yml`, `.dockerignore`.
- Host ports 9001 (local), 9101 (dev), 9201 (prod).
- `xbank-specs/openspec/config.yaml`: port scheme.
