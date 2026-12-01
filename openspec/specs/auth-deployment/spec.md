# auth-deployment Specification

## Purpose

Defines how xbank-ms-auth runs in the local, dev and prod environments, which ports it uses, and how it reports its health.

## Requirements

### Requirement: Health endpoint
xbank-ms-auth SHALL expose `GET /actuator/health` without authentication, returning HTTP 200 with status `UP` when the application is ready. No other actuator endpoint is exposed over HTTP.

#### Scenario: Healthy application
- **WHEN** the application has started and `GET /actuator/health` is called
- **THEN** the response is 200 with body status `UP`

#### Scenario: Other actuator endpoints are hidden
- **WHEN** `GET /actuator/env` is called
- **THEN** the response is 404

### Requirement: Local environment port
When started from the IDE without a profile (local environment), xbank-ms-auth SHALL listen on port 9001.

#### Scenario: Local start
- **WHEN** the application is started with no active profile
- **THEN** it accepts HTTP requests on `localhost:9001`

### Requirement: Dev and prod run in Docker
xbank-ms-auth SHALL run with docker compose on `xbank_network`: `docker-compose.yml` starts prod (`ms-auth`, profile `prod`, host port 9201) and `docker-compose.dev.yml` starts dev (`ms-auth-dev`, profile `dev`, host port 9101). Both listen on 9001 inside the network and can run at the same time.

#### Scenario: Containers start healthy
- **WHEN** `docker compose up -d --wait` and `docker compose -f docker-compose.dev.yml up -d --wait` are run in the xbank-ms-auth repo root
- **THEN** both containers report healthy, `localhost:9101/actuator/health` and `localhost:9201/actuator/health` return `UP`

#### Scenario: Each container runs its own profile
- **WHEN** both containers are running
- **THEN** `ms-auth-dev` runs with active profile `dev` and `ms-auth` with active profile `prod`
