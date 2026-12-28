---
name: spring-boot-feature
description: Change Config Server behavior, configuration source selection, profile handling, or Vault/Eureka integration in this repository.
---

# Config Server change workflow

1. Trace the affected setting through server application configuration, native files under `src/main/resources/config`, active profiles, environment placeholders, and source precedence.
2. Identify which service/application names and profiles consume the property. Preserve keys and types unless a coordinated contract change is requested.
3. Keep secret material externalized; do not add credentials, local machine paths, or private values to YAML.
4. Add focused configuration/context tests where feasible. Do not require live Git, Vault, Eureka, or Zipkin for ordinary unit tests.
5. Run relevant tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`); state any external systems not verified.
