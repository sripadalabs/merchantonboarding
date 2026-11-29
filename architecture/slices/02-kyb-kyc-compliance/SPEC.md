# 02 — KYB/KYC Compliance

## 1. C4 Component Diagram

```mermaid
C4Component
    title KYB/KYC Compliance - Components
    Container_Boundary(compliance, "KYB/KYC Compliance Service") {
        Component(api, "Compliance Case API", "Spring MVC", "Exposes authorized case status and remediation actions")
        Component(handler, "Verification Command Handler", "Kafka adapter", "Deduplicates and accepts verification commands")
        Component(case, "Verification Case", "DDD aggregate", "Owns KYB/KYC attempts, outcomes, and evidence requirements")
        Component(policy, "Compliance Policy", "Domain service", "Applies provider routing, retry, and review thresholds")
        Component(provider, "Provider Gateway", "Hexagonal adapter", "Normalizes provider requests and results")
        Component(outbox, "Inbox / Outbox", "Kafka + PostgreSQL", "Deduplication and durable outcome publication")
    }
    ContainerDb(db, "Compliance PostgreSQL", "PostgreSQL", "Cases, minimized outcomes, inbox and outbox")
    ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "Verification commands and outcomes")
    System_Ext(vendor, "KYB/KYC Providers", "Business and identity verification APIs")
    System_Ext(blob, "Document Blob Store", "Evidence by opaque reference")
    Rel(kafka, handler, "Delivers start and remediation commands")
    Rel(handler, case, "Starts or resumes authorized attempt")
    Rel(case, policy, "Evaluates required checks")
    Rel(policy, provider, "Selects approved provider adapter")
    Rel(provider, vendor, "HTTPS / provider idempotency")
    Rel(api, case, "Reads case or records remediation")
    Rel(case, db, "Persists case and outbox atomically")
    Rel(outbox, kafka, "Publishes verification outcomes")
    Rel(case, blob, "Checks scoped evidence references")
```

## 2. Tech Stack & Runtime Isolation

Java 21+, Spring Boot 3.x, Spring Security, PostgreSQL/Flyway, Kafka, OpenAPI 3.1, AsyncAPI 2.6, OpenTelemetry, React 18+ Compliance MFE, and platform-managed provider secrets. Deploy as an isolated service with a dedicated database and provider-specific egress policies. Provider adapters are isolated behind ports, have per-provider credentials, timeouts, circuit breakers, and independent health/capacity controls.

The service is the source of truth for verification cases and normalized outcomes. It is not the final underwriting authority and does not own the onboarding journey. Vendor raw payloads are transiently processed in memory where feasible; persist only required decision evidence, provider reference, and minimized reason codes under retention policy.

## 3. Domain Model & Spring State Machine Persistence Schema

**Business responsibility:** perform business-entity and beneficial-owner verification, identity checks, remediation evidence handling, and compliance escalation; publish authoritative normalized outcomes for the orchestrator.

**Owned aggregates:** `VerificationCase` (application reference, jurisdiction, verification type, state, policy version); `VerificationAttempt` (attempt number, provider reference, idempotency key, start/deadline, normalized result); `EvidenceRequest` (evidence codes, opaque references, due date); `ComplianceReview` (reviewer, outcome code, audit reference). Do not duplicate the orchestrator's journey state. State transitions include requested, in-progress, passed, failed, remediation-required, manual-review, and closed.

**Published domain events:** `KYBPassed`, `KYBFailed`, `KYBRemediationRequested`, `KYBManualReview`, `KYCPassed`, `KYCFailed`, `KYCRemediationRequested`, `KYCManualReview`, `RemediationEvidenceReceived`. **Consumed orchestrator commands:** `StartKYBVerification`, `StartKYCVerification`, `RequestRemediation`, `CancelProviderOperation`.

**PCI-DSS scope classification:** out of CDE; verification data includes regulated PII and potentially identity evidence, but no cardholder data is necessary or allowed. Provider responses may be more sensitive than normalized outcome data and must not be copied wholesale into events or logs. Evidence is stored only in the approved encrypted document store.

Each verification case is persisted with optimistic concurrency; provider callback/webhook handlers verify signatures, timestamp/replay window, provider correlation, and current attempt. Inbox and outcome outbox share the case transaction. No Spring State Machine is required; domain transition methods enforce legal lifecycle and deadlines.

## 4. OpenAPI 3.1 & AsyncAPI 2.6 Contracts

REST endpoints expose case status and accept evidence-reference submission or authorized review action; they never return raw provider payloads or identity documents. AsyncAPI defines consumed verification/remediation/cancellation commands and published normalized outcome events. Contracts contain only opaque application/case references, stage, attempt, outcome enum, policy version, and stable reason code. Provider secrets and callback credentials are managed out of band.

## 5. Error Handling, Outbox Retry, & DLQ Strategy

Normalize vendor timeouts, rate limits, malformed responses, and unavailable services into bounded reason codes. Retry only when operation idempotency is established; use exponential backoff, jitter, provider-specific circuit breakers, and a 24-hour orchestrator deadline. Ambiguous provider outcomes transition to manual review rather than duplicate verification. Invalid provider signatures are rejected, audited, and alerted. Deterministic business failures are outcomes, not infrastructure retries. Kafka processing uses inbox deduplication; poison messages go to DLQ with sensitive vendor details redacted.

## 6. Security, RBAC, & PCI/PII Scope

Require OIDC/workload identities, tenant boundaries, least-privilege compliance and operations roles, assignment checks, immutable audit for manual decisions, and scoped provider credentials. Encrypt case data and documents at rest/in transit. Provider callbacks use signature verification, nonce/timestamp replay protection, and allowlisted ingress. Redact PII, identity attributes, evidence URLs, credentials, and full provider errors from logs/traces. No PAN/SAD/CVV/PIN/track data or terminal secrets may enter this service.

## 7. OpenTelemetry Spans, Metrics, & Alerts

Instrument command handling, policy evaluation (without subject attributes), provider request latency/outcome, callback validation, evidence lifecycle, and event publishing. Metrics include verification volume/outcome by provider and country-policy code (bounded), provider latency/error/timeout, retry/circuit state, cases older than SLA, manual-review queue age, evidence scan status, outbox age, and DLQ count. No names, DOB, identity numbers, document IDs, or provider payloads in telemetry. Alert on signature failures, provider SLA degradation, stale cases, and retry exhaustion.

## 8. Non-Functional Requirements (Latency, SLA, Concurrency)

Case status API p95 <= 300 ms; command durable acceptance p95 <= 500 ms. Provider workflows are asynchronous with a default 24-hour deadline and explicit manual-review path; record provider wait separately from platform processing time. Sustain configured burst capacity with bounded concurrency per provider and fair tenant quotas. Availability objective is 99.9% for case API and durable command acceptance; provider-dependent completion is measured separately. Maintain audit and evidence retention per legal/compliance policy.

## 9. Hexagonal Package Layout & Coding Agent Guardrails

```text
com.acquirer.onboarding.compliance
  domain/case/                  # VerificationCase, attempts, normalized result
  domain/policy/                # provider selection and pure compliance rules
  application/port/in/          # Start, remediate, query, review use cases
  application/port/out/         # Case, provider, evidence, outbox ports
  adapter/in/kafka/             # Commands and verified provider callbacks
  adapter/in/web/               # Authorized case endpoints
  adapter/out/provider/          # One adapter per approved vendor
  adapter/out/persistence/       # JPA, inbox/outbox, migrations
  configuration/
```

Never place raw provider responses or evidence in shared messages. Preserve verification attempt identity and provider idempotency; do not make a provider call inside a database transaction. Do not convert timeout/unknown into pass, skip callback verification, bypass human-review audit, or expand data retention without approval. Update contract compatibility tests for each event addition/change.
