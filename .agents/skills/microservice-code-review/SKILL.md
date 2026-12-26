---
name: microservice-code-review
description: Review Config Server and shared configuration changes for source precedence, consumer compatibility, secret exposure, and regressions.
---

# Config Server review

Review the diff and report actionable findings by severity; do not rewrite code unless asked.

- Check YAML syntax, profile activation, import behavior, environment placeholders, and Git/native source precedence.
- Check property names/types against known consumers and identify downstream repositories that need coordinated changes.
- Check that credentials and sensitive URLs are not introduced and Vault values remain externalized.
- Distinguish configured integrations from services tested as reachable.
- Check focused tests/build results and list assumptions not verified by this repository.
