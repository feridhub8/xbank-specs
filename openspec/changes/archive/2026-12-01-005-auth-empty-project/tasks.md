# Tasks

## 1. Empty Spring Boot project

- [x] 1.1 Generate the project with Spring Initializr (Gradle Groovy, Java 25, newest stable Spring Boot 4.x, package `com.xbank.auth`, no dependencies) into `xbank-ms-auth`; remove generated files not needed; rename the main class to `AuthApplication`; switch to `application.yaml` with `spring.application.name: xbank-ms-auth`; verify `.gitignore` still covers `build/` and `.gradle/`
- [x] 1.2 Keep the context-load test (`AuthApplicationTests`); verify `./gradlew build` passes and the test report shows it ran
- [x] 1.3 Stop for review; commit and push after approval

## Workflow follow-up

- Archive the change in xbank-specs and commit it.
