# Ecomera Config Server

## Project context

This Java 17 / Spring Boot 3.5.11 application enables Spring Cloud Config Server and serves configuration using Git and native classpath sources. It also declares Eureka client and Vault integration and configures Actuator health/info/metrics and Zipkin tracing properties. Service configuration files are under `src/main/resources/config`; application settings are under `src/main/resources/application.yml`. The only application class enables Config Server; this is an infrastructure/configuration repository, not a business API service.

Configuration in this repository expresses desired client/server behavior. It does not prove that the Git remote, Vault, Eureka, or Zipkin is reachable. Never document literal credentials or treat example/default values as production secrets.

## Engineering conventions

- Treat YAML as executable application configuration. Preserve Spring profile/import semantics, environment-variable placeholders, and valid indentation/types.
- Check which config source/profile serves each property before changing precedence. Keep Git and native source behavior intentional and review downstream service effects for shared config changes.
- Keep secrets externalized through environment/Vault references. Do not commit credentials, tokens, or private endpoints.
- Keep server concerns in configuration and the existing Spring application setup; avoid adding business layers or dependencies without a concrete requirement.
- Preserve compatibility for config names and property keys consumed by individual services. Do not claim a setting is effective without tracing its source and precedence.

## Testing and workflow

- Tests use JUnit 5/Spring Boot test support. Validate changed configuration with focused context/config tests and inspect resolved-profile behavior where possible.
- Before editing, inspect `application.yml`, relevant files under `config/`, profile selection, and consumers only when their code is available in this repository. State assumptions where downstream repositories are unavailable.
- Run relevant tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`). Report external-service limitations.
- Do not commit, push, merge, or deploy without explicit authorization.

## Definition of Done

- Configuration changes resolve under the intended source/profile and preserve consumer property contracts.
- Relevant tests/build checks are run and reported; no secret values are introduced.
- The complete diff is focused and has been checked for YAML and configuration precedence errors.
