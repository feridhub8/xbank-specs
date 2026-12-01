# Design

## Context

Keycloak 26.8.2 runs with `start --import-realm` and imports two bare realm files once; later file changes are ignored (003-infrastructure-keycloak). PostgreSQL databases are created by the idempotent one-shot `postgres-init` service. The realms hold no users yet.

## Goals / Non-Goals

**Goals:**
- Realm settings live in git and reach running realms with one explicit, deterministic command, without deleting users.

**Non-Goals:**
- Roles, frontend clients, email (SMTP) settings, Vault.

## Decisions

**keycloak-config-cli as a one-shot service** (`adorsys/keycloak-config-cli:6.6.0-26.8.1`, built for Keycloak 26.8; tag re-checked at apply). Service `keycloak-config` in `keycloak/docker-compose.yml`, `depends_on` Keycloak `service_healthy`, logs in with the bootstrap admin from `keycloak/.env`, applies `keycloak/config/*.yaml`, exits. It updates only what the files describe; users are not managed by it, so they are untouched. Same pattern as `postgres-init`. Alternatives: re-import with a realm reset (loses users once register works), own Admin API scripts (reimplements idempotency), Terraform (extra tool and state).

**Explicit step, not part of `up`.** `keycloak-config` has compose profile `setup`, so `docker compose up -d --wait` does not start it; it is run with `docker compose run --rm keycloak-config`, which waits for it to finish and returns its exit code. Reason: `up --wait` does not wait for a one-shot service nobody depends on; it either returns before the config is applied or reports the exited service as a failure, depending on timing. Running it as a separate step mirrors real deployments (a Kubernetes Job or a pipeline step after Keycloak is up). Alternatives: keep the container alive with a "done" healthcheck (a workaround for `--wait`), or rely on services retrying (does not tell the operator whether the config was applied).

**One file per realm**, `xbank.yaml` and `xbankDev.yaml`, identical except `realm` and the client secret, which is read with variable substitution (`$(env:...)`, `IMPORT_VARSUBSTITUTION_ENABLED=true`) from `keycloak/.env`: `XBANK_AUTH_CLIENT_SECRET`, `XBANK_DEV_AUTH_CLIENT_SECRET`. A test compares the two realms, so they cannot drift silently.

**Realm settings**
- `registrationEmailAsUsername: true`, `duplicateEmailsAllowed: false`, `loginWithEmailAllowed: true`.
- `passwordPolicy: "length(8) and upperCase(1) and lowerCase(1) and digits(1) and notEmail"`.
- `accessTokenLifespan: 300`, `ssoSessionIdleTimeout: 1800`, `ssoSessionMaxLifespan: 28800`, `revokeRefreshToken: true`, `refreshTokenMaxReuse: 0`.
- Client `xbank-auth`: `publicClient: false`, `standardFlowEnabled: false`, `directAccessGrantsEnabled: true`, `serviceAccountsEnabled: true`; service account user gets client role `realm-management/manage-users` only. The client's default scopes include `kc-admin-api`: since Keycloak 26.x the Admin API rejects tokens without the admin audience ("Expected audience not available in the token"), and only `admin-cli` gets that scope by default. Default scopes are listed in full because the list replaces Keycloak's defaults. `client_credentials.use_refresh_token` is set to `false` explicitly (Keycloak's default) so the file fully describes the client.

**Keycloak command** becomes plain `start`; the `realms/` folder and its mount are removed. Existing realms are updated in place, no reset.

**Tests** in `tests/keycloak-realm.sh`, same runner (`curl`, `jq`), for both realms. Tests create users with a unique test email (`test-<random>@example.com`) through the Admin API and delete them at the end, so running tests against dev or prod leaves no users behind. The "config change reaches an existing realm" scenario uses the same marker approach as the PostgreSQL tests: the first run creates a `restart-marker@example.com` user in each realm if missing; after `down`/`up` the runner is started with `EXPECT_MARKER=1` and fails if the marker user is gone. The new settings themselves are applied to the realms created in 003, which proves they reach existing realms.

## Risks / Trade-offs

- [keycloak-config-cli is built for 26.8.1, Keycloak runs 26.8.2] -> patch versions share the admin API; tests cover every applied setting. Upgrade both together later.
- [Settings changed by hand in the admin console are overwritten on the next start] -> intended: git is the source of truth; noted in README.
- [Client secret duplicated in `keycloak/.env` and the xbank-ms-auth `.env`] -> accepted until Vault.
- [Tests create and delete users in the prod realm] -> unique test emails and cleanup at the end of each run; a failed run may leave a `test-*@example.com` user, which the next run deletes first.
