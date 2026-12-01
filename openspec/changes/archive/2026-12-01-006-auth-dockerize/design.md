# Design

## Context

xbank-ms-auth is an empty Spring Boot 4.2 project with no web server (005-auth-empty-project). Keycloak and PostgreSQL run from xbank-infrastructure on `xbank_network`.

## Goals / Non-Goals

**Goals:**
- Same image for dev and prod; the environment is chosen only by the active profile.
- Port scheme that scales to all XBank applications without collisions.

**Non-Goals:**
- Gateway (Nginx comes later and will take 9000/9100/9200).
- Profile config files: none needed yet; Spring activates a profile even without a matching file.

## Decisions

**Port scheme.** `9` + environment digit + two-digit application number:

| | local | dev | prod |
|---|---|---|---|
| gateway (00) | 9000 | 9100 | 9200 |
| auth (01) | 9001 | 9101 | 9201 |

Each application listens on its local port inside the container too, so `server.port` is the same everywhere and compose only maps the host port (`9101:9001`). Infra ports (5432, 8080, future Vault 8200) stay outside the block. Alternative (8080 inside every container) would make container and local configs differ for no gain.

**One compose file per environment.** `docker-compose.yml` is prod (the default `docker compose up`), `docker-compose.dev.yml` is dev (`-f docker-compose.dev.yml`). Service names differ (`ms-auth`, `ms-auth-dev`), so both can run side by side; they share PostgreSQL and Keycloak (separated by database name and realm). Same image from the same `Dockerfile`. All XBank compose files share the project name `xbank`, so compose reports the other environment and the infrastructure as "orphan containers"; `--remove-orphans` must never be used, as it would stop them.

**Multi-stage Dockerfile.** Stage 1 `eclipse-temurin:25.x-jdk-noble` runs `./gradlew bootJar` (dependency layer cached by copying Gradle files first). Stage 2 `eclipse-temurin:25.x-jre-noble` runs the jar as a non-root user. Exact patch tags pinned at apply time. Alternative (copy a jar built on the host) needs a host build step before every `docker compose build` and differs per machine.

**Healthcheck** in compose calls `/actuator/health` inside the container. The tool is chosen at apply time from what the JRE image contains (`curl`/`wget`); if neither exists, the bash `/dev/tcp` approach from the Keycloak setup is used.

**Docker tests with Testcontainers `ComposeContainer`.** Spec scenarios about the containers are verified by a Java test that starts the repo's compose files, waits for both services to be healthy, and checks health and active profile over HTTP. It loads both compose files together. These tests live in a separate `dockerTest` source set and Gradle task, so `./gradlew build` stays fast and does not need Docker; `./gradlew dockerTest` runs them. The active profile is checked from the container log line Spring prints at startup (`The following 1 profile is active`), since no endpoint exposes it. Alternative (shell tests run by compose, as in xbank-infrastructure) would add a second test system to a Java service.

**Actuator exposure:** only `health` over HTTP (`management.endpoints.web.exposure.include: health`), details hidden.

## Risks / Trade-offs

- [Building inside Docker downloads Gradle and dependencies on first build] -> slower first build; later builds reuse cached layers.
- [Host port 9000 range may be the default of future tools (MinIO, Portainer, SonarQube)] -> those tools get another host port; noted in README.
