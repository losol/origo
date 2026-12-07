---
"@eventuras/logger": minor
---

Support OpenTelemetry JS 3.x alongside 2.x.

OpenTelemetry JS 3 (`@opentelemetry/sdk-logs` 3.x) moved the logs API into `@opentelemetry/api` 1.10, which keeps its global provider apart from `@opentelemetry/api-logs`. `setupOpenTelemetryLogger()` without options read only the `api-logs` global, so a provider registered the 3.x way never received records, and nothing reported it.

Without options, the logger now emits to the global provider of both APIs. In an app on one line, the other API holds an empty proxy that drops records, so each record still reaches one provider. A provider registered with both APIs is emitted to once.

The `@opentelemetry/sdk-logs` peer range now allows 3.x, and `@opentelemetry/api` is an optional peer.
