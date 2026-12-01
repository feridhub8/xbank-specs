# identity-provider Specification

## Purpose

Provides the Keycloak identity provider that handles XBank registration and login, with environments separated by realm.

## Requirements

### Requirement: Keycloak runs with docker compose
The infrastructure SHALL start Keycloak with docker compose from the infrastructure repo root, attached to `xbank_network`, storing its data in the `keycloak` database, and reachable from the host on port 8080.

#### Scenario: Keycloak starts after the database
- **WHEN** `docker compose up -d` is run in the infrastructure repo root with a filled `.env`
- **THEN** Keycloak starts only after PostgreSQL is healthy and reports itself ready on its health endpoint

### Requirement: Per-environment realms
Keycloak SHALL have two realms: `xbank` for production and `xbankDev` for the dev and local environments. Both are created and kept up to date from committed realm config files by an explicit config step (`docker compose run --rm keycloak-config`) that is run after the stack is up; applying the config never deletes users.

#### Scenario: Both realms are available
- **WHEN** Keycloak is ready
- **THEN** the OpenID discovery document is served for realm `xbank` and for realm `xbankDev`

#### Scenario: Unknown realm is not served
- **WHEN** the OpenID discovery document is requested for a realm that does not exist
- **THEN** Keycloak responds with 404

#### Scenario: Config change reaches an existing realm
- **WHEN** a realm config file is changed and the config step is run against the running stack
- **THEN** the running realm has the new setting and its existing users are still present

### Requirement: Admin credentials come from environment
The Keycloak admin account SHALL be created from username and password values in `.env`; no credentials are committed.

#### Scenario: Admin can log in
- **WHEN** a token is requested from the `master` realm with the admin username and password from `.env`
- **THEN** Keycloak issues an access token

### Requirement: Realms survive restarts
Keycloak SHALL keep realms in the database, so a restart does not reset them or fail on the existing realms.

#### Scenario: Restart keeps realms
- **WHEN** the containers are stopped with `docker compose down` (without `-v`) and started again
- **THEN** Keycloak starts successfully and both realms are still served

### Requirement: Email login
Each realm SHALL use the email address as the username and SHALL reject a second user with an email that is already registered.

#### Scenario: Username is the email
- **WHEN** a user is created with email `a@example.com`
- **THEN** the user's username is `a@example.com` and the user can obtain a token with that email and the password

#### Scenario: Duplicate email is rejected
- **WHEN** a user is created with an email that another user already has, in any letter case
- **THEN** Keycloak rejects it with 409 Conflict

### Requirement: Password policy
Each realm SHALL reject passwords shorter than 8 characters, without an upper case letter, without a lower case letter, without a digit, or equal to the user's email.

#### Scenario: Weak password is rejected
- **WHEN** a password such as `abcdefgh` (no upper case, no digit) is set for a user
- **THEN** Keycloak rejects it with a password policy error

#### Scenario: Valid password is accepted
- **WHEN** a password such as `Abcdefg1` is set for a user
- **THEN** Keycloak accepts it

### Requirement: Auth client
Each realm SHALL have a confidential client `xbank-auth` whose secret comes from `.env`. The client SHALL allow the password grant and refresh, and its service account SHALL be able to create and manage users and nothing else in the realm.

#### Scenario: Password grant with the client secret
- **WHEN** a token is requested from the realm with client `xbank-auth`, the secret from `.env`, and a valid user email and password
- **THEN** Keycloak returns an access token and a refresh token

#### Scenario: Wrong client secret is rejected
- **WHEN** the same request uses a wrong client secret
- **THEN** Keycloak responds with 401

#### Scenario: Service account can create users
- **WHEN** the `xbank-auth` service account obtains a token with the client credentials grant and creates a user through the Admin API
- **THEN** the user is created

### Requirement: Token and session lifetimes
Each realm SHALL issue access tokens valid for 5 minutes, end a session after 30 minutes without activity or 8 hours in total, and rotate refresh tokens so that a used refresh token cannot be used again.

#### Scenario: Access token lifetime
- **WHEN** a user obtains a token
- **THEN** the access token expires 300 seconds after it was issued

#### Scenario: Refresh token rotation
- **WHEN** a refresh token is used once to get new tokens and then used a second time
- **THEN** the second use is rejected

#### Scenario: Session limits
- **WHEN** the realm settings are read through the Admin API
- **THEN** session idle timeout is 30 minutes and session max lifespan is 8 hours

### Requirement: Dev and prod realms have the same settings
The `xbank` and `xbankDev` realms SHALL have the same settings except the realm name and the client secret.

#### Scenario: Realm settings match
- **WHEN** both realm configurations are read through the Admin API
- **THEN** login, password policy, token and session settings and the `xbank-auth` client settings are equal
