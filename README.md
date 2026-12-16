# Spring Security: CSRF & CORS

Academic lab: CSRF-protected forms, BCrypt passwords and a trusted-origin CORS policy.

## What this project demonstrates

TransferService supports the protected transfer form. ApiController exposes /api/profile; HomeController serves web pages. A frontend on http://localhost:3000 is the configured trusted origin.

## Technology

- Java 17 and Maven
- `spring-boot-starter-web`
- `spring-boot-starter-security`
- `spring-boot-starter-thymeleaf`
- `thymeleaf-extras-springsecurity6`
- `spring-boot-starter-test`
- `spring-security-test`

## Repository layout

| Path | Purpose |
| --- | --- |
| [tp14-csrf-cors-main/pom.xml](tp14-csrf-cors-main/pom.xml) | Build and dependency definitions |
| [tp14-csrf-cors-main/src/main/java/](tp14-csrf-cors-main/src/main/java/) | Application source |
| [tp14-csrf-cors-main/src/main/resources/application.properties](tp14-csrf-cors-main/src/main/resources/application.properties) | Runtime configuration |

## Local setup

Install a compatible JDK and Maven. Start any database or identity provider described above, then configure the connection locally. Spring Boot datasource values can be overridden with SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME and SPRING_DATASOURCE_PASSWORD.

Commands below start at the repository root:

```bash
cd tp14-csrf-cors-main
mvn clean package -DskipTests
mvn spring-boot:run
```

## Verification

Run `mvn test` from `tp14-csrf-cors-main`. This invokes the existing Maven test lifecycle; it does not imply that an automated test suite exists. Database-backed integration tests require their configured services. For Spring Boot modules, open http://localhost:8080 after startup and exercise the routes described above.

## Configuration and security

This is an academic learning project. Demonstration accounts, permissive local settings and sample secrets are unsuitable for public deployment. Keep credentials in environment variables or untracked local configuration, and review the dependency versions before deployment. Existing generated files remain tracked until a separate cleanup is approved.

## Module documentation

The [original module guide](tp14-csrf-cors-main/README.md) contains additional endpoints and configuration examples. Run its commands from the module directory shown above.
