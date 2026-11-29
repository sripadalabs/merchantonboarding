# 00 — Onboarding Orchestrator

## 1. C4 Component Diagram

```mermaid
C4Component
    title Acquirer Boarding Orchestrator - Components
    Container_Boundary(orchestrator, "Onboarding Orchestrator - Spring Boot 3") {
        Component(api, "Journey and Callback API", "Spring MVC / OpenAPI 3.1", "Queries parent/child projections and accepts authenticated acquirer callbacks")
        Component(verifier, "Acquirer Callback Verifier", "Adapter security port", "Verifies configured provider identity/integrity profile and replay window")
        Component(application, "Boarding Journey Application Service", "Application layer", "Correlates BAP, MER and PFC updates; applies authorized transitions")
        Component(machine, "Spring State Machine Service", "Spring State Machine", "Persists the internal parent BAP journey projection")
        Component(locations, "Location Lifecycle Aggregator", "Domain service", "Tracks each MER and its independent PFC readiness")
        Component(repository, "Journey Repository", "JPA adapter", "Optimistic-lock parent, location, PFC metadata and callback inbox")
        Component(inbox, "Callback Inbox Processor", "HTTP adapter", "Deduplicates verified provider actions before state changes")
        Component(outbox, "Transactional Outbox Publisher", "Kafka adapter", "Publishes minimized IDs, native statuses and retrieval intents")
        Component(tracker, "Journey Tracker React MFE", "React 18+ / Module Federation", "Displays native parent status and per-location readiness")
    }
    ContainerDb(db, "Orchestrator PostgreSQL", "PostgreSQL", "BAP/MER state, callback inbox, audit and outbox; no secrets")
    ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "ID-only lifecycle events and credential retrieval commands")
    System_Ext(acquirer, "Acquirer Boarding API", "BAP/MER callbacks and status")
    Rel(tracker, api, "HTTPS / OIDC")
    Rel(acquirer, api, "HTTPS callback")
    Rel(api, verifier, "Verifies configured callback security profile")
    Rel(verifier, inbox, "Accepts verified canonical callback")
    Rel(inbox, application, "Deduplicates action and dispatches")
    Rel(application, machine, "Applies internal parent transition")
    Rel(application, locations, "Applies one MER/PFC delta")
    Rel(machine, repository, "Loads and persists versioned context")
    Rel(locations, repository, "Persists child states and PFC metadata")
    Rel(repository, db, "PostgreSQL transaction / @Version")
    Rel(outbox, db, "Claims committed outbox rows")
    Rel(outbox, kafka, "Publishes sanitized facts and commands")
```

## 2. Tech Stack & Runtime Isolation

Java 21+, Spring Boot 3.x, Spring State Machine, Spring MVC/Security, Spring Data JPA, PostgreSQL, Flyway, Kafka, OpenTelemetry, and React 18+ Journey Tracker MFE. The orchestrator is an independently deployable service with a dedicated database, workload identity, Kafka ACLs, ingress verification profile, encryption keys, bounded resources, and service SLO. It has no direct access to other slices' tables, hosted form content, acquirer credentials, or PFC secret values.

The acquirer-specific adapter translates BAP/MER callbacks and status queries to internal typed events. The callback authentication method, signature/transport scheme, key rotation, endpoint versions, unknown-status handling, and provider retry expectations are configured per integration from the acquirer's security/API profile; no vendor wire assumptions belong in the domain layer. BAP creation is synchronous in Merchant Intake because BAP/MER IDs are immediately returned. PFC secret retrieval runs in the isolated provisioning slice, not in this state machine. Run stateless replicas with database optimistic locking and graceful inbox/outbox consumer shutdown.

## 3. Domain Model & Spring State Machine Persistence Schema

**Parent aggregate — `BoardingJourney`:** internal journey ID, tenant/partner application IDs, BAP ID/reference, internal state, BAP native status and bounded status description, observed/previous status, provider action watermark, location set, aggregate summary, timestamps, and `@Version`. Do not equate internal state with acquirer status.

**Child aggregate — `MerchantLocationJourney`:** MER ID, partner reference, parent BAP ID, native MER status, last provider action/time, active/inactive lifecycle, and a set of `PlatformConfigurationRef` records. Each PFC record has ID, acquirer configuration type, credential type/gateway code, native readiness status, retrieval state, and optional vault reference. Never persist credential values.

**Internal parent state machine:** `BAP_CREATE_PENDING`, `ACQUIRER_IN_PROGRESS`, `BAP_PARTIALLY_APPROVED`, `BAP_APPROVED`, and `UNMAPPED`. Native acquirer status codes are stored separately and mapped through the configured adapter; in particular, native `PARTIAL_APPROVAL` maps to internal `BAP_PARTIALLY_APPROVED`, and native `APPROVED` maps to internal `BAP_APPROVED`. `ACQUIRER_IN_PROGRESS` means a BAP exists and the acquirer owns remaining work; it does not assert that a merchant opened the hosted page or completed a step. Parent state is a projection driven by verified callbacks; native status, description, previous status, action and timestamps are retained separately. Unknown statuses become `UNMAPPED`, never approval. MPA signing, KYB/KYC, underwriting, and review are acquirer-managed; this service does not invent these sub-states. Child MER status and each PFC credential readiness are separately versioned; location add/remove cannot collapse or overwrite sibling state.

Persistence: `boarding_journey`, `merchant_location`, `platform_configuration_ref`, `callback_inbox(provider_id, action_id, action_type)`, append-only `callback_audit`, `journey_transition`, and `outbox_message`. Callback inbox insertion, parent/child/PFC delta, audit, roll-up, and outbox commit atomically. Use a versioned JSON state-machine context and Flyway; native Java serialization is prohibited. An idempotency reservation is committed before the synchronous BAP create call; its successful BAP/MER IDs are committed before returning. Ambiguous create results reconcile by partner reference before retry. Launch URLs are short-lived bearer capabilities and are not kept in ordinary journey storage.

## 4. OpenAPI 3.1 & AsyncAPI 2.6 Contracts

`openapi.yaml` defines authorized parent/child status queries and the acquirer callback ingress. Callback acceptance requires configured transport/identity and integrity verification before the operation reaches the inbox; idempotency uses provider action identity. The intake OpenAPI contract owns synchronous BAP creation and returns BAP/MER IDs plus the launch URL. The provisioning contract owns active PFC credential retrieval.

`asyncapi.yaml` consumes sanitized `BoardingApplicationCreated` and `PlatformConfigurationCredentialsAvailable` facts and publishes internal BAP/MER lifecycle facts plus PFC retrieval commands. Events include opaque provider IDs/references, bounded native status, action correlation and internal state only. No person/contact/address fields, hosted URL, raw callback, or credential value is allowed. All messages use CloudEvents 1.0, `correlationId`, `sagaId`, idempotency/causation, tenant reference, and W3C trace headers.

## 5. Error Handling, Outbox Retry, & DLQ Strategy

Reject callback deliveries that fail authentication/integrity or violate the provider profile. Validate BAP/MER ownership, payload bounds, timestamp rules where reliable, action family, and event ordering. Deduplicate on `(provider, actionId, actionType)`; a changed payload under the same ID is a security anomaly. An authenticated duplicate receives the prior accepted result. Out-of-order callbacks remain auditable but cannot regress native/internal projections; a callback with an unknown status/action is quarantined and alerted instead of silently discarded or mapped to success.

Callback acknowledgement follows the PostgreSQL inbox/projection/audit/outbox commit. Transient DB failures are retried per ingress contract; Kafka outbox delivery is at least once with bounded exponential backoff and jitter. Consumer effects use inbox idempotency. DLQ contains only sanitized IDs, status codes and failure metadata; privileged replay is audited and preserves original action identity. Provider operation deadlines and retry windows are adapter configuration, not invented universal SLAs.

## 6. Security, RBAC, & PCI/PII Scope

Protect merchant/operations APIs with OIDC, tenant and object authorization, and least-privilege roles. The callback endpoint accepts only verified acquirer identity/integrity; exact verification profile and key rotation are integration configuration, and fail closed if unset. Do not trust callback-supplied tenant or partner reference as authorization. Restrict operator replay/reconciliation and audit actor/reason.

The orchestrator stores BAP/MER/PFC opaque identifiers, native statuses, timestamps, action IDs and internal state. It does not store application PII, provider raw payloads, hosted URLs, bank details, payment credentials, or cardholder data. PFC credentials are handled only by the restricted provisioning/vault boundary; this adapter-connected environment needs a documented QSA/security PCI-scope decision. No PAN/SAD/CVV/PIN/track data anywhere in the onboarding platform.

## 7. OpenTelemetry Spans, Metrics, & Alerts

Trace API requests, callback verification outcome, inbox deduplication, state transition, per-MER roll-up, outbox publishing and retrieval command dispatch. Propagate W3C trace context. Allowlist bounded provider code, callback family, native status and internal state; redact action payloads, tenant/merchant IDs, partner references, hosted URLs, credential values and free-form descriptions.

Metrics: callbacks accepted/rejected/duplicate/replayed/out-of-order by bounded reason; unknown native statuses/action types; parent BAP states; MER counts by bounded status; child/PFC readiness and age; partial-approval duration; outbox backlog/age; consumer lag; optimistic-lock conflicts; API latency/errors and DB saturation. Alert on verification failures, callback staleness, growing unmapped statuses, inconsistent BAP/MER counts, outbox/DLQ growth, and PFC commands stuck beyond the configured acquirer profile.

## 8. Non-Functional Requirements (Latency, SLA, Concurrency)

Status reads target p95 <= 300 ms. A verified callback is acknowledged only after durable commit; internal transition/outbox target p95 <= 250 ms, excluding request verification and DB contention. Initial API availability target is 99.9%. These are platform targets, not acquirer completion promises. BAP create latency, callback delivery, status progression, PFC retrieval retry, and merchant editing windows are measured against the configured acquirer contract; do not assume a universal vendor timeout or remediation expiry.

Support many child MER records per BAP with paginated reads and bounded callback payloads. Parent optimistic locking serializes parent state changes; child versions isolate parallel MER callbacks so concurrent locations do not block or overwrite each other. Aggregation must be reproducible from child records. Load and failover tests cover duplicate/reordered callbacks, partial approvals, location add/remove, multiple PFCs, secret-vault outage, and reconciliation after lost create responses.

## 9. Hexagonal Package Layout & Coding Agent Guardrails

```text
com.acquirer.onboarding.orchestrator
  domain/boarding/               # BoardingJourney, MER children, PFC metadata, invariants
  domain/state/                  # Internal state, native-status projection mapping
  application/port/in/           # Create event, callback, query, reconcile use cases
  application/port/out/          # Repository, adapter, inbox/outbox, clock ports
  adapter/in/web/                # OIDC APIs and verified webhook ingress
  adapter/in/kafka/              # Sanitized domain fact consumers
  adapter/out/acquirer/          # Provider-specific callback/status adapter
  adapter/out/persistence/       # JPA, context codec, inbox/outbox, migrations
  adapter/out/kafka/             # Leased outbox publisher
  configuration/                 # State machine, security, telemetry, provider profile
```

Keep the domain provider-neutral; isolate all wire/status mapping in the adapter. Do not implement internal KYB/KYC or underwriting decisions for this acquirer, treat BAP approval as every MER ready, infer removal from omission, or collapse multiple PFCs into one. Never log/store/publish a hosted URL, raw callback body, or PFC secret. Callback security fails closed, action IDs are idempotent, child histories are retained, and all external effects are outside state-machine database transactions.
