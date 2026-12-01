# Design

## Context

`xbank-ms-auth` holds only base files (004-auth-init). The stack is fixed in the project config: Java 25, Spring Boot 4.x, Gradle Groovy DSL, base package `com.xbank.<service>`.

## Goals / Non-Goals

**Goals:**
- `./gradlew build` succeeds on a clean checkout, with tests.

**Non-Goals:**
- Web server, port, profiles, Docker, Keycloak, Lombok, MapStruct, springdoc.

## Decisions

**Generated with Spring Initializr**: Gradle Groovy, Java 25, Spring Boot 4.2.0, Gradle wrapper 9.9.2, no extra dependencies. `start.spring.io` failed for this combination at apply time, so a project the user had generated earlier with the same settings was used, then renamed to artifact `xbank-ms-auth` and package `com.xbank.auth`. `HELP.md` and Initializr's `.gitignore` are dropped (the repo already has one); `.gitattributes` is kept so `gradlew` keeps LF and `.bat` keeps CRLF line endings on every OS.

**Layout**
```
xbank-ms-auth/
|-- build.gradle, settings.gradle
|-- gradlew, gradlew.bat, gradle/wrapper/
`-- src/
    |-- main/java/com/xbank/auth/AuthApplication.java
    |-- main/resources/application.yaml        # spring.application.name: xbank-ms-auth
    `-- test/java/com/xbank/auth/AuthApplicationTests.java
```

**YAML config** (`application.yaml`) instead of `.properties`: profiles added later read more clearly in YAML.

**Java toolchain** is set in `build.gradle`, so the build uses Java 25 regardless of the default JDK on the machine.

## Risks / Trade-offs

- [Spring Boot 4.2 is recent; some libraries may lag behind] -> checked when each library is added.
