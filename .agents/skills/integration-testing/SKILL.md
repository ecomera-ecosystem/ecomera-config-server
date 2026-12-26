---
name: integration-testing
description: Verify Config Server application wiring, profile/source selection, or configuration retrieval behavior in this Spring Boot project.
---

# Config Server integration testing

1. Follow existing JUnit 5/Spring Boot test conventions and determine whether a test needs the server context or can test property loading directly.
2. Exercise native/Git source and profile selection only at the boundary affected by the change. Use a local fixture or controlled source rather than a production remote.
3. Assert the resolved property keys and precedence that consumers rely on; avoid logging secret values.
4. Keep Vault/Eureka/Zipkin availability out of ordinary tests unless the test explicitly provisions them.
5. Run targeted tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`); report environment constraints.
