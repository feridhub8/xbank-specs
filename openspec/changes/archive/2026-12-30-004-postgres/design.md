# Design

## Context

`xbank-infrastructure` holds no Docker files yet. Port 5432 on the development machine is used by another project. The layout and test approach below were tried in a throwaway prototype with `postgres:18.7` and Docker Compose 5.3.0.

## Goals / Non-Goals

**Goals:**

- A layout that the next tool can copy: one folder per tool, one `include` line in the root file.
- Tests that never write to the real data volume.

**Non-Goals:**

- Tuning PostgreSQL, backups, and TLS.

## Decisions

### Files

```
xbank-infrastructure/
  docker-compose.yml            name: xbank, include: postgres/docker-compose.yml
  postgres/
    docker-compose.yml          the postgres service
    .env.example                POSTGRES_USER=  POSTGRES_PASSWORD=
  tests/
    docker-compose.yml          persistence-write, persistence-read, tests
    persistence.sh
    connection.sh
```

### PostgreSQL 18.7

19.0 is one month old and has had no fix release. 18 is supported until November 2030.

### Volume mounted at `/var/lib/postgresql`

From version 18 the image keeps its data in `/var/lib/postgresql/18/docker` and declares the parent folder as its volume. Mounting the older path `/var/lib/postgresql/data` would leave the data outside the named volume.

### Host port bound to `127.0.0.1`

`127.0.0.1:5433:5432` serves the IDE without exposing the admin login to the local network. The alternative, `5433:5432`, listens on every interface.

### Restart policy and health check

`restart: unless-stopped` brings the server back after Docker restarts. The health check runs `pg_isready` over TCP, so the server is not reported healthy during the image's first-time setup, when it listens only on a local socket.

### No memory limit

The Docker memory is enough for the planned containers. A limit can be added to a single container if a need appears.

### Tests

One command runs everything while the server is up:

`docker compose -f tests/docker-compose.yml run --rm tests`

- `persistence-write` and `persistence-read` reuse the real service definition through `extends`, without its port and restart policy. Each starts its own server on a separate test volume. The first writes a marker and stops; the second, a new container, must find it. Because the volume mount comes from the real definition, a wrong path fails the test, which the prototype confirmed.
- `tests` starts only after both succeed. It checks the running server: connection through the network, connection through the host port, and refusal of a wrong password.

Recreating the real container inside a test was rejected: it would need access to the Docker socket and would interrupt running services.

The test file also uses `name: xbank`, as every compose file of the project does. Its `down -v` removes only the test containers and the test volume.

## Risks / Trade-offs

- [`docker compose down -v` in the repo root deletes all data] → The README states it next to the stop command.
- [On plain Linux a container cannot reach a port bound to the host's `127.0.0.1`, so the host port test would fail there] → Accepted; Docker Desktop, used for this project, supports it.
- [Compose may list the server as an orphan when the tests run, because they share a project name] → The README says not to use `--remove-orphans` with the test file.
- [Changing `POSTGRES_PASSWORD` after the first start has no effect, because the image applies it only to an empty volume] → The README says so.
