# Onboarding Workflow Saga Specification

## Ownership and guarantees

The `00-onboarding-orchestrator` slice owns one persisted state machine per onboarding journey. It makes state transitions from accepted commands, correlated domain events, human decisions, and durable timeout events. Domain services own business facts and their own data; the saga stores only identifiers, lifecycle state, bounded decision summaries, deadlines, and opaque evidence references.

The saga is not a distributed transaction. Each transition commits the state-machine context, journey projection, inbox deduplication marker, and outgoing commands/events in one PostgreSQL transaction. The outbox publisher delivers at least once. Consumers use `eventId`/`idempotencyKey` and their inbox transaction to achieve effectively-once business effects. No claim of end-to-end exactly-once delivery is made.

## State and transition model

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED: ApplicationSubmitted
    SUBMITTED --> KYB_IN_PROGRESS: BeginVerification
    KYB_IN_PROGRESS --> KYC_IN_PROGRESS: KYB_PASSED
    KYB_IN_PROGRESS --> KYB_FAILED: KYB_REJECTED
    KYB_IN_PROGRESS --> REMEDIATION_REQUIRED: KYB_REMEDIATION_REQUESTED
    KYB_IN_PROGRESS --> MANUAL_REVIEW: KYB_MANUAL_REVIEW
    KYB_FAILED --> KYB_IN_PROGRESS: RetryVerification [retryable and within limit]
    KYB_FAILED --> REJECTED: KYB_FINAL_FAILURE
    KYC_IN_PROGRESS --> UNDERWRITING_IN_PROGRESS: KYC_PASSED
    KYC_IN_PROGRESS --> KYC_FAILED: KYC_REJECTED
    KYC_IN_PROGRESS --> REMEDIATION_REQUIRED: KYC_REMEDIATION_REQUESTED
    KYC_IN_PROGRESS --> MANUAL_REVIEW: KYC_MANUAL_REVIEW
    KYC_FAILED --> KYC_IN_PROGRESS: RetryVerification [retryable and within limit]
    KYC_FAILED --> REJECTED: KYC_FINAL_FAILURE
    MANUAL_REVIEW --> KYB_IN_PROGRESS: ResumeKYB [reviewer requested]
    MANUAL_REVIEW --> KYC_IN_PROGRESS: ResumeKYC [reviewer requested]
    MANUAL_REVIEW --> UNDERWRITING_IN_PROGRESS: ReviewApproved
    MANUAL_REVIEW --> REMEDIATION_REQUIRED: ReviewRemediationRequested
    MANUAL_REVIEW --> REJECTED: ReviewRejected
    UNDERWRITING_IN_PROGRESS --> MID_PROVISIONING: UnderwritingApproved
    UNDERWRITING_IN_PROGRESS --> MANUAL_REVIEW: UnderwritingManualReview
    UNDERWRITING_IN_PROGRESS --> REJECTED: UnderwritingDeclined
    MID_PROVISIONING --> POST_APPROVAL_SETUP: MIDProvisioned
    MID_PROVISIONING --> MANUAL_REVIEW: ProvisioningException
    POST_APPROVAL_SETUP --> ACTIVE: BankValidatedAndTerminalRequested
    POST_APPROVAL_SETUP --> MANUAL_REVIEW: SetupException
    REMEDIATION_REQUIRED --> KYB_IN_PROGRESS: RemediationSubmitted [KYB outstanding]
    REMEDIATION_REQUIRED --> KYC_IN_PROGRESS: RemediationSubmitted [KYC outstanding]
    REMEDIATION_REQUIRED --> REJECTED: RemediationExpired
    REMEDIATION_REQUIRED --> REJECTED: RemediationDeclined
    REJECTED --> [*]
    ACTIVE --> [*]
```

`KYB_FAILED` and `KYC_FAILED` represent recoverable provider failures or an outcome that may be retried under policy; a definitive adverse outcome is terminalized as `REJECTED` after the applicable decision/review path. `MANUAL_REVIEW` records the originating stage and permitted resume destination. A merchant may be asked for remediation more than once, but each request has its own immutable deadline and bounded attempt count. `ACTIVE` and `REJECTED` are terminal. Reopening requires a new journey with a relationship to the prior journey, not mutation of a terminal instance.

## Event and action semantics

Every transition has a named event, guard, action, and persisted result. A state-entry action writes a notification command to the outbox for merchant-visible transitions; failure and remediation transitions also write `SendNotificationCommand` with a stable notification key, template identifier, locale, and opaque journey/application identifiers. The action does not call email/SMS providers inline. Notifications are best effort and independently retried; their failure does not roll back a successful business transition.

| Current state | Trigger | Guard / decision | Next state | Durable action |
|---|---|---|---|---|
| `SUBMITTED` | `BeginVerification` | Intake accepted and tenant matches | `KYB_IN_PROGRESS` | Emit `StartKYBVerificationCommand`; set vendor deadline |
| `KYB_IN_PROGRESS` | `KYB_PASSED` | Matching journey, attempt and provider correlation | `KYC_IN_PROGRESS` | Emit `StartKYCVerificationCommand`; notify |
| `KYB_IN_PROGRESS` / `KYC_IN_PROGRESS` | `*_FAILED` | Failure is retryable and retry budget remains | `KYB_FAILED` / `KYC_FAILED` | Schedule policy retry; notify on failure |
| Verification state | `*_REMEDIATION_REQUESTED` | Evidence request is policy-authorized | `REMEDIATION_REQUIRED` | Persist requested evidence types/deadline; send notification |
| Verification state | `*_MANUAL_REVIEW` | Provider or policy requires human adjudication | `MANUAL_REVIEW` | Create review task; notify staff |
| `UNDERWRITING_IN_PROGRESS` | `UnderwritingApproved` | Decision is final and application revision matches | `MID_PROVISIONING` | Emit `ProvisionMIDCommand`; notify |
| `UNDERWRITING_IN_PROGRESS` | `UnderwritingDeclined` | Decision is final | `REJECTED` | Record reason code, emit outcome event, notify |
| `MID_PROVISIONING` | `MIDProvisioned` | Acquirer response matches request | `POST_APPROVAL_SETUP` | Emit `ValidateSettlementBankCommand` and `RequestTerminalCommand` |
| `POST_APPROVAL_SETUP` | `BankValidatedAndTerminalRequested` | Required checks succeeded | `ACTIVE` | Emit `OnboardingActivated`; notify |
| Any nonterminal | `VendorDeadlineExpired` | Deadline/version still current | `MANUAL_REVIEW` or stage failure | Record timeout, issue cancellation/compensation if supported, notify |
| `REMEDIATION_REQUIRED` | `RemediationExpired` | Persisted deadline reached | `REJECTED` | Record expiry reason; emit outcome; notify |

Commands are requests, never assertions that the target operation succeeded. A command recipient emits a result event carrying the same `sagaId`, `correlationId`, command `idempotencyKey`, and causation identifier. Stale/duplicate responses are recorded as ignored or deduplicated and cannot regress a journey.

## ExtendedState contract

Spring State Machine `ExtendedState` contains only serializable, versioned orchestration data:

| Key | Type | Purpose |
|---|---|---|
| `schemaVersion` | integer | Migration/version of the serialized context |
| `journeyId`, `tenantId`, `applicationId` | UUID/string | Stable opaque identifiers |
| `applicationRevision` | integer | Prevents decisions against stale intake revisions |
| `currentStage`, `originatingStage` | enum | Current activity and manual-review resume point |
| `attemptsByStage` | map of stage to integer | Bounded retry policy |
| `providerCorrelationByStage` | map of stage to string | Opaque provider request correlation only |
| `deadlineByStage` | map of stage to UTC instant | Durable timeout scheduling |
| `remediation` | object | Requested evidence codes, attempt number, expiry |
| `decisionSummary` | object | Decision code, policy version, actor reference; no free-form sensitive data |
| `lastEventId`, `lastEventType` | UUID/string | Transition provenance |

Do not store provider payloads, document bytes, PAN/SAD, access tokens, bank credentials, or unbounded error text in ExtendedState. Large/versioned data belongs to its owning service. Persist an explicit serializer and schema migration strategy; Java native serialization is prohibited.

## Persistence and transaction configuration

PostgreSQL is the source of truth. Persist the state machine context and journey projection together with the inbox and outbox using the same datasource and transaction manager. Use optimistic locking (`@Version`) for the journey row and an inbox uniqueness constraint on `(consumer_name, event_id)`. On an optimistic-lock conflict, reload and re-evaluate the triggering event against the latest state; never blindly replay an old transition.

```yaml
spring:
  datasource:
    url: ${ONBOARDING_DB_URL}
    username: ${ONBOARDING_DB_USERNAME}
    password: ${ONBOARDING_DB_PASSWORD}
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        jdbc:
          time_zone: UTC
        order_inserts: true
        order_updates: true
  flyway:
    enabled: true
    validate-on-migrate: true
```

The production schema is Flyway-managed; credentials come from the deployment secret manager. A state transition transaction performs: lock/version check; deduplicate inbox event; load and restore machine; evaluate guards/actions; save serialized context and projection; persist emitted outbox rows; mark inbox complete; commit. No Kafka or provider network call is made inside this transaction.

Minimum relational records:

- `onboarding_journey(journey_id PK, tenant_id, application_id, state, state_version, application_revision, created_at, updated_at, deadline_at, terminal_at)`.
- `state_machine_context(journey_id PK/FK, machine_id, schema_version, context_payload, updated_at)`; payload encrypted at rest and restricted to allowlisted fields.
- `inbox_message(consumer_name, event_id, received_at, processed_at, outcome, PK(consumer_name,event_id))`.
- `outbox_message(event_id PK, aggregate_id, topic, message_key, event_type, schema_version, payload, headers, created_at, available_at, published_at, attempt_count, status)` with an index on unpublished due rows.
- `journey_transition(transition_id PK, journey_id, from_state, to_state, event_id, actor_ref, occurred_at)`; append-only with controlled access and no secrets/PII.

## Durable timeout policy

Vendor operations have a default **24-hour** deadline measured from command acceptance. Provider-specific shorter limits may be configured by operation; extensions require a recorded policy decision and must never exceed the global maximum without ARB approval. A deadline scheduler stores a durable timer record or scheduled command in PostgreSQL/outbox; an in-memory timer alone is insufficient. Every timer carries journey ID, expected state, and deadline generation so obsolete timers are harmless.

On vendor timeout, mark the attempt timed out, request provider cancellation if supported, and transition to `MANUAL_REVIEW` for unresolved/ambiguous outcomes or the stage's retryable failure state when safe. Do not issue a duplicate external operation unless the provider's idempotency contract permits it. The merchant remediation expiry is **14 calendar days** from notification acceptance, in UTC; a retry/resubmission creates a new generation and deadline. At expiry, transition to `REJECTED` with `REMEDIATION_EXPIRED`.

## Mermaid and contract maintenance

The workflow diagram is normative at the business-state level. Transition additions/removals, event semantics, timer changes, or terminal-state changes require corresponding updates to this specification, `event-catalog.md`, and the orchestrator AsyncAPI contract in the same change.
