# Event Catalog and Messaging Conventions

## Topic and message conventions

Kafka Topic names use lowercase dotted segments:

- Commands: `acquirer.onboarding.<domain>.commands.v1`
- Events: `acquirer.onboarding.<domain>.events.v1`
- Retry and dead-letter topics append `.retry` or `.dlq` to the canonical topic; they retain the same message schema and original routing metadata.

For a **command**, `<domain>` identifies the target bounded context that owns and handles the requested operation. For an **event**, `<domain>` identifies the bounded context that committed and publishes the fact. The orchestrator therefore publishes commands to the target slice's `.commands.v1` topic and consumes each producer's `.events.v1` topic. The bounded contexts are `orchestrator`, `intake`, `compliance`, `underwriting`, `provisioning`, `settlement`, and the `notification` integration. Do not publish one domain's event under another domain's topic. Topics have explicit retention, partition count, replication, ACL, and schema compatibility settings provisioned as infrastructure-as-code. Use `sagaId` as the key for journey-ordered messages; use the owned aggregate ID when per-aggregate ordering is required. Do not rely on global ordering across partitions.

Commands express intent and target one owning service. Events are immutable facts and are emitted only after the owner commits the fact. Event names use past tense; command names use imperative intent. Consumers must tolerate duplicates and out-of-order delivery, verify correlation/causation, and reject unsupported schema versions visibly.

## CloudEvents envelope

Use CloudEvents 1.0 JSON structured content for Kafka values. The event body is versioned independently from the envelope. Standard Kafka headers carry W3C trace context (`traceparent`, `tracestate`) and the following required routing fields; duplicate the IDs in the envelope when a consumer needs to preserve them after republishing.

```json
{
  "specversion": "1.0",
  "id": "018f0000-0000-7000-8000-000000000001",
  "source": "urn:acquirer:onboarding:compliance",
  "type": "com.acquirer.onboarding.compliance.kyb-passed.v1",
  "subject": "journeys/018f0000-0000-7000-8000-000000000002",
  "time": "2026-01-15T10:30:00Z",
  "datacontenttype": "application/json",
  "dataschema": "urn:acquirer:schema:onboarding:kyb-passed:v1",
  "tenantid": "tenant-opaque-id",
  "correlationid": "018f0000-0000-7000-8000-000000000003",
  "sagaid": "018f0000-0000-7000-8000-000000000002",
  "idempotencykey": "kyb:application-opaque-id:attempt-1",
  "data": {
    "applicationId": "018f0000-0000-7000-8000-000000000004",
    "verificationCaseId": "018f0000-0000-7000-8000-000000000005",
    "outcome": "PASSED",
    "policyVersion": "2026-01"
  }
}
```

`dataschema` is a stable schema identifier; production registry resolution is configured by the platform schema registry. Required message metadata:

| Field/header | Requirement |
|---|---|
| `eventId` / CloudEvents `id` | Globally unique and stable across delivery retries |
| `correlationId` / `correlationid` | Stable request/journey interaction correlation |
| `sagaId` / `sagaid` | Stable onboarding journey identifier |
| `idempotencyKey` / `idempotencykey` | Stable for the same requested business effect |
| `causationId` | ID of the command/event that directly caused this message |
| `tenantId` / `tenantid` | Opaque tenant scope; validated against authenticated producer |
| `traceparent`, optional `tracestate` | W3C Trace Context; never place personal data in baggage |
| `schemaVersion` | Major version in event type/topic and schema registry |

## Domain event catalog

Names below are canonical event types; each event is published on the owning domain's `.events.v1` topic. Payload schemas contain opaque IDs, enumerated outcomes, policy versions, and timestamps only unless a slice contract explicitly classifies a necessary field.

| Owner | Event | Meaning / principal consumer |
|---|---|---|
| Intake | `ApplicationSubmitted` | Application accepted; orchestrator starts journey |
| Intake | `ApplicationAmended` | Merchant changed a permitted field; orchestrator records revision |
| Compliance | `KYBPassed`, `KYBFailed`, `KYBRemediationRequested`, `KYBManualReview` | KYB result; orchestrator advances or routes |
| Compliance | `KYCPassed`, `KYCFailed`, `KYCRemediationRequested`, `KYCManualReview` | KYC result; orchestrator advances or routes |
| Compliance | `RemediationEvidenceReceived` | Evidence is available by opaque reference |
| Underwriting | `UnderwritingApproved`, `UnderwritingDeclined`, `UnderwritingManualReview` | Final or escalated risk decision |
| Provisioning | `MIDProvisioned`, `ProvisioningFailed`, `ProvisioningException` | Acquirer provisioning result |
| Settlement | `SettlementBankValidated`, `SettlementBankValidationFailed` | Bank ownership/validity result; no credentials |
| Settlement | `TerminalRequestAccepted`, `TerminalRequestFailed` | Terminal request result |
| Orchestrator | `JourneyStarted`, `JourneyStateChanged`, `OnboardingActivated`, `OnboardingRejected` | Journey lifecycle projection for subscribers |
| Notification integration | `NotificationRequested`, `NotificationDelivered`, `NotificationFailed` | Delivery lifecycle; no message body or contact details in events |

## Domain command catalog

Commands follow the same naming and ownership rules and use the domain `.commands.v1` topic. Orchestrator-emitted commands include `StartKYBVerification`, `StartKYCVerification`, `RequestRemediation`, `CreateManualReviewTask`, `ProvisionMID`, `ValidateSettlementBank`, `RequestTerminal`, `SendNotification`, and `CancelProviderOperation`. Each command includes the target aggregate reference, correlation/saga/idempotency metadata, requested-at time, and only the minimal data required by its target owner.

## Delivery, retries, and DLQ

The producer writes the aggregate change and outbox record atomically. A publisher claims due rows with bounded leases, publishes, then marks success; a crash between Kafka acknowledgement and marking success may duplicate the event. Consumer processing inserts the inbox deduplication key and commits its domain effect and resulting outbox records atomically. Reprocessing an already completed inbox key is a no-op with a measurable duplicate counter.

Transient failures use bounded exponential backoff with jitter and a maximum age; deterministic schema/validation errors are not retried indefinitely. After the configured retry budget, route the original envelope plus failure metadata to the topic-specific DLQ, alert the owning team, and preserve the original event ID and trace context. DLQ replay is an audited operator action with a replay reason and idempotency preservation; never edit a message in place or silently discard poison messages.

## Compatibility rules

Additive optional fields and new event types are backward compatible when defaults are safe. Do not rename/remove fields, change field meaning, loosen an enum in a way that breaks consumers, or change key/ordering semantics without a major version and migration plan. Contract tests validate producer payloads against registered schemas and consumer compatibility in CI. Unknown enum values are handled explicitly as unsupported outcomes and sent to a review/error path, not interpreted as success.
