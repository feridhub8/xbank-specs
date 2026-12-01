# Proposal

## Why

xbank-ms-auth needs a Keycloak client and realm settings (email login, password policy, token lifetimes) before register and login can be built. The realms were created once from bare import files, and Keycloak's import does not apply later changes, so realm changes need a way to reach existing realms without deleting users.

## What Changes

- In `xbank-infrastructure`: a one-shot `keycloak-config` service (keycloak-config-cli) that applies committed realm config to Keycloak. It is an explicit step after `up` (`docker compose run --rm keycloak-config`), like a deployment job. Keycloak's own `--import-realm` and the bare realm files are removed.
- Realm config files `keycloak/config/xbank.yaml` and `keycloak/config/xbankDev.yaml`, identical except realm name and client secret:
  - login with email as username, duplicate emails rejected;
  - password policy: at least 8 characters, one upper case, one lower case, one digit, not equal to the email;
  - access token 5 minutes, session idle 30 minutes, session max 8 hours, refresh token rotation;
  - confidential client `xbank-auth` with direct access grants and a service account allowed to manage users.
- Client secrets in `keycloak/.env` (empty keys in `.env.example`).
- Tests for every new setting, run by the existing test runner.

Out of scope: roles, other clients, xbank-ms-auth code (it uses the client in the register and login changes).

## Capabilities

### New Capabilities

None.

### Modified Capabilities
- `identity-provider`: realms are kept in sync with committed config on every start instead of being imported once; adds the auth client, email login, password policy and token/session lifetimes.

## Impact

- `xbank-infrastructure`: new service and image `adorsys/keycloak-config-cli`, new config files, changed Keycloak command, new `.env` keys, new tests, README.
- xbank-ms-auth later needs the matching client secret in its own `.env`.
