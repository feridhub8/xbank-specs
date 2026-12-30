# Proposal

## Why

`xbank-ms-customer` is an empty repo. Registration, Docker, and the database all need a Spring Boot project that builds and starts, so that project comes first, as its own reviewable step.

## What Changes

- Add a Gradle project with its committed wrapper: Java 25 toolchain, Spring Boot 4.2.1, Gradle 9.9.4.
- Add the application class `MsCustomerApplication` in `com.xbank.ms.customer`.
- Add `application.yml` with the application name `ms-customer` and port 8081.
- Add one test that starts the whole application context.
- Add `.gitattributes` with the line ending rules the Gradle wrapper scripts need on every OS.
- Document building, testing, and running in `README.md`.

The service uses port 8081 in every environment. Port 8080 stays free for the gateway. The next services are planned on 8082 (account) and 8083 (transfer), so all of them can run from the IDE together.

Out of scope, each added when first needed: Lombok, MapStruct, springdoc, database access, profile files, Docker files, and empty layer packages.

## Capabilities

### New Capabilities

None. The project has no endpoint or other behavior yet, so `.openspec.yaml` sets `skip_specs: true`.

### Modified Capabilities

None.

## Impact

- **`xbank-ms-customer`**: new Gradle files, one class, one configuration file, one test; updated `README.md`.
- **Dependencies**: `spring-boot-starter-webmvc`, and `spring-boot-starter-test` for tests.
- **Requires**: an installed JDK 25. Gradle finds it even when the terminal uses another Java version.
