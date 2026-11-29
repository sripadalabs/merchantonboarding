# 03 — Underwriting & Risk

## 1. C4 Component Diagram

```mermaid
C4Component
    title Underwriting and Risk - Components
    Container_Boundary(risk, "Underwriting & Risk Service") {
        Component(api, "Decision Workbench API", "Spring MVC", "Reads assigned cases and accepts authorized decisions")
        Component(handler, "Assessment Command Handler", "Kafka adapter", "Accepts assessment requests and correlated verification facts")
        Component(assessment, "Risk Assessment", "DDD aggregate", "Owns input references, policy version, score bands, decision lifecycle")
        Component(engine, "Policy Evaluator", "Domain service", "Evaluates explainable rules against normalized facts")
        Component(review, "Manual Review Service", "Application service", "Routes exceptions to authorized human adjudication")
        Component(outbox, "Inbox / Outbox", "Kafka + PostgreSQL", "Deduplicates inputs and publishes decisions")
    }
    ContainerDb(db, "Underwriting PostgreSQL", "PostgreSQL", "Assessments, decisions, audit, inbox/outbox")
    ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "Assessment commands, compliance facts, decisions")
    System_Ext(bureau, "Credit Bureau", "Business credit data")
    Rel(kafka, handler, "Delivers assessment requests")
    Rel(handler, assessment, "Creates or updates assessment")
    Rel(assessment, engine, "Evaluates versioned policy")
    Rel(engine, bureau, "Requests permitted credit attributes")
    Rel(api, review, "Records reviewer decision")
    Rel(review, assessment, "Applies authorized adjudication")
    Rel(assessment, db, "Persists decision and outbox atomically")
    Rel(outbox, kafka, "Publishes underwriting outcome")
```

## 2. Tech Stack & Runtime Isolation

Java 21+, Spring Boot 3.x/Security, PostgreSQL with Flyway, Kafka, OpenAPI 3.1, AsyncAPI 2.6, OpenTelemetry, and React 18+ Underwriting MFE. A dedicated service identity, database, broker ACL, bureau credential, policy configuration, and deployment pipeline isolate the bounded context. Risk policy versions are immutable once used; new policy releases are explicit and auditable.

## 3. Domain Model & Spring State Machine Persistence Schema

**Business responsibility:** assess application risk using approved compliance outcomes, credit attributes, and versioned policy; return approved, declined, or manual-review decisions with explainable stable reason codes.

**Owned aggregates:** `RiskAssessment` (application revision, jurisdiction, policy version, input references, assessment status); `UnderwritingDecision` (decision ID, outcome, reason codes, decided-at, actor/policy provenance); `ReviewAssignment` (queue, assignee, due date, audit trail). Do not own compliance case facts or orchestration state. Persist only the minimum credit attributes and retention period authorized by policy; avoid storing bureau raw reports.

**Published domain events:** `UnderwritingApproved`, `UnderwritingDeclined`, `UnderwritingManualReview`. **Consumed orchestrator commands:** `AssessApplication`, `CreateManualReviewTask`, `CancelAssessment`. Normalized compliance facts may be consumed from the compliance event topic as assessment inputs; all are correlated to a specific application revision.

**PCI-DSS scope classification:** out of CDE; handles business, credit, and possibly personal data, none of which should contain cardholder data. No PAN, SAD, CVV/CVC, PIN, track data, or terminal secrets. Decision events carry only outcome, decision ID, policy version, and controlled reason codes.

Use optimistic versioning on assessments and immutable decision records. A repeat command with the same idempotency key returns the original decision; a request for a different application revision creates a distinct assessment. Final decisions cannot be silently overwritten; corrections are append-only and emit a superseding decision event.

## 4. OpenAPI 3.1 & AsyncAPI 2.6 Contracts

REST supports assigned assessment reads, review queue operations, and role-protected human decision submission. The contract excludes raw bureau report and sensitive rule internals; explainability is expressed through approved reason codes. AsyncAPI documents assessment/review commands, compliance inputs, and published underwriting outcomes. Decision events include application ID/revision, decision ID, outcome, policy version, actor type, and reason codes.

## 5. Error Handling, Outbox Retry, & DLQ Strategy

Validate that all required compliance inputs are complete and refer to the current application revision. A stale input or concurrent review returns a conflict and is not reinterpreted. Bureau timeout, rate limit, or unavailability uses bounded retry and a manual-review fallback before the 24-hour journey deadline; it never creates an automatic approval. Deterministic declines are valid domain outcomes. Persist decision and event intent atomically; consumers deduplicate through inbox. DLQ schema errors and invalid policy versions, alert owners, and support audited replay only after correction.

## 6. Security, RBAC, & PCI/PII Scope

Enforce tenant access and case assignment for underwriters; restrict policy administration and override roles separately. Human decisions require authenticated actor identity, reason code, expected assessment version, and immutable audit. Bureau access uses least-privilege credentials and permitted-purpose controls. Encrypt credit attributes, mask UI fields, apply retention/deletion policy, and strictly limit exports. No cardholder data or provider raw reports in logs, Kafka, traces, or general analytics.

## 7. OpenTelemetry Spans, Metrics, & Alerts

Trace assessment lifecycle, policy version selection, bureau adapter calls, manual queue transitions, and outbox. Metrics include assessment latency/outcomes by bounded policy version and reason code, bureau latency/error rate, manual-review backlog/age, stale decisions, override counts, retries, outbox lag, and decision event delivery. Avoid merchant names, bureau identifiers, decision free text, and raw values. Alert on queue SLA breach, bureau degradation, unexplained outcome shifts, missing decision events, and DLQ growth.

## 8. Non-Functional Requirements (Latency, SLA, Concurrency)

Assessment request durable acceptance p95 <= 500 ms; completed automated decision target p95 <= 5 s excluding bureau latency. Review reads p95 <= 300 ms. Manual-review time is measured separately from automated processing. Use fair queueing, per-tenant/provider concurrency limits, and optimistic locking. Initial API availability objective is 99.9%; automated decision completion SLO is tracked separately and cannot exceed valid-input/provider dependencies. Load-test policy evaluation and prohibit unbounded synchronous bureau waits.

## 9. Hexagonal Package Layout & Coding Agent Guardrails

```text
com.acquirer.onboarding.underwriting
  domain/assessment/             # Assessment and immutable decision models
  domain/policy/                 # Versioned pure policy rules
  application/port/in/           # Assess, review, decide, query use cases
  application/port/out/          # Assessment, bureau, assignment, outbox ports
  adapter/in/web/                # Workbench API and authorization mapping
  adapter/in/kafka/              # Commands and normalized compliance facts
  adapter/out/bureau/            # Approved credit bureau adapter
  adapter/out/persistence/       # JPA, audit, inbox/outbox, migrations
  configuration/
```

Do not return raw bureau reports, expose policy secrets, or approve on missing/unknown inputs. Keep policy evaluation deterministic and versioned. Do not overwrite final decisions or omit actor/reason audit. Preserve application revision and idempotency semantics; update API/event contracts and policy regression tests together.
