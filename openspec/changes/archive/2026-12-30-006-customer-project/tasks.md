# Tasks

All paths are relative to `xbank-ms-customer`, which sits next to `xbank-specs`.

## 1. Project

- [x] 1.1 Take `gradlew`, `gradlew.bat`, `gradle/wrapper/`, `build.gradle`, `settings.gradle`, and `.gitattributes` from the Spring Initializr archive `~/Desktop/zip.zip`, keeping the repo's own `.gitignore`; set the wrapper to Gradle 9.9.4; verify `./gradlew --version` prints 9.9.4, `gradlew` is executable, and the SHA-256 of `gradle-wrapper.jar` equals the one Gradle publishes for 9.9.4
- [x] 1.2 Set Spring Boot 4.2.1, the Java 25 toolchain, `spring-boot-starter-webmvc`, and the project name `xbank-ms-customer`; verify `./gradlew dependencies --configuration runtimeClasspath` resolves Spring Boot 4.2.1
- [x] 1.3 Add `MsCustomerApplication`, `application.yml` (name `ms-customer`, port 8081), and `MsCustomerApplicationTests`, which starts the application context; verify `./gradlew build` succeeds and reports one passed test
- [x] 1.4 Document the JDK 25 requirement and the build, test, and run commands in `README.md`; verify the build and test commands run as written

## 2. Integration check

- [x] 2.1 Verify that `git status --short -uall` lists only `README.md`, `.gitattributes`, `build.gradle`, `settings.gradle`, `gradlew`, `gradlew.bat`, the two files in `gradle/wrapper/`, `application.yml`, and the two Java files, and that `.gitattributes` has no Graphify rule

## Workflow follow-up

- After review and approval, commit `xbank-ms-customer`; push it after a separate approval.
- Archive the change with `/openspec-archive-change`, then commit `xbank-specs` with approval.
