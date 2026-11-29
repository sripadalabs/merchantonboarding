# Global Architecture and Engineering Standards

## Technology and design baseline

- Services: Java 21 or later, Spring Boot 3.x, Spring Security, Spring Data/JPA where relational persistence is appropriate, PostgreSQL, Flyway migrations, OpenAPI 3.1, and AsyncAPI 2.6 contracts.
- Design: Domain-Driven Design bounded contexts and Hexagonal Architecture (`domain`, `application`, `ports`, `adapters`). Domain logic must not depend on Spring, Kafka, HTTP, or persistence implementations.
- Frontend: React 18 or later and independently built vertical-slice MFEs using Webpack or Vite Module Federation. The App Shell owns routing composition, authentication bootstrap, design-system integration, and compatible remote loading; it does not own domain state.
- Integration: Kafka with transactional outbox/inbox, versioned contracts, idempotent handlers, and W3C Trace Context. Synchronous REST is not used to hold open a user request while waiting for external provider workflows.
- Persistence: Database-per-service ownership, schema migrations, least-privilege service identities, UTC timestamps, and optimistic concurrency where aggregate conflicts must be detected.

## API and error standards

Every HTTP API is described in OpenAPI 3.1 and exposes a versioned resource path. Use UUID identifiers, explicit pagination limits, request validation, authorization at resource and tenant boundaries, and idempotency keys for retryable create/command operations. Return `202 Accepted` plus an operation/journey reference for asynchronous work; do not imply completion.

Errors use RFC 7807 Problem Details (`application/problem+json`) with `type`, `title`, `status`, `detail`, `instance`, and stable extension fields `code`, `correlationId`, and optional field-level `errors`. `detail` must be safe for the caller and must not expose stack traces, SQL, tokens, provider payloads, secrets, or protected data. Use the HTTP status that represents the failure; never return `200` with an error-shaped body.

## Event and transaction standards

Follow the topic and CloudEvents conventions in [`event-catalog.md`](event-catalog.md). Persist business state and outbox records atomically. At-least-once delivery is the baseline; all consumer effects must be idempotent. Do not invoke external HTTP providers while holding a database transaction or state-machine lock. Commands carry correlation, saga, causation, idempotency, and tenant metadata; events are emitted only for committed facts.

## Security, privacy, and PCI-DSS scope

Apply zero-trust service authentication (workload identity/mTLS or equivalent), OAuth 2.0/OIDC user authentication, short-lived tokens, least privilege, role- and tenant-scoped authorization, secret-manager-backed credentials, encrypted transport, and encryption at rest. Audit access to sensitive records and privileged decisions. Use synthetic data in non-production environments.

**PCI boundary:** Merchant onboarding handles acquirer enrollment, but cardholder data is not required for onboarding. The platform MUST NOT collect, process, persist, log, transmit, or expose Primary Account Number (PAN), Sensitive Authentication Data (SAD), PIN/PIN block, CVV/CVC, or track data. Payment card fields and terminal secrets belong only in the separately assessed payment/terminal environment. Terminal setup is represented by opaque references and non-sensitive configuration. Any discovered PAN/SAD is treated as an incident and handled under the organization's PCI response procedure; it is not copied into logs, Kafka, support tickets, or analytics.

PII and bank account data are classified and minimized per slice. The orchestrator persists only opaque IDs, stage outcomes, policy/reason codes, deadlines, and necessary evidence references. Do not place names, dates of birth, addresses, bank account/routing numbers, documents, raw provider responses, or contact details in event metadata, traces, metric labels, or logs. Store evidence in the approved encrypted document store, with authorization, retention, access audit, and malware scanning. Use opaque references and narrowly scoped temporary access.

## Observability and operations

Instrument HTTP, Kafka, database, and provider adapter boundaries with OpenTelemetry traces, metrics, and structured logs. Propagate `traceparent`/`tracestate` over HTTP and Kafka. Correlate with opaque `correlationId` and `sagaId`; do not use merchant IDs, email, names, account numbers, or unbounded identifiers as metric labels. Sanitize all error and log fields.

Every service publishes health/readiness endpoints, build/version metadata, dependency health, and golden signals (request rate, errors, latency, saturation). Configure SLOs, dashboards, actionable alerts, on-call ownership, runbooks, backup/restore verification, and tested disaster recovery. Alert on stale outbox backlog, consumer lag, retry/DLQ growth, provider latency/timeouts, saga age, and unexpected terminal-state rates.

## Quality, delivery, and change control

Every slice owns unit, contract, integration, and security tests for its behavior. CI validates OpenAPI/AsyncAPI and schema compatibility, migrations, dependency/license policies, static analysis, and container provenance. Deployments use backward-compatible expand/migrate/contract changes; rollback procedures account for irreversible external side effects. Changes to shared standards, state semantics, PCI boundary, or cross-slice contracts require ARB review and an ADR with impact, alternatives, risks, and rollout plan.

## RFC 7807 Problem Details shape

```json
{
  "type": "urn:acquirer:problem:validation",
  "title": "Request validation failed",
  "status": 400,
  "detail": "One or more fields are invalid.",
  "instance": "/v1/applications",
  "code": "VALIDATION_FAILED",
  "correlationId": "018f0000-0000-7000-8000-000000000003",
  "errors": [
    { "field": "business.countryCode", "code": "UNSUPPORTED_COUNTRY", "message": "Country is not supported." }
  ]
}
```

Problem type identifiers are stable URNs; deployment-specific API origins are supplied by the gateway and are not embedded in this shared schema.
