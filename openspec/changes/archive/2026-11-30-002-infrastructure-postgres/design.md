# Design

## Context

`xbank-infrastructure` exists with base files only (001-infrastructure-init). Docker conventions come from the global microservices rules: one folder per tool, root `docker-compose.yml` with `include:`, `name: xbank`, no `container_name`, external `xbank_network`, pinned image tags, tests run as a container.

## Goals / Non-Goals

**Goals:**
- `docker compose up -d` starts PostgreSQL, the same on every OS.
- Automated tests prove every spec scenario.

**Non-Goals:**
- Any database for a consumer (Keycloak, services): added by the change that adds the consumer.

## Decisions

**Layout**
```
xbank-infrastructure/
├── docker-compose.yml          # name: xbank; include: postgres
├── postgres/
│   ├── docker-compose.yml
│   └── .env.example            # POSTGRES_PASSWORD=
└── tests/
    ├── docker-compose.yml      # test runner service
    └── postgres.sh
```

**Image:** newest stable PostgreSQL 18 patch at apply time, pinned to the exact tag; the tag is checked to exist before it is written.

**Tests:** `tests/docker-compose.yml` defines a `tests` service on a pinned `alpine` image that installs `postgresql-client`, mounts the scripts and runs them; non-zero exit means failure. Run with `docker compose -f tests/docker-compose.yml run --rm tests` while the stack is up. The restart scenario is verified by running down / up / tests; the sequence is in the README.

## Risks / Trade-offs

- [A local PostgreSQL on the host can occupy port 5432] → stop it; the README requires the port to be free.
