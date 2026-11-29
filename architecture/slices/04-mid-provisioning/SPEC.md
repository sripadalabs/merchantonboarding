# 04 — Platform Configuration & Credentials

## 1. C4 Component Diagram

```mermaid
C4Component
    title Per-MER Platform Configuration - Components
    Container_Boundary(provisioning, "Platform Configuration Service") {
        Component(consumer, "PFC Retrieval Consumer", "Kafka adapter", "Accepts commands containing MER/PFC IDs only")
        Component(request, "Platform Configuration Reference", "DDD aggregate", "Tracks one or more PFCs independently for each MER")
        Component(adapter, "Acquirer PFC Adapter", "Hexagonal adapter", "Retrieves active configuration by MER and PFC ID")
        Component(vault, "Credential Vault Adapter", "Secrets port", "Writes returned secret fields to approved vault")
        Component(api, "Credential Retrieval API", "Spring MVC / OpenAPI 3.1", "Allows privileged backend retrieval with no-store response")
        Component(outbox, "Inbox / Outbox", "Kafka + PostgreSQL", "Publishes readiness metadata and vault references only")
    }
    ContainerDb(db, "PFC Metadata PostgreSQL", "PostgreSQL", "MER/PFC IDs, types, status and opaque vault references")
    ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "ID-only PFC retrieval commands and result metadata")
    System_Ext(acquirer, "Acquirer Platform Configuration API", "Reads PFC details using MER and PFC IDs")
    System_Ext(vaultSystem, "Platform Secrets Vault", "Restricted credential storage")
    Rel(kafka, consumer, "Delivers PFC retrieval intent")
    Rel(consumer, request, "Validates MER/PFC relationship")
    Rel(request, adapter, "Retrieves active PFC")
    Rel(adapter, acquirer, "Authenticated HTTPS")
    Rel(adapter, vault, "Passes secret material in memory only")
    Rel(vault, vaultSystem, "Stores credential values")
    Rel(vault, db, "Returns opaque vault reference")
    Rel(request, db, "Persists per-PFC lifecycle")
    Rel(outbox, kafka, "Publishes sanitized availability/failure event")
    Rel(api, request, "Authorizes backend credential access")
```

## 2. Tech Stack & Runtime Isolation

Java 21+, Spring Boot 3.x/Security, PostgreSQL/Flyway, Kafka, OpenAPI 3.1, AsyncAPI 2.6, OpenTelemetry, and a React 18+ Credential Readiness MFE that displays metadata only. The PFC adapter has dedicated provider credentials, restricted egress, isolated workload identity, and a direct secrets-vault client. Credential values exist only transiently in the retrieval process and vault transport; they are excluded from normal application persistence, eventing, logs, traces, and browser delivery.

## 3. Domain Model & Spring State Machine Persistence Schema

**Business responsibility:** after a verified MER-active callback exposes one or more PFC IDs, retrieve each platform configuration using the `(MER ID, PFC ID)` pair, validate the response relationship/status, securely persist secret material in the approved vault, and report readiness without leaking credentials.

**Owned aggregates:** `PlatformConfigurationReference` (MER ID, PFC ID, provider configuration type, credential type such as card/ACH where reported, native status, last retrieval attempt, secret-vault reference, retrieval state); `CredentialRetrievalAttempt` (opaque request/action ID, timestamps, bounded result code, vault write result). One MER may have multiple PFCs; each is independently ready or pending. A provider response for a different MER/PFC is rejected and escalated.

**Consumed command:** `RetrievePlatformConfigurationCredentials` with only MER/PFC IDs and correlation/idempotency metadata. **Published events:** `PlatformConfigurationCredentialsAvailable` with PFC metadata and opaque vault reference only, or bounded `PlatformConfigurationRetrievalFailed`. Never publish secret values, secret field names, partial secrets, API keys, or provider response bodies.

The partner retrieves credentials through the authenticated backend `GET /v1/merchants/{merId}/platform-configurations/{pfcId}` only when native PFC/MER status and retrieval policy permit. Return secret material only to an authorized server-side payment integration, with `Cache-Control: no-store`; no browser, BFF cache, analytics, or ordinary application logs. Support multiple configured PFCs per MER. There is no separate platform MID creation step: the acquirer creates BAP/MER/PFC resources.

**PCI-DSS scope classification:** PFC credential values are high-impact payment secrets that may authorize payment processing. This service is isolated and must be treated as potentially in/connected-to CDE pending QSA/security confirmation. Store credentials only in the approved vault, use least-privilege retrieval policies and audited reads, and keep downstream processing boundary separate. No PAN/SAD/CVV/PIN/track data is handled here.

Metadata and attempts use PostgreSQL optimistic versioning and inbox/outbox. Secret values are not persisted to service SQL. A vault secret version/reference may be persisted; apply rotation and expiry policy based on acquirer contract.

## 4. OpenAPI 3.1 & AsyncAPI 2.6 Contracts

`openapi.yaml` defines readiness metadata reads and a privileged backend credential retrieval operation keyed by MER ID/PFC ID. The response schema is sanitized and secret fields have no examples; responses require `Cache-Control: no-store, private` and use tight client authorization. `asyncapi.yaml` consumes ID-only retrieval commands and publishes only PFC IDs, credential type/gateway metadata, retrieval state, and opaque vault reference. Credentials never cross Kafka.

## 5. Error Handling, Outbox Retry, & DLQ Strategy

Do not retrieve until the MER is natively active and the acquirer has supplied the PFC ID. Handle provider timeout as an ambiguous read and safely retry retrieval by the same MER/PFC pair; use configured limits and backoff. Validate response MER ID, PFC ID, active status, and expected response schema before vault write. A vault failure leaves state pending and emits no availability event. A wrong-resource response is a security incident. Persist retrieval metadata and outbox event atomically after vault write; duplicate commands are idempotent. DLQ contains only IDs and bounded errors, never response bodies or credentials.

## 6. Security, RBAC, & PCI/PII Scope

Use backend service credentials only, workload identity, mTLS or configured provider auth, egress allowlists, and vault-native encryption/key rotation. Separate vault read permission from status-read roles; no merchant browser/staff UI may read credential material. Enforce tenant and MER/PFC ownership on every retrieval. Add immutable, secret-safe audit records for who/which workload retrieved a vault reference and when. Credential values must not enter logs, traces, database rows, Kafka, DLQ, support tickets or screenshots. This boundary's PCI scope is formally approved by the security/QSA owner before production.

## 7. OpenTelemetry Spans, Metrics, & Alerts

Instrument retrieval request, response validation, vault write/read, and event publishing with redacted span attributes. Metrics include retrieval attempts/outcomes, PFCs pending/available by bounded credential type, provider latency/timeouts, schema mismatch, wrong-resource response, vault failure, rotation age, outbox age and DLQ. Never tag by MER/PFC IDs or secret/vault values. Page on vault unavailability, mismatched response identifiers, unauthorized access, secret leakage indicators, and PFCs pending beyond configured provider policy.

## 8. Non-Functional Requirements (Latency, SLA, Concurrency)

Metadata reads target p95 <= 300 ms. Credential retrieval is an authenticated backend operation whose latency is bounded by the acquirer API and vault; use configurable timeouts, limited concurrency, circuit breaking and safe retries. Never return credentials before a successful vault write and verified PFC association. Availability target for metadata API is 99.9%; credential retrieval SLO is tracked separately. Support multiple PFCs and independent location progress; do not make BAP approval wait for credential retrieval unless required by explicit partner readiness policy.

## 9. Hexagonal Package Layout & Coding Agent Guardrails

```text
com.acquirer.onboarding.platformconfiguration
  domain/pfc/                    # PFC metadata and retrieval state
  application/port/in/            # Retrieve, query and authorize use cases
  application/port/out/           # PFC repository, acquirer, vault, outbox ports
  adapter/in/kafka/               # ID-only retrieval consumer
  adapter/in/web/                 # Privileged backend retrieval API
  adapter/out/acquirer/           # Versioned PFC response adapter
  adapter/out/vault/               # Secrets manager integration
  adapter/out/persistence/        # Metadata/inbox/outbox only
  configuration/
```

Never put credentials in Kafka, SQL, logs, traces, audit text, browser state, or DLQs. Do not fetch before native MER/PFC readiness, skip MER/PFC response matching, or mark ready before vault commit. Keep per-location multiple PFC lifecycle independent. Preserve the acquirer adapter boundary and security/QSA scope decision.
