# 00 — Onboarding Orchestrator

## 1. C4 Component Diagram

```mermaid
C4Component
    title Onboarding Orchestrator - Components
    Container_Boundary(orchestrator, "Onboarding Orchestrator - Spring Boot 3") {
        Component(api, "Journey API", "Spring MVC / OpenAPI 3.1", "Accepts journey queries, supported commands, and authorized review actions")
        Component(application, "Journey Application Service", "Application layer", "Validates idempotency, loads journey, coordinates transition transaction")
        Component(machine, "Spring State Machine Service", "Spring State Machine", "Restores machine, evaluates guards, invokes transition actions, persists context")
        Component(tracker, "Journey Tracker React MFE", "React 18+ / Module Federation", "Renders authorized journey timeline and operational status through Journey API")
        Component(repository, "Journey Repository", "JPA adapter", "Optimistic-lock persistence for journey projection and state-machine context")
        Component(inbox, "Inbox Processor", "Kafka adapter", "Validates, deduplicates, and routes slice outcomes to application service")
        Component(outbox, "Transactional Outbox Publisher", "Kafka adapter", "Claims committed outbox records and publishes with bounded retry")
        Component(timer, "Durable Deadline Scheduler", "PostgreSQL-backed scheduler", "Emits generation-checked provider and remediation timeout events")
        Component(notification, "Notification Command Builder", "Application action", "Writes SendNotificationCommand without inline provider calls")
    }
    ContainerDb(db, "Orchestrator PostgreSQL", "PostgreSQL", "Journey, machine context, inbox, outbox, deadlines, audit transitions")
    ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "Versioned commands and domain events")
    System_Ext(slices, "Domain Slices", "Intake, compliance, underwriting, provisioning, settlement")
    Rel(tracker, api, "HTTPS / OIDC")
    Rel(api, application, "Invokes authorized use case")
    Rel(application, machine, "Sends validated event")
    Rel(machine, repository, "Loads and persists context")
    Rel(repository, db, "JPA transaction / @Version")
    Rel(application, inbox, "Shares event-processing transaction")
    Rel(inbox, kafka, "Consumes slice events")
    Rel(outbox, db, "Claims committed outbox rows")
    Rel(outbox, kafka, "Publishes commands and lifecycle events")
    Rel(timer, db, "Stores durable deadline generation")
    Rel(timer, application, "Dispatches timeout event")
    Rel(machine, notification, "Invokes on state entry/failure")
    Rel(notification, db, "Persists notification command in outbox")
    Rel(kafka, slices, "Delivers commands / receives domain events")
```

## 2. Tech Stack & Runtime Isolation

Java 21+, Spring Boot 3.x, Spring State Machine, Spring MVC, Spring Security, Spring Data JPA, PostgreSQL, Flyway, Apache Kafka, OpenTelemetry, and a React 18+ Journey Tracker MFE. Pin supported library versions through the platform BOM and update them through the standard dependency review process.

The orchestrator is an independently deployable service with a dedicated PostgreSQL database, schema, workload identity, Kafka ACLs, encryption keys, CPU/memory limits, and service-level SLO. It has no direct database access to another slice and no provider credentials. It invokes only approved service APIs for synchronous reads and uses Kafka for long-running work. The Journey Tracker is a read-oriented operator capability: it obtains state through an authorized API and cannot mutate state by directly publishing Kafka messages.

Run multiple stateless replicas. Partition consumption by `sagaId` where per-journey ordering is needed; database optimistic locking remains authoritative across instances. Use graceful consumer shutdown, bounded concurrency, readiness gating, and migration-before-traffic deployment. The API Gateway/BFF is not a trusted authorization boundary.

## 3. Domain Model & Spring State Machine Persistence Schema

**Aggregate root — `OnboardingJourney`:** `journeyId`, `tenantId`, `applicationId`, `applicationRevision`, `state`, `stateVersion`, stage attempt counters, decision/reason codes, stage deadline generations, timestamps, and terminal outcome. Enforce one active journey per application revision through a unique constraint and domain invariant. A new application revision or reopening after a terminal result creates a related new journey.

**Machine identity:** stable `journeyId`, machine ID `onboarding-v1`, explicit event/state enums, versioned ExtendedState allowlist, named guards, and side-effect-free transition decisions. Actions write domain records and outbox intents in the same transaction. The canonical states, event mapping, retry semantics, manual review, 24-hour provider timeout, and 14-day remediation expiration are defined in [`../../00-global/workflow-saga-spec.md`](../../00-global/workflow-saga-spec.md).

**Persistence:** `onboarding_journey` is versioned with JPA `@Version`; `state_machine_context` holds a versioned, allowlisted JSON representation, never Java native serialization. `inbox_message` is unique by consumer and event ID; `outbox_message` is indexed by status and `available_at`; `journey_transition` is append-only. The journey, context, inbox completion, transition audit record, timeout generation, and outbox records commit atomically. Use PostgreSQL `READ COMMITTED` plus optimistic version checking; do not hold row locks during Kafka or provider I/O.

Flyway owns schema creation and migration; Hibernate runs with `ddl-auto: validate`. Context migrations must support reading the previous schema version during a rolling deployment. Invalid or unmigratable contexts fail readiness for that record, alert, and enter an operator recovery path rather than silently resetting the journey.

## 4. OpenAPI 3.1 & AsyncAPI 2.6 Contracts

`openapi.yaml` defines journey creation, status/timeline reads, and explicitly authorized review decisions. POST operations accept `Idempotency-Key`; asynchronous acceptance returns `202` with stable journey and operation references. All endpoints require OIDC JWT with audience, tenant, and role checks. Errors use the platform RFC 7807-compatible `Problem` schema.

`asyncapi.yaml` defines orchestrator command and lifecycle-event topics plus consumed result-event topics. All messages use a CloudEvents 1.0 envelope with stable event ID, `correlationId`, `sagaId`, `idempotencyKey`, causation, tenant scope, and propagated W3C trace context. Contract schemas intentionally omit direct identifiers and sensitive provider payloads. See [`../../00-global/event-catalog.md`](../../00-global/event-catalog.md) for topic governance and delivery rules.

## 5. Error Handling, Outbox Retry, & DLQ Strategy

Validate authorization, tenant scope, state transition legality, application revision, event schema, and idempotency before mutation. Map caller mistakes to RFC 7807 `400`/`409`/`422`; use `401`/`403` for identity/authorization failures, `404` for inaccessible or absent resources without cross-tenant disclosure, and `503` only for temporary service unavailability. Never mask a failed transition as success.

Outbox delivery is at least once. The publisher claims due rows with a lease, publishes with bounded exponential backoff and jitter, and records the Kafka acknowledgement; crash-after-ack may cause duplicate publication. Consumer inbox and domain/outbox changes share one transaction. Retry transient database/broker errors, but route malformed or unsupported messages to the topic DLQ with original envelope and safe failure metadata. Alert on age/depth, consumer lag, retry exhaustion, and DLQ arrival. Replay is an audited operator action preserving original event/idempotency IDs.

On optimistic-lock conflict, reload and re-evaluate the event against the current state; treat an already-applied event as a deduplication outcome and an incompatible late event as a measured stale-event outcome. Do not retry an unsafe external side effect from this service; commands are delivered to the owner, which enforces idempotency and reports outcome.

## 6. Security, RBAC, & PCI/PII Scope

Authenticate users with OIDC and services with workload identity/mTLS or platform equivalent. Enforce tenant and resource authorization in the service. Merchant roles may read/submit their own journey data; underwriters may read assigned cases and record authorized decisions; operations administrators may inspect and perform narrowly granted replay/recovery actions. Separate replay, override, and role administration permissions; require reason codes and immutable audit records for privileged changes.

The orchestrator is outside the cardholder-data environment by design and must not handle PAN, SAD, CVV/CVC, PIN, track data, card data, or terminal secrets. Persist only opaque identifiers, state, policy/reason codes, deadlines, provider correlation references, and minimal verification/decision summaries. No raw PII, bank account data, provider payloads, document content, tokens, or credentials in logs, Kafka, machine context, or telemetry. Evidence remains in the approved encrypted document store under owning-slice authorization. Encrypt database and backups, rotate secrets/keys, restrict support access, and audit reads of sensitive journey details.

## 7. OpenTelemetry Spans, Metrics, & Alerts

Propagate W3C `traceparent`/`tracestate` through inbound HTTP, Kafka headers, outbox publication, and downstream command correlation. Instrument API handlers, state-machine transition evaluation, database work, outbox publish, inbox processing, timer dispatch, and provider-independent command creation. Span attributes are bounded enums and opaque correlation references; never record PII, payloads, tokens, or free-form exception text.

Metrics: journey starts/completions/rejections by bounded outcome; current journeys by state; transition duration; journey age by state; time-to-active; stale/duplicate event counts; optimistic-lock conflicts; inbox failures; outbox age and unpublished count; Kafka lag; retry/DLQ count; timeout and remediation expiry counts; API RED metrics; JVM/database pool saturation.

Alerts page on outbox age beyond delivery SLO, sustained consumer lag, DLQ growth, database saturation, elevated transition failures, state-age/SLA breach, timer backlog, missing event progress, or unavailability of required dependencies. Dashboards distinguish provider delay from platform delay. Each alert links to an operator runbook and has a named service owner.

## 8. Non-Functional Requirements (Latency, SLA, Concurrency)

Interactive journey reads target p95 <= 300 ms and p99 <= 800 ms at the service boundary under the approved load profile. Submission/decision endpoints target p95 <= 500 ms to durable acceptance, not completion of downstream work. State transition/outbox commit targets p95 <= 250 ms excluding broker delivery. Initial availability objective is 99.9% monthly for journey APIs and durable acceptance; business journey completion depends on external provider SLAs and is measured separately.

A provider operation has a 24-hour global default deadline; merchant remediation expires 14 calendar days after request. Record paused/manual-review time separately from platform processing time. Configure concurrency, backpressure, circuit breakers, bounded queues, and per-tenant rate limits to protect the database and brokers. The database version check prevents lost updates; commands are not published until transaction commit. RPO <= 5 minutes and RTO <= 60 minutes are initial recovery targets, validated by restore exercises and confirmed against organizational continuity policy before production approval.

Load, failover, broker redelivery, duplicate/out-of-order event, stale timer, migration, and recovery tests are release gates. Capacity figures, deployment region, retention, and final SLO approval are maintained in the production service runbook/ARB record; no production launch may assume this draft is a measured capacity plan.

## 9. Hexagonal Package Layout & Coding Agent Guardrails

```text
com.acquirer.onboarding.orchestrator
  domain/
    journey/                 # aggregate, state/event types, invariants
    policy/                  # pure retry/deadline/transition policies
  application/
    port/in/                 # start, query, review, process-event use cases
    port/out/                # journey, context, inbox, outbox, clock ports
    service/                  # transaction orchestration
  adapter/
    in/web/                  # REST controllers and request/response mapping
    in/kafka/                # message listener and envelope validation
    out/persistence/         # JPA entities, repositories, context codec
    out/kafka/               # leased outbox publisher
    out/scheduler/           # durable deadline adapter
  configuration/             # Spring state machine, security, telemetry
```

Keep aggregates framework-free; controllers/listeners only parse, authenticate, and dispatch. State-machine guards are deterministic and side-effect free. Actions call application ports and persist outbox intents; never make provider or Kafka calls inside a transition transaction. Never bypass idempotency/inbox checks, edit a terminal journey in place, store secrets or raw PII in ExtendedState, or add direct cross-slice database access. Update OpenAPI/AsyncAPI and compatibility tests for contract changes; add migration and replay tests for persistence changes; preserve tenant checks and audit for privileged operations. Do not broaden slice ownership or introduce synchronous orchestration across provider latency without an ARB decision.
