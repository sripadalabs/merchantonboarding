# 04 — MID Provisioning

## 1. C4 Component Diagram

```mermaid
C4Component
    title MID Provisioning - Components
    Container_Boundary(provisioning, "MID Provisioning Service") {
        Component(api, "Provisioning Status API", "Spring MVC", "Returns authorized status and safe operational actions")
        Component(handler, "Provision MID Handler", "Kafka adapter", "Deduplicates approved provisioning commands")
        Component(request, "Provisioning Request", "DDD aggregate", "Owns request lifecycle, acquirer correlation, and MID reference")
        Component(adapter, "Acquirer Host Adapter", "Hexagonal adapter", "Maps commands and responses to host protocol")
        Component(reconcile, "Reconciliation Worker", "Scheduled adapter", "Resolves ambiguous host acknowledgements without duplicate creation")
        Component(outbox, "Inbox / Outbox", "Kafka + PostgreSQL", "Durable command handling and normalized outcome publication")
    }
    ContainerDb(db, "Provisioning PostgreSQL", "PostgreSQL", "Requests, host references, inbox/outbox")
    ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "Provision commands and provisioning outcomes")
    System_Ext(host, "Core Acquirer Host", "Merchant identifier provisioning")
    Rel(kafka, handler, "Delivers ProvisionMID")
    Rel(handler, request, "Creates idempotent provisioning request")
    Rel(request, adapter, "Submits approved request")
    Rel(adapter, host, "Authenticated host protocol")
    Rel(reconcile, adapter, "Queries status for ambiguous results")
    Rel(request, db, "Persists request and outcome intent")
    Rel(outbox, kafka, "Publishes MIDProvisioned or failure")
    Rel(api, request, "Reads status and permitted exception actions")
```

## 2. Tech Stack & Runtime Isolation

Java 21+, Spring Boot 3.x/Security, PostgreSQL/Flyway, Kafka, OpenAPI 3.1, AsyncAPI 2.6, OpenTelemetry, and React 18+ MID Provisioning MFE. The service has a dedicated database, Kafka identity, host network egress, secrets, and deployment lifecycle. Acquirer host connectivity is isolated in a protocol adapter with explicit connection pools, timeouts, circuit breakers, and reconciliation capability.

## 3. Domain Model & Spring State Machine Persistence Schema

**Business responsibility:** submit approved merchant provisioning requests to the core acquirer, track host acknowledgement, safely reconcile ambiguous outcomes, and publish the authoritative MID reference/result.

**Owned aggregates:** `ProvisioningRequest` (application/decision references, request version, status, stable host idempotency token); `AcquirerMerchantReference` (opaque internal merchant ID and host reference); `ProvisioningAttempt` (attempt, host correlation, submitted/acknowledged timestamps, normalized outcome). The acquirer host remains authoritative for host-side merchant records; this service owns integration lifecycle and mapping.

**Published domain events:** `MIDProvisioned`, `ProvisioningFailed`, `ProvisioningException`. **Consumed orchestrator commands:** `ProvisionMID`, `CancelProvisioning`. Only a final approved decision can initiate provisioning; command includes decision ID, application revision, and correlation metadata.

**PCI-DSS scope classification:** out of CDE for merchant identity provisioning. No cardholder data or terminal cryptographic secrets are accepted. Merchant identifiers and host correlation values are restricted operational data and must be masked where required. Do not interpret a MID as a payment credential.

Persistence uses optimistic versioning and inbox/outbox transactions. Host operations use a deterministic idempotency key when supported. If an acknowledgement is lost and the host cannot guarantee idempotency, query/reconcile by stable request reference before retrying; ambiguous state becomes an exception/manual operation, not a blind duplicate create.

## 4. OpenAPI 3.1 & AsyncAPI 2.6 Contracts

REST provides provisioning status, safe lookup by internal request/MID reference, and permissioned retry/reconciliation actions. Sensitive host payloads are not exposed. AsyncAPI documents consumed `ProvisionMID`/`CancelProvisioning` commands and published `MIDProvisioned`, `ProvisioningFailed`, and `ProvisioningException` events. Events carry opaque application/request references, outcome, and reason code; no host credentials or full host response.

## 5. Error Handling, Outbox Retry, & DLQ Strategy

Validate final underwriting approval and revision before command acceptance. Distinguish deterministic host rejection, transient transport failure, and unknown acknowledgement. Retry transient requests only with host idempotency; query status first after ambiguous outcomes. Apply circuit breakers and bounded backoff; do not hold Kafka consumer threads or database transactions across host calls. Durable attempt and outbox state allow recovery. Bad commands or incompatible schemas go to DLQ, alert operations, and require audited replay. Provisioning timeout routes an exception to the orchestrator/manual review path.

## 6. Security, RBAC, & PCI/PII Scope

Use mutually authenticated service-to-host connections or approved equivalent, dedicated secret-manager credentials, egress allowlists, and rotation. Authorize staff status/retry/reconcile actions by role and assignment; audit all host mutations. Mask identifiers in logs; never log host request/response bodies, credentials, PAN/SAD, terminal keys, or sensitive account fields. Restrict host reference access and encrypt stored records/backups. This slice is not permitted to provision or store cardholder data.

## 7. OpenTelemetry Spans, Metrics, & Alerts

Trace command acceptance, host request (with no payload), acknowledgement, reconciliation, and event publication; correlate by opaque request reference. Metrics include provision volume/outcomes, host latency/timeouts, unknown acknowledgements, retry/reconciliation age, host circuit state, outbox lag, and DLQ count. Use bounded outcome/reason labels only. Page on host unavailability, growing ambiguous queue, duplicate-risk detection, SLA-age breach, and event-delivery backlog.

## 8. Non-Functional Requirements (Latency, SLA, Concurrency)

Status API p95 <= 300 ms and command durable acceptance p95 <= 500 ms. Host completion is asynchronous and measured against a negotiated acquirer SLA; the workflow default vendor deadline is 24 hours. Enforce host concurrency and per-tenant throttles, bounded reconciliation work, and durable at-least-once messaging. API availability objective is 99.9%; host-dependent completion is reported separately. Recovery must reconcile in-flight operations before accepting unsafe retries.

## 9. Hexagonal Package Layout & Coding Agent Guardrails

```text
com.acquirer.onboarding.provisioning
  domain/request/                # ProvisioningRequest, attempt, MID reference
  application/port/in/           # Provision, query, retry, reconcile use cases
  application/port/out/          # Repository, host, outbox, clock ports
  adapter/in/kafka/              # Provisioning command consumer
  adapter/in/web/                # Status and authorized operations API
  adapter/out/acquirer/          # Core host protocol adapter
  adapter/out/persistence/       # JPA, inbox/outbox, migrations
  adapter/out/scheduler/         # Durable reconciliation worker
  configuration/
```

Never retry an ambiguous create without idempotency or a host status query. Do not store card data or host secrets, call the host inside a transaction, or claim success before host confirmation. Preserve the final underwriting decision reference and audit all operator intervention. Contract tests cover duplicate commands, lost acknowledgements, replay, and schema evolution.
