# Proposal

## Why

xbank-ms-auth needs a Spring Boot project that builds and runs before any endpoint, Docker setup or Keycloak integration is added.

## What Changes

- In `xbank-ms-auth`: Gradle project (Groovy DSL, committed wrapper) with Java 25 and Spring Boot 4.2.
- Main class `com.xbank.auth.AuthApplication` and `application.yaml` with the application name.
- One test that starts the application context.
- No web server, no endpoints, no Lombok/MapStruct, no profiles yet: each is added by the change that first needs it.

## Capabilities

### New Capabilities

None. No externally visible behavior is added (`skip_specs: true`).

### Modified Capabilities

None.

## Impact

- `xbank-ms-auth`: first source files and Gradle build.
