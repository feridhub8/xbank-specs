# Tasks

## 1. Realm config applied on start

- [x] 1.1 Add `keycloak/config/xbank.yaml` and `xbankDev.yaml` with realm settings and client `xbank-auth` (secrets via env substitution); add `XBANK_AUTH_CLIENT_SECRET=` and `XBANK_DEV_AUTH_CLIENT_SECRET=` to `keycloak/.env.example`; add one-shot `keycloak-config` service (pinned tag, profile `setup`) after healthy Keycloak; change Keycloak command to `start` and remove `realms/` and its mount; verify `docker compose up -d --wait` exits 0 without starting it and `docker compose run --rm keycloak-config` exits 0 on the existing volume
- [x] 1.2 Add `tests/keycloak-realm.sh` covering for both realms: email as username, duplicate email 409, weak password rejected, valid password accepted, password grant with secret, wrong secret 401, service account creates a user, access token 300 s, refresh token reuse rejected, session idle/max, dev and prod settings equal, restart marker user (created if missing, required with `EXPECT_MARKER=1`); tests create and delete their own users; existing tests still pass; verify the runner passes
- [x] 1.3 Verify restart on the existing volume: `docker compose down` (no `-v`), `up -d --wait`, `run --rm keycloak-config`, all tests pass with `EXPECT_MARKER=1` (marker users kept); README: realm config, how changes are applied, manual console changes are overwritten, new `.env` keys
- [x] 1.4 Stop for review; commit and push after approval

## Workflow follow-up

- Archive the change in xbank-specs and commit it.
