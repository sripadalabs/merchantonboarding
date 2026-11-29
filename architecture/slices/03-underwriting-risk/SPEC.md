# 03 — Merchant Location Approval

## 1. C4 Component Diagram

```mermaid
C4Component
    title Per-MER Acquirer Approval Projection - Components
    Container_Boundary(approval, "Merchant Location Approval Service") {
        Component(consumer, "MER Lifecycle Consumer", "Kafka adapter", "Consumes verified location status and lifecycle facts")
        Component(projector, "Location Projector", "Application layer", "Projects each MER independently and retains removal history")
        Component(rollup, "Approval Aggregator", "Domain service", "Separates native BAP partial approval from per-location status")
        Component(api, "Location Status API", "Spring MVC / OpenAPI 3.1", "Returns authorized location status and parent-child summary")
        Component(review, "Approval Read Model", "DDD read model", "Tracks native location status without performing underwriting")
    }
    ContainerDb(db, "Location Status PostgreSQL", "PostgreSQL", "Per-MER native status, action history and aggregates")
    ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "Sanitized MER/BAP lifecycle facts")
    Rel(kafka, consumer, "Delivers merchant location lifecycle facts")
    Rel(consumer, projector, "Applies one MER delta idempotently")
    Rel(projector, review, "Persists native MER status")
    Rel(review, rollup, "Calculates parent/child summary")
    Rel(rollup, db, "Persists aggregate projection")
    Rel(api, review, "Queries per-location status and history")
```

## 2. Tech Stack & Runtime Isolation

Java 21+, Spring Boot 3.x/Security, PostgreSQL/Flyway, Kafka, OpenAPI 3.1, AsyncAPI 2.6, OpenTelemetry, and a React 18+ Location Status MFE. This slice is a read-side projection of acquirer underwriting/approval outcomes, not a bureau integration, scoring engine, or human underwriting authority. The acquirer performs its own compliance, risk and underwriting; the service cannot approve/decline or mutate an acquirer decision.

## 3. Domain Model & Spring State Machine Persistence Schema

**Business responsibility:** reflect each child MER's acquirer-native lifecycle and present parent/child progress under partial approval without flattening separate merchant locations into one status.

**Owned aggregates/read models:** `MerchantLocationApprovalProjection` (BAP ID, MER ID, partner reference, native MER status/description, action reference and timestamp); `BAPLocationSummary` (counts and links between parent native status and child native statuses); append-only location observation history. Maintain one projection per MER. A callback for one location cannot update siblings. Removed children remain in history with their native inactive status and are excluded from active-location readiness counts.

**Consumed events:** `MerchantLocationAdded`, `MerchantLocationRemoved`, `MerchantLocationStatusObserved`, and parent `AcquirerApplicationStatusObserved`. **Published events:** none required; clients query the read model. `PARTIAL_APPROVAL` is a parent BAP-native status and does not mean each location is approved. Native child status `ACTIVE` does not mean all PFCs have been retrieved. Unknown status values are preserved but never treated as approval.

No separate internal underwriting lifecycle or Spring State Machine is introduced. PostgreSQL uses optimistic versioning on each MER projection and idempotent callback/event keys; parent rollups are reproducible from child records and cannot be authoritative over provider status.

**PCI-DSS scope classification:** opaque BAP/MER references and status metadata; no raw application data, decision evidence, payment credentials, or cardholder data. PII remains in Intake and the acquirer-managed application.

## 4. OpenAPI 3.1 & AsyncAPI 2.6 Contracts

`openapi.yaml` supports paginated BAP location queries and individual MER status/history reads. Responses expose native status as provider-owned values, parent partial/full approval independently, and an explicit internal credential-readiness summary sourced from PFC metadata; never infer active payment credentials from approval alone. `asyncapi.yaml` consumes sanitized per-location and parent lifecycle facts. The service publishes no underwriting decision events.

## 5. Error Handling, Outbox Retry, & DLQ Strategy

Apply event/action deduplication and expected version checks per MER. Old or repeated callbacks cannot regress a location; unknown statuses are retained and flagged. Do not remove a child merely because it is absent from a later callback payload; only an explicit verified remove action sets it inactive. Transient consumer failures use bounded retries and inbox deduplication; poison data goes to a redacted DLQ and operational alert. Roll-up recalculation failure does not alter provider-native status and can be rebuilt.

## 6. Security, RBAC, & PCI/PII Scope

Require OIDC and enforce tenant/partner ownership of BAP and MER IDs. Underwriting/review staff can read only authorized assignments; this service grants no decision or override permissions. Treat native descriptions as untrusted text and escape on render. Store opaque references/status only; no owner details, contact/address data, credentials, PAN/SAD, callback bodies, or free-form review notes. Audit privileged status access.

## 7. OpenTelemetry Spans, Metrics, & Alerts

Trace event receipt, projection updates, version conflicts, roll-up calculation and queries. Metrics include active/inactive MER counts, locations by bounded native status, partial-approval duration, per-location projection age, duplicate/stale/unknown events, consumer lag and API RED metrics. Never tag by MER/BAP IDs or provider description. Alert on unknown native statuses, parent-child inconsistencies and stale location events.

## 8. Non-Functional Requirements (Latency, SLA, Concurrency)

Location status reads target p95 <= 300 ms with cursor pagination. Parallel MER callbacks are independently versioned and must not serialize on a whole-BAP lock. Parent aggregates are eventually consistent within the measured event lag and are explicitly marked with observation time. Availability target is 99.9%. Acquirer review/approval timing is provider-managed; no internal underwriting SLA or inferred deadline is promised.

## 9. Hexagonal Package Layout & Coding Agent Guardrails

```text
com.acquirer.onboarding.locationapproval
  domain/location/               # Per-MER native status projection
  domain/aggregation/            # Parent/child read-model rules
  application/port/in/            # Consume lifecycle and query use cases
  application/port/out/           # Projection/inbox repository ports
  adapter/in/kafka/               # Sanitized lifecycle event consumers
  adapter/in/web/                 # Tenant-authorized status API
  adapter/out/persistence/        # JPA, inbox, migration, rebuild
  configuration/
```

Do not implement KYB/KYC or underwriting decisions. Keep native BAP status, native MER status, and internal PFC readiness distinct. Process add/remove actions explicitly, retain child history, and never infer approval from status descriptions or missing children.
