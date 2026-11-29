# 05 — Settlement & Terminals

## 1. C4 Component Diagram

```mermaid
C4Component
    title Per-Location Payment and Equipment Setup - Components
    Container_Boundary(setup, "Settlement & Terminals Service") {
        Component(api, "Location Setup API", "Spring MVC / OpenAPI 3.1", "Reads and updates partner-owned pre-create payment/equipment preferences")
        Component(profile, "Location Setup Profile", "DDD aggregate", "Tracks supported payment method and product request codes per location")
        Component(catalog, "Acquirer Profile Catalog", "Configuration adapter", "Validates allowed pricing, software and product codes")
        Component(consumer, "Location Lifecycle Consumer", "Kafka adapter", "Associates verified MER add/remove and PFC metadata with requested setup")
        Component(readModel, "Setup Read Model", "Application layer", "Summarizes per-location requested setup and provider lifecycle")
        Component(outbox, "Outbox Adapter", "Kafka adapter", "Publishes non-sensitive setup preference changes")
    }
    ContainerDb(db, "Location Setup PostgreSQL", "PostgreSQL", "Per-location setup codes, product requests, inbox/outbox")
    ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "Location lifecycle and setup metadata events")
    Rel(api, profile, "Validates authorized profile changes")
    Rel(profile, catalog, "Checks configured supported values")
    Rel(profile, db, "Persists non-sensitive configuration")
    Rel(kafka, consumer, "Delivers MER/PFC lifecycle facts")
    Rel(consumer, readModel, "Updates location-linked projection")
    Rel(readModel, db, "Persists projection and inbox")
    Rel(outbox, kafka, "Publishes sanitized setup-change event")
```

## 2. Tech Stack & Runtime Isolation

Java 21+, Spring Boot 3.x/Security, PostgreSQL/Flyway, Kafka, OpenAPI 3.1, AsyncAPI 2.6, OpenTelemetry, and React 18+ Location Setup MFE. The service owns non-sensitive partner preferences for payment methods and requested equipment per location, plus a read-side association with MER lifecycle. Acquirer-supported profile/product catalogs are supplied through adapter configuration; provider payloads and transaction processing remain outside this slice.

## 3. Domain Model & Spring State Machine Persistence Schema

**Business responsibility:** validate and maintain location-level preferences included in the PARTIAL BAP request or used to reconcile hosted edits, including payment method selections (card and optionally ACH) and non-sensitive equipment/product type and quantity codes. The acquirer-hosted experience remains authoritative for the merchant's later edits, full location details, and submitted configuration.

**Owned aggregates:** `LocationSetupProfile` (partner application/location reference, enabled payment method codes, supported profile code, product/device model codes and quantity, opaque address/evidence references only); `LocationSetupProjection` (MER ID, native status and PFC metadata references from sanitized events). Do not duplicate legal/company/owner/contact/address PII or store raw bank account details. There is no independent bank-validation API, terminal-provisioning API, or settlement success stage in the supplied acquirer flow. Device products are requests attached to a location; the acquirer manages their completion.

**Consumed events:** `MerchantLocationAdded`, `MerchantLocationRemoved`, `MerchantLocationStatusObserved`, and PFC metadata lifecycle facts. **Published event:** `LocationSetupProfileChanged` with only location reference, payment method codes, product codes and version. No secrets, full addresses, free-form descriptions, or provider payloads. PFC credential availability is owned by slice 04.

There is no Spring State Machine for this read/setup domain. Optimistic locking protects edits made before handoff. After the merchant starts the hosted acquirer flow, it may edit the prefilled application; these changes must not be overwritten by a stale partner draft. The acquirer callback is the source of MER active/inactive status.

**PCI-DSS scope classification:** preferences and catalog codes only; no PAN/SAD, bank credentials, PFC secrets, terminal keys, payment transaction data, or raw settlement account numbers. Any PFC credential is accessed only through the dedicated slice 04 backend/vault boundary.

## 4. OpenAPI 3.1 & AsyncAPI 2.6 Contracts

`openapi.yaml` exposes tenant-scoped read/update of non-sensitive location payment/product preferences before acquirer handoff. It explicitly does not expose bank validation or direct terminal ordering operations absent from the source flow. `asyncapi.yaml` consumes sanitized MER lifecycle updates and publishes setup preference codes. The hosted acquirer application may change values; partner preferences are not authoritative after handoff.

## 5. Error Handling, Outbox Retry, & DLQ Strategy

Reject unsupported profile/product/payment-method combinations based on versioned acquirer configuration. Use expected-version checks and idempotent update keys. A removed MER is inactive, not deleted; do not make further requests against it. MER updates and location preference changes are independently correlated. Consumer retries use inbox deduplication; malformed events enter a redacted DLQ. No bank check, terminal-order success, or credential readiness is synthesized from a payment preference.

## 6. Security, RBAC, & PCI/PII Scope

Enforce tenant and application ownership and authorized partner/merchant roles. Store only non-sensitive codes and opaque references; company/location addresses and personal information remain in the owning intake/acquirer store. Do not store or log account/routing numbers, provider callbacks, PFC credential values, PAN/SAD/CVV/PIN/track data, or terminal keys. Keep payment preferences separate from payment credentials.

## 7. OpenTelemetry Spans, Metrics, & Alerts

Instrument profile validation and lifecycle event projection. Metrics include profile edits, unsupported catalog values, event lag, stale version conflicts, MER add/remove activity, and locations by bounded payment preference. Do not tag by merchant identifiers, address, product free text, account details, or credential reference. Alert on unknown configured codes, projection lag and stale setup references.

## 8. Non-Functional Requirements (Latency, SLA, Concurrency)

Profile read/write APIs target p95 <= 300 ms; event projection is asynchronous and observable by event time. Enforce supported request/quantity limits from adapter configuration and optimistic locking for concurrent changes. Availability target is 99.9%. No bank validation, terminal provisioning, or settlement completion SLA is claimed by this slice; acquirer-managed outcomes remain external.

## 9. Hexagonal Package Layout & Coding Agent Guardrails

```text
com.acquirer.onboarding.location-setup
  domain/profile/                 # Location payment/product preferences
  application/port/in/            # Read/update and lifecycle projection use cases
  application/port/out/           # Profile, catalog, inbox/outbox ports
  adapter/in/web/                 # Tenant-authorized preference API
  adapter/in/kafka/               # Sanitized MER/PFC lifecycle consumers
  adapter/out/catalog/             # Versioned acquirer profile/product catalog
  adapter/out/persistence/        # JPA, inbox/outbox, migrations
  adapter/out/kafka/               # Minimized preference events
  configuration/
```

Do not treat payment preferences as credentials or final acquirer state. Do not add a standalone bank-validation or terminal-host workflow unsupported by the flow. Preserve MER independence, honor hosted edits, keep addresses/PII out of events, and route all PFC secret access through slice 04.
