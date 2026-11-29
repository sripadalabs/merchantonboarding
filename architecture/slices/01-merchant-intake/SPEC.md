# 01 — Merchant Intake

## 1. C4 Component Diagram

```mermaid
C4Component
    title Merchant Intake - Components
    Container_Boundary(intake, "Merchant Intake Service") {
        Component(api, "Partner Intake API", "Spring MVC / OpenAPI 3.1", "Validates and accepts minimum/recommended partner-known data")
        Component(usecase, "Create Boarding Application Use Case", "Application layer", "Reserves idempotency, calls acquirer adapter, persists returned IDs")
        Component(aggregate, "Partner Boarding Request", "DDD aggregate", "Owns partner reference, parent data and location request set")
        Component(mapper, "Acquirer Boarding Adapter", "Hexagonal adapter", "Maps sanitized internal fields to configured PARTIAL create contract")
        Component(outbox, "Outbox Publisher", "Kafka adapter", "Publishes IDs and status metadata only")
    }
    ContainerDb(db, "Intake PostgreSQL", "PostgreSQL", "Application data, encrypted PII, BAP/MER mapping, inbox/outbox")
    ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "Sanitized application-created facts")
    System_Ext(acquirer, "Acquirer Boarding API", "Synchronous BAP/MER creation and hosted launch URL")
    Rel(api, usecase, "Validates authenticated partner request")
    Rel(usecase, aggregate, "Creates idempotent application request")
    Rel(usecase, mapper, "Submits PARTIAL application")
    Rel(mapper, acquirer, "Authenticated HTTPS")
    Rel(aggregate, db, "Persists request and provider IDs")
    Rel(usecase, db, "Commits response and outbox atomically")
    Rel(outbox, kafka, "Publishes BAP/MER references only")
```

## 2. Tech Stack & Runtime Isolation

Java 21+, Spring Boot 3.x, Spring Security, PostgreSQL/Flyway, Kafka, OpenAPI 3.1, AsyncAPI 2.6, OpenTelemetry, and React 18+ Merchant Intake MFE. Intake owns partner-captured application data and the synchronous create interaction. Acquirer endpoints, authentication, API versions, request/response field mapping, allowed pricing/software profiles, and timeout/reconciliation behavior live in the `AcquirerBoardingAdapter` configuration, never the domain model. The adapter returns the exact BAP ID and initial MER IDs before the API acknowledges success.

## 3. Domain Model & Spring State Machine Persistence Schema

**Business responsibility:** collect partner-known minimum/recommended parent and location fields; create a `PARTIAL` acquirer BAP with stable partner references; persist synchronously returned BAP/MER mappings; provide the hosted launch handoff.

**Owned aggregates:** `PartnerBoardingApplication` (tenant, partner reference/idempotency key, BAP ID, native status, company legal name, agreed pricing/software profile, primary-contact reference and status); `MerchantLocationRequest` (partner MER reference, DBA, optional industry/site/payment preference/product request); `AcquirerResourceLink` (BAP ID/reference and child MER IDs/references). PII such as contacts, owners, legal and shipping addresses is encrypted at rest and excluded from event payloads. Hosted merchant edits become acquirer-owned; a stale partner snapshot must not overwrite those edits.

**Synchronous create contract:** require `applicationType=PARTIAL`, unique partner reference, agreed pricing profile/software name, primary contact, and at least one location with DBA and partner reference. Optional fields include legal address, ownership details, location industry/website/payment-before-delivery selection, supported ACH preferences, and product/equipment request. The adapter maps only configured fields and values, sends one authenticated HTTPS request, and returns BAP ID, each initial MER ID, native statuses, timestamps, and a hosted experience launch URL. Persist the IDs/mapping before success. On timeout after possible acceptance, reconcile by partner reference before retry to prevent duplicate BAP creation.

The launch URL is a short-lived bearer capability. Return it only to the authorized merchant launch flow with `Cache-Control: no-store`; never persist it in normal application tables, log/trace it, place it in Kafka, or send it as a referrer. The acquirer-hosted page displays and allows editing of the supplied values. It owns the remainder of required data collection, location modifications, and final application submission/MPA signing.

**Published event:** `BoardingApplicationCreated` includes opaque BAP ID/reference, initial MER IDs/references, and bounded native status only. **Consumed commands:** none for BAP create; this is a synchronous authenticated API operation. The create response's action/result code is recorded in redacted form for troubleshooting.

**PCI-DSS scope classification:** partner intake handles PII and restricted business data but MUST reject PAN, SAD, CVV/CVC, PIN, track data, payment credentials, and terminal secrets. PFC credentials are not accepted here. No Spring State Machine is persisted in this slice. PostgreSQL uses optimistic versioning, encrypted sensitive columns, and Flyway migrations.

## 4. OpenAPI 3.1 & AsyncAPI 2.6 Contracts

`openapi.yaml` defines `POST /v1/boarding-applications` with the PARTIAL request and a synchronous `201` response containing BAP ID, initial MER IDs, native statuses, and hosted launch URL. `GET` returns the partner-authorized minimized application projection; it never replays an expired launch URL. Validation errors are RFC 7807 and redact field values. `asyncapi.yaml` publishes only an ID/status projection after commit. No PII or launch URL crosses Kafka.

## 5. Error Handling, Outbox Retry, & DLQ Strategy

Validate agreed product/pricing/software codes, required legal/contact/location fields, distinct partner references, and supported jurisdiction/profile combinations before contacting the acquirer. Same idempotency key/reference with same request returns the original BAP/MER response; conflicting payload returns `409`. If provider outcome is ambiguous, mark the request `RECONCILIATION_REQUIRED` and query by partner reference before retry. Do not retry create blindly. Persist the response/IDs and `BoardingApplicationCreated` outbox row atomically. Outbox delivery is at least once; DLQ contains only IDs and bounded reason codes.

## 6. Security, RBAC, & PCI/PII Scope

Authenticate partner services and merchant users; enforce tenant/object scope before BAP access. Encrypt company/contact/owner/address data at rest and in transit, apply purpose limitation and deletion/retention rules, and restrict support access. Acquirer credentials are stored in the secrets manager and used only by the adapter. The hosted URL is treated as a bearer secret; use no-store responses, restrictive referrer policy, allowlisted frame origins, and never write it to browser storage/analytics. No cardholder data or PFC secret value is collected or returned.

## 7. OpenTelemetry Spans, Metrics, & Alerts

Instrument request validation, idempotency reservation, adapter call outcome/latency, BAP/MER response persistence, and outbox. Propagate trace context but redact payloads and launch URL. Metrics include create requests/outcomes, reconciliation age, duplicate/conflict rates, API latency, profile validation failures, returned location count, outbox age and DB saturation. Alert on ambiguous creates, profile drift, elevated provider errors and ID mappings not durably persisted.

## 8. Non-Functional Requirements (Latency, SLA, Concurrency)

Partner validation and local persistence target p95 <= 400 ms. Synchronous create latency necessarily includes the acquirer response and is governed by configured connect/read timeouts and provider SLO, not a local completion guarantee. API availability target is 99.9%; track provider availability separately. Enforce bounded request size/location count from acquirer contract, per-tenant rate limits, idempotency retention, and optimistic concurrency for draft edits. Reconciliation must recover a lost synchronous response without duplicate BAP creation.

## 9. Hexagonal Package Layout & Coding Agent Guardrails

```text
com.acquirer.onboarding.intake
  domain/boarding/               # Partner request, BAP/MER references, invariants
  application/port/in/           # Create, query and launch handoff use cases
  application/port/out/          # Repository, acquirer, outbox, clock ports
  adapter/in/web/                # Tenant-authorized REST API
  adapter/out/acquirer/           # Versioned PARTIAL create wire adapter
  adapter/out/persistence/       # Encrypted mappings, inbox/outbox, migrations
  adapter/out/kafka/              # Sanitized outbox publisher
  configuration/
```

Never put PII or launch URL in Kafka/logs/traces. Do not treat the initial partner data as final after hosted handoff; the merchant can edit it. Do not call provider APIs inside a database transaction or create a BAP twice after an ambiguous timeout. Preserve the synchronous BAP/MER IDs and stable partner references; keep provider-specific enum mappings out of domain logic.
