# Tasks

## 1. Web server and health

- [x] 1.1 Add `spring-boot-starter-web` and `spring-boot-starter-actuator`; set `server.port: 9001` and expose only `health`; add `HealthEndpointTests` (`@SpringBootTest` random port) covering: health returns 200 `UP`, `/actuator/env` returns 404; verify `./gradlew build` passes
- [x] 1.2 Add a test that the default (no profile) `server.port` is 9001; verify it passes

## 2. Docker

- [x] 2.1 Add `.dockerignore` and multi-stage `Dockerfile` (pinned temurin 25 jdk/jre tags, non-root user); verify `docker build` succeeds
- [x] 2.2 Add `docker-compose.yml` (prod: `ms-auth` 9201:9001 profile prod) and `docker-compose.dev.yml` (dev: `ms-auth-dev` 9101:9001 profile dev), both `name: xbank`, `xbank_network`, healthcheck, no `container_name`); verify `docker compose config` succeeds
- [x] 2.3 Add Testcontainers dependency and a `dockerTest` Gradle task (separate source set, not part of `build`) with `DockerComposeTests` using `ComposeContainer` on both compose files, covering: both containers healthy, health `UP` on 9101 and 9201, `ms-auth-dev` runs profile `dev` and `ms-auth` runs profile `prod`; verify `./gradlew dockerTest` passes
- [x] 2.4 README: network requirement, local run (`./gradlew bootRun`, port 9001), dev/prod with compose, port table, `./gradlew build` vs `./gradlew dockerTest`; verify the documented commands work as written

## 3. Project config and review

- [x] 3.1 Add the port scheme to `xbank-specs/openspec/config.yaml` context
- [x] 3.2 Stop for review; commit and push after approval

## Workflow follow-up

- Archive the change in xbank-specs and commit it (includes the config.yaml update).
