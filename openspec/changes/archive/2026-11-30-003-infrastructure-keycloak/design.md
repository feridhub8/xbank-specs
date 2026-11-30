# Design

## Context

PostgreSQL runs with no consumer databases (002-infrastructure-postgres). Same Docker conventions as that change.

## Goals / Non-Goals

**Goals:**
- `docker compose up -d` starts PostgreSQL and Keycloak together.
- Automated tests prove every spec scenario.

**Non-Goals:**
- TLS, reverse proxy, production hostname (comes with the Nginx gateway).
- Realm contents (clients, roles, users, login settings): added by the auth changes.

## Decisions

**Dedicated `keycloak` DB user instead of the postgres superuser.** Keycloak only gets its own database. Alternative (superuser) is simpler but gives Keycloak access to every future service database.

**Databases created by an idempotent one-shot service, not `docker-entrypoint-initdb.d`.** Init scripts only run on an empty volume, so they would never run on the volume 002 already created. A `postgres-init` service in `postgres/docker-compose.yml` runs after postgres is healthy, executes `postgres/init/*.sh` with psql, and creates each user/database only if missing, then exits. Later service databases add a script there the same way. Alternative: require `docker compose down -v`, which loses data and does not work for prod.

**Layout additions**
```
keycloak/
├── docker-compose.yml
├── .env.example            # KC_BOOTSTRAP_ADMIN_USERNAME=, KC_BOOTSTRAP_ADMIN_PASSWORD=, KC_DB_PASSWORD=
postgres/init/01-keycloak.sh   # creates keycloak user + database if missing
postgres/.env.example          # + KEYCLOAK_DB_PASSWORD=
└── realms/xbank-realm.json, xbankDev-realm.json
tests/keycloak.sh
```

**`start` mode, HTTP enabled, `--import-realm`.** `start-dev` uses an embedded H2 database. `--import-realm` skips realms that already exist, so restarts keep data. Health is enabled (`KC_HEALTH_ENABLED=true`) and checked on management port 9000 for the compose healthcheck.

**Startup order:** `depends_on` postgres with `condition: service_healthy`.

**Image:** newest stable Keycloak 26 patch at apply time, pinned to the exact tag; checked to exist before it is written.

**Tests:** the runner from 002 gets `curl` and `jq`; `tests/postgres.sh` gets the keycloak user check; `tests/keycloak.sh` checks health, discovery documents, 404 for an unknown realm, and an admin token.

## Risks / Trade-offs

- [`start` mode without HTTPS warns about insecure setup] → acceptable for local and dev; HTTPS arrives with the gateway change.
- [Realm file changes are not re-imported once the realm exists] → realm changes in later changes use the admin API or a documented reset; decided when the first realm change comes.
