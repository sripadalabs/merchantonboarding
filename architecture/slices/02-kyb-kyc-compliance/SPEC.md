# 02 — Acquirer Application Status

## 1. C4 Component Diagram

```mermaid
C4Component
    title Acquirer BAP Status Projection - Components
    Container_Boundary(status, "Acquirer Application Status Service") {
        Component(consumer, "BAP Status Consumer", "Kafka adapter", "Consumes verified parent status facts")
        Component(projector, "Native Status Projector", "Application layer", "Preserves BAP native code, description and previous status")
        Component(readApi, "BAP Status API", "Spring MVC / OpenAPI 3.1", "Returns parent status timeline to authorized users")
        Component(history, "Status History", "DDD read model", "Audits acquirer status/action observations without inventing review steps")
    }
    ContainerDb(db, "Status Projection PostgreSQL", "PostgreSQL", "Parent BAP status history and latest projection")
    ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "Verified sanitized orchestrator lifecycle events")
    Rel(kafka, consumer, "Delivers acquirer application status observations")
    Rel(consumer, projector, "Applies idempotent BAP update")
    Rel(projector, history, "Stores native status observation")
    Rel(history, db, "Persists projection and action identity")
    Rel(readApi, history, "Queries authorized BAP timeline")
```

## 2. Tech Stack & Runtime Isolation

Java 21+, Spring Boot 3.x, Spring Security, PostgreSQL/Flyway, Kafka, OpenAPI 3.1, AsyncAPI 2.6, OpenTelemetry, and a React 18+ BAP Status MFE. This slice is a read-side projection of acquirer-managed application progress, not an internal compliance decision engine. It owns no acquirer API credentials or webhook endpoint. Its input is the orchestrator's verified, sanitized status event.

## 3. Domain Model & Spring State Machine Persistence Schema

**Business responsibility:** present the parent BAP lifecycle as reported by the acquirer, including known native statuses such as `IN_PROGRESS`, `PARTIAL_APPROVAL`, and `APPROVED`; retain acquirer-supplied status descriptions such as signature/pending/review milestones as untrusted display metadata with safe rendering. Do not invent separate internal KYB/KYC, MPA-signature, underwriting, or risk outcomes. MPA signing and the review processes are acquirer-managed; the projection changes only when the verified acquirer callback reports a change.

**Owned aggregates/read models:** `BAPStatusProjection` (opaque BAP ID/reference, native status string, native description, previous native status/description, observed timestamps, provider action reference, mapping version); `BAPStatusObservation` append-only event record. Native status is preserved verbatim as a bounded provider field, separately from any platform display bucket. Unknown values render as “status update received” and are surfaced for adapter mapping, never interpreted as approved.

**Consumed event:** `AcquirerApplicationStatusObserved` from the orchestrator, containing no PII, hosted URL or raw payload. **Published event:** none required; clients query the read API. This service does not consume commands for KYC/KYB or decide approval. It has no Spring State Machine; projection writes use optimistic versioning and event-id/action-id deduplication.

**PCI-DSS scope classification:** status/reference metadata only, outside the intended CDE. No personal application data, credentials, PAN/SAD, provider payload or raw status callback body is retained. The source callback audit remains restricted to the orchestrator.

## 4. OpenAPI 3.1 & AsyncAPI 2.6 Contracts

`openapi.yaml` exposes authorized BAP status and paginated history by BAP ID. Native status and description are clearly labelled as acquirer-provided; the API does not claim that `APPROVED` means every MER has usable credentials. `asyncapi.yaml` subscribes to sanitized BAP status observations. No callback or hosted URL is accepted or relayed here.

## 5. Error Handling, Outbox Retry, & DLQ Strategy

Deduplicate by event ID and provider action reference. Reject mismatched BAP references and stale event versions; retain a redacted audit of ignored stale updates. Unknown status values are stored as unknown native strings within bounds and alerted for mapping. Consumer uses an inbox transaction and bounded retry for transient failures; malformed/unsupported events are sent to a sanitized DLQ. Never map absence of an event or status-description text to approval.

## 6. Security, RBAC, & PCI/PII Scope

Require OIDC and enforce tenant/partner authorization on every BAP query. Operations staff access is audited. Escape provider status descriptions as plain text; do not render markup or URLs. The service stores no merchant names, contact data, hosted URLs, application forms, credentials or cardholder data. Keep API responses cache-controlled according to tenant access and avoid exposing raw acquirer action metadata beyond authorized roles.

## 7. OpenTelemetry Spans, Metrics, & Alerts

Instrument Kafka consumption, projection version conflicts, read API and status age. Bounded metrics include known/unknown native status, duplicate/stale events, projection lag and consumer lag. No BAP ID, partner reference, description text, PII or provider payload as a metric label. Alert on unknown native values, stale parent status, DLQ growth and projection lag.

## 8. Non-Functional Requirements (Latency, SLA, Concurrency)

Status reads target p95 <= 300 ms; projection updates are asynchronous after durable orchestrator event publication. Availability target is 99.9%. Read-model lag is measured separately from acquirer callback delivery, which is an external dependency. Use cursor pagination and bounded history retention. No service-defined deadline may be presented as the acquirer's review SLA.

## 9. Hexagonal Package Layout & Coding Agent Guardrails

```text
com.acquirer.onboarding.acquirerstatus
  domain/projection/             # Native BAP status and append-only observations
  application/port/in/            # Consume event and query history use cases
  application/port/out/           # Projection repository and inbox ports
  adapter/in/kafka/               # Sanitized orchestrator event consumer
  adapter/in/web/                 # Tenant-authorized status API
  adapter/out/persistence/        # JPA, inbox, migrations
  configuration/
```

Do not implement internal KYB/KYC stages, reinterpret provider descriptions as trusted workflow states, or make decisions on behalf of the acquirer. Preserve unknown native values, enforce tenant scope, and keep the read model derived only from verified events.
