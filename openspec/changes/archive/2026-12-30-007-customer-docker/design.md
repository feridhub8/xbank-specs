# Design

## Context

The service has no endpoints yet, so every request returns HTTP 404. The setup below was tried in a throwaway prototype: both containers started, and the test failed when dev was stopped.

## Goals / Non-Goals

**Goals:**

- One image definition for both environments; only the Spring profile and the restart policy differ.
- A build that needs only Docker, not a local JDK.

**Non-Goals:**

- Publishing images to a registry and reducing image size further.

## Decisions

### Two-stage Dockerfile

`eclipse-temurin:25.0.5_8-jdk-noble` builds the jar and `eclipse-temurin:25.0.5_8-jre-noble` runs it, so the final image has no JDK, Gradle, or source code. Dependencies are resolved before the source is copied and Gradle's folder is a build cache, so a code change does not download them again. Tests run with `./gradlew build`, not during the image build. The process runs as the system user `app`.

### Compose files

| | `docker-compose.yml` | `docker-compose.dev.yml` |
|---|---|---|
| Service | `ms-customer` | `ms-customer-dev` |
| `SPRING_PROFILES_ACTIVE` | `prod` | `dev` |
| `restart` | `unless-stopped` | not set |

Dev does not restart by itself: once Kafka is used, a dev container and the IDE would otherwise read the same messages without anyone noticing.

### No host ports

Clients will use the gateway, so an open port would be a way around it. Until the gateway exists, the service is viewed in a browser only from the IDE, at `localhost:8081`. The alternative was opening dev on a local port.

### No health check

Nothing waits for the service yet, and a useful check needs Spring Boot Actuator. Both are added with the first container that depends on this one.

### Test

`tests/docker-compose.yml` runs `connection.sh` in `curlimages/curl:8.24.0` on `xbank_network` against the running containers. Any HTTP response passes, because no endpoint exists. Refused connections are retried for about 15 seconds, which covers the start of the service.

## Risks / Trade-offs

- [All compose files share the project name `xbank`, so Compose reports the containers of other files as orphans] → The README says not to use `--remove-orphans`; it would also remove PostgreSQL.
- [The test shows that a container answers, not which profile it uses] → The active profile is checked in the log when this change is applied. The first setting that differs between dev and prod gets its own test.
- [Dev and prod build the same image twice under two names] → The second build comes from the cache.
