# 01 — Merchant Intake

## 1. C4 Component Diagram

```mermaid
C4Component
    title Merchant Intake - Components
    Container_Boundary(intake, "Merchant Intake Service") {
        Component(controller, "Application API", "Spring MVC", "Creates drafts, validates submissions, returns application status")
        Component(usecase, "Intake Use Cases", "Application layer", "Coordinates aggregate operations and submission")
        Component(aggregate, "Merchant Application", "DDD aggregate", "Owns application answers, revision, status, and evidence references")
        Component(validation, "Submission Policy", "Domain service", "Applies required-field and eligibility rules")
        Component(outbox, "Outbox Adapter", "Kafka adapter", "Publishes committed application facts")
        Component(evidence, "Evidence Adapter", "Blob-store port", "Issues scoped upload references and verifies evidence metadata")
    }
    ContainerDb(db, "Intake PostgreSQL", "PostgreSQL", "Drafts, revisions, submission records, outbox, inbox")
    ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "Commands and domain events")
    System_Ext(blob, "Document Blob Store", "Encrypted evidence objects")
    Rel(controller, usecase, "Dispatches validated request")
    Rel(usecase, aggregate, "Executes domain behavior")
    Rel(aggregate, validation, "Checks submission policy")
    Rel(usecase, db, "Persists aggregate and outbox atomically")
    Rel(outbox, kafka, "Publishes ApplicationSubmitted")
    Rel(usecase, evidence, "Validates opaque evidence references")
    Rel(evidence, blob, "Scoped metadata access")
    Rel(kafka, usecase, "Delivers intake commands")
```

## 2. Tech Stack & Runtime Isolation

Java 21+, Spring Boot 3.x, Spring MVC/Security, PostgreSQL, Flyway, Kafka, OpenAPI 3.1, AsyncAPI 2.6, OpenTelemetry, React 18+ Merchant Intake MFE, and platform Module Federation conventions. Intake is an independently deployable service with a dedicated database, workload identity, migration stream, Kafka ACLs, encryption keys, and deployment pipeline. The frontend calls the BFF/API; it does not connect to the database or Kafka.

The service owns application capture and acceptance, not compliance decisions, underwriting, MIDs, or settlement configuration. Documents remain in the approved Blob Store; intake owns authorization and references, never document bytes in PostgreSQL or events.

## 3. Domain Model & Spring State Machine Persistence Schema

**Business responsibility:** collect, validate, version, and submit merchant onboarding applications; preserve who changed what and when; issue an immutable accepted application revision to the orchestrator.

**Owned aggregates:** `MerchantApplication` (tenant, application ID, draft/submitted status, current revision, answers classified as PII, evidence references, submitted timestamp); `ApplicationRevision` (immutable snapshot/reference and validation result); `EvidenceReference` (opaque object ID, evidence type, malware-scan status, retention classification). Submission is atomic and idempotent. Amendments create revisions; they never overwrite an accepted snapshot. The orchestrator owns journey state.

**Published domain events:** `ApplicationSubmitted`, `ApplicationAmended`. **Consumed orchestrator commands:** `RequestApplicationAmendment`, `RequestRemediation`. Commands are deduplicated by event ID/idempotency key and tenant-checked; evidence-request commands contain evidence codes and deadline, never document content.

**PCI-DSS scope classification:** out of the cardholder-data environment; onboarding answers may contain PII and business contact data, but the schema and UI explicitly reject card data. No PAN, SAD, CVV/CVC, PIN, track data, or terminal credentials are collected. Evidence references point to encrypted Blob Store objects with separate access controls.

The service is CRUD/validation oriented and does not persist a Spring State Machine. PostgreSQL transactions use optimistic versioning on application aggregates; Flyway is authoritative and Hibernate uses `ddl-auto: validate`. PII retention/deletion follows approved retention policy and legal holds.

## 4. OpenAPI 3.1 & AsyncAPI 2.6 Contracts

The REST contract supports draft creation/read/update, submission, and evidence-reference registration. Submission returns `202 Accepted` only after the accepted revision and outbox event commit; retries with the same idempotency key return the same result. Responses expose field validation errors without echoing sensitive values. `asyncapi.yaml` documents orchestrator commands consumed and immutable intake events published. Application answers are not placed on Kafka; the event carries application ID, revision, tenant scope, and submission time.

## 5. Error Handling, Outbox Retry, & DLQ Strategy

Return RFC 7807 errors for invalid fields, unsupported jurisdictions, stale revision (`409`), duplicate submission conflict, and authorization failures. Never include submitted values in problem details. Use row version checks and idempotency constraints. Persist `ApplicationSubmitted` in the same transaction as the immutable revision. Outbox publication is at least once; consumers deduplicate. Retry transient errors with bounded backoff; DLQ malformed commands/events and surface them to an operator queue with a stable failure code. Evidence malware-scan failure blocks submission and is not converted into a successful status.

## 6. Security, RBAC, & PCI/PII Scope

Merchant users can access only their tenant and own application; staff access is permission- and assignment-scoped. Enforce tenant and object authorization in the service, field-level allowlists, CSRF/session security for browser flows, rate limits, and audit trails for staff reads/changes. Encrypt PII at rest and in transit, minimize fields, restrict database support access, and use synthetic non-production data. Short-lived evidence upload/download grants are scoped to one object and purpose. Reject cardholder data at the UI/API boundary and apply global PCI prohibition; no sensitive field is logged or emitted in telemetry.

## 7. OpenTelemetry Spans, Metrics, & Alerts

Trace API validation, persistence, evidence metadata checks, and outbox publication; propagate W3C trace context. Metrics include draft/submission rates, validation failure codes, duplicate requests, stale revisions, evidence scan age/failure, API RED metrics, outbox backlog/age, and database saturation. No PII or unbounded application identifier labels. Alert on stuck evidence checks, outbox SLA breach, elevated submission errors, and abnormal rejected/duplicate rates.

## 8. Non-Functional Requirements (Latency, SLA, Concurrency)

Target API p95 <= 400 ms for ordinary reads/writes and <= 1 s for submission validation and durable acceptance, excluding evidence upload. Submission becomes visible only after commit; the event is delivered asynchronously. Support resumable drafts, safe retries, bounded request/payload sizes, per-tenant throttling, and concurrency through optimistic locking. Initial availability objective is 99.9% monthly. Retention and deletion are policy-configured and auditable; capacity and final SLOs require production load evidence.

## 9. Hexagonal Package Layout & Coding Agent Guardrails

```text
com.acquirer.onboarding.intake
  domain/application/             # MerchantApplication, revisions, validation rules
  application/port/in/            # Draft, submit, amend, query use cases
  application/port/out/           # Repository, clock, evidence, outbox ports
  adapter/in/web/                 # REST controllers and DTO mapping
  adapter/in/kafka/               # Intake command consumer
  adapter/out/persistence/        # JPA, Flyway mapping, inbox/outbox
  adapter/out/evidence/           # Blob Store metadata integration
  configuration/
```

Keep PII out of events, logs, metrics, and traces. Do not let the BFF or another slice write intake tables. Do not overwrite accepted revisions, trust client-supplied tenant IDs, accept arbitrary evidence URLs, or upload documents through the application database. Contract changes must preserve event compatibility and update focused API/event tests.
