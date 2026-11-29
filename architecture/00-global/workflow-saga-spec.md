# Acquirer Boarding Journey and Saga

## Authority and boundaries

The acquirer owns the Boarding Application (BAP), each child Merchant location (MER), hosted merchant data collection, MPA signing, underwriting/compliance decisions, native status descriptions, partial/full approval, and Platform Configuration (PFC) creation. The platform coordinates these interactions and maintains an auditable projection; it does not run separate KYB, KYC, underwriting, bank-validation, or acquirer-provisioning decision workflows for this adapter.

One parent `BoardingJourney` represents a single acquirer BAP and owns a set of independently progressing `MerchantLocationJourney` children keyed by MER ID. BAP status and MER status remain distinct acquirer-native values alongside a separate internal projection. The BAP may be `PARTIAL_APPROVAL` while locations have different statuses. Overall BAP approval is not equivalent to every location having retrieved credentials. Platform activation/readiness is calculated per location and per PFC; it must not overwrite native status.

The acquirer-specific REST payload and callback mapping live behind the `AcquirerBoardingPort` and one versioned adapter/configuration profile. Kafka carries only minimized identifiers, status codes, references, and non-sensitive configuration. A callback is durably accepted only after authentication/integrity verification, replay/idempotency checks, and an atomic PostgreSQL inbox, projection, audit, and outbox transaction.

## Journey

```mermaid
stateDiagram-v2
    [*] --> BAP_CREATE_PENDING: Partner submits PARTIAL boarding application
    BAP_CREATE_PENDING --> ACQUIRER_IN_PROGRESS: Synchronous create returns BAP/MER IDs
    ACQUIRER_IN_PROGRESS --> ACQUIRER_IN_PROGRESS: Hosted edits, signature, or acquirer status callback
    ACQUIRER_IN_PROGRESS --> BAP_PARTIALLY_APPROVED: BAP native status PARTIAL_APPROVAL
    BAP_PARTIALLY_APPROVED --> BAP_PARTIALLY_APPROVED: Additional location status/approval callback
    BAP_PARTIALLY_APPROVED --> BAP_APPROVED: BAP native status APPROVED
    ACQUIRER_IN_PROGRESS --> BAP_APPROVED: BAP native status APPROVED
    BAP_APPROVED --> BAP_APPROVED: Per-location PFC readiness/retrieval continues
    BAP_APPROVED --> [*]
```

The diagram is the internal parent orchestration view, not a replacement for the acquirer status machine. The platform does not know whether the merchant opened the hosted experience or signed the MPA until an acquirer callback reports its progress; keep that page and its data edits acquirer-owned. Store native `status`, `status_description`, `previous_status`, action type, and action ID without assuming a complete vendor enum. Unknown native values are retained and surfaced as `UNMAPPED`, never promoted to success. `IN_PROGRESS`, `PARTIAL_APPROVAL`, and `APPROVED` are known BAP status values. Human-readable descriptions indicating signature or review milestones are provider-controlled descriptions, not internal state names.

Each child location has an independent projection:

```mermaid
stateDiagram-v2
    [*] --> MER_CREATED: Synchronous create response or verified add callback
    MER_CREATED --> MER_IN_PROGRESS: Native MER status IN_PROGRESS
    MER_IN_PROGRESS --> MER_IN_PROGRESS: Acquirer status/review update
    MER_IN_PROGRESS --> MER_INACTIVE: Native MER status INACTIVE / removal callback
    MER_IN_PROGRESS --> MER_ACTIVE: Native MER status ACTIVE with one or more PFC IDs
    MER_ACTIVE --> CREDENTIALS_PENDING: Persist PFC references without secret values
    CREDENTIALS_PENDING --> CREDENTIALS_AVAILABLE: Secure PFC retrieval and vault write succeed
    CREDENTIALS_PENDING --> CREDENTIALS_PENDING: Retry/reconcile retrieval by MER/PFC IDs
    CREDENTIALS_AVAILABLE --> [*]
    MER_INACTIVE --> [*]
```

Native MER status and internal credential readiness are separate fields. A BAP approval callback does not activate every child automatically. A removed location is retained for audit as inactive; omission from a later callback snapshot is not a deletion signal. One MER can own multiple PFCs, including distinct payment credential types; track readiness independently for each `(MER ID, PFC ID)` pair. A location's platform readiness is derived from its native active status and the configured required PFC set, not from the parent BAP alone.

## Create and hosted onboarding

The partner submits an application with `application_type=PARTIAL`, a partner-generated BAP `reference`, legal name, agreed pricing/software profile, primary-contact details, and one or more initial MER entries with stable partner references and DBA names. Optional company/owner data, location industry/website, payment preferences (card or ACH where configured), fulfillment address, and product requests are captured only when supplied and supported by the adapter profile. The adapter sends one synchronous acquirer create request and persists the BAP ID, every returned MER ID/reference, and provider timestamps before returning success to the caller. A retry uses the partner idempotency key/reference and must not create duplicate BAPs.

The create response includes the BAP ID, initial MER IDs, native BAP/MER statuses, and the acquirer-hosted launch URL. The URL is a bearer-capability: deliver only to the authorized merchant launch flow, use no-store responses, do not persist it beyond an explicitly bounded launch-session need, and never publish it to Kafka, logs, traces, analytics, or referrers. The acquirer-hosted page displays partner-supplied values and allows the merchant to edit them. A merchant may add or remove a location before completing the hosted process; the acquirer reports those changes through callbacks with the affected MER. Once the merchant completes the application and signs the MPA, the hosted experience does not permit further edits or location changes; subsequent changes are acquirer-governed corrections, not partner-side mutation.

MPA signing and review remain acquirer-owned. The platform records the acquirer's status callback, including native status and description; it must not claim a signature or underwriting outcome that was not reported. Do not model KYB/KYC as separate platform states when this acquirer keeps them internal.

## Callback processing and aggregation

The webhook endpoint first validates the configured acquirer authentication/integrity mechanism at the trusted ingress/adapter boundary; the adapter profile documents the actual mechanism and key rotation. Reject unverifiable requests. Validate payload shape, BAP/MER relationship, supported action family, timestamp bounds where the provider supplies usable timestamps, and monotonic entity update rules. Persist the provider action ID as a unique idempotency key (scoped by provider and action type); when no action ID exists, use a keyed digest of the canonical verified payload plus entity/timestamp and retain a bounded replay window. Repeated deliveries return the same accepted outcome without repeating transitions. Reject altered replays, quarantine unknown action types/statuses for review, and alert. Do not trust callback URLs, references, or payload fields as authorization to expose another tenant's record.

Callbacks are notifications, not a complete authoritative snapshot of every child. Apply the identified BAP/MER/action delta; preserve earlier child records and partner references. `BOARDING_APPLICATION_MERCHANT_ADDED` creates/links the new MER to the BAP; `BOARDING_APPLICATION_MERCHANT_REMOVED` marks that MER inactive and retains its history. BAP status actions update only the parent native-status projection and any explicitly supplied previous status. A merchant-status action updates only that MER and its PFC metadata. Stale callbacks are auditable and ignored for current state, not allowed to regress it.

The aggregate summary includes total and active/inactive location counts, per-location native status, PFC readiness by credential type, and a distinct overall provisioning/readiness summary. Do not call a BAP “fully ready” merely because its native status is `APPROVED`; use an explicitly named aggregate such as `ALL_CONFIGURED_LOCATIONS_READY` only after every in-scope active MER has all configured required PFC credentials available. Location adds/removals before hosted completion update the aggregation set; an inactive child is excluded from active readiness counts but remains queryable.

## State-machine events and actions

| Trigger | Guard | Parent/child action |
|---|---|---|
| `CreateBAPRequested` | Authorized tenant; non-empty initial location set; idempotency key unused | Intake calls adapter synchronously outside the state transaction; persist response IDs and native statuses; return launch URL only to caller; emit ID-only `BoardingApplicationCreated` |
| `BAPStatusCallbackAccepted` | Callback verified and action not already processed | Preserve native BAP status/description/previous status; update internal projection by adapter mapping; emit `AcquirerApplicationStatusObserved` |
| `MERAddedCallbackAccepted` | Verified BAP relationship; new MER ID or idempotent replay | Create/link child; emit `MerchantLocationAdded` with opaque IDs/references only |
| `MERRemovedCallbackAccepted` | Verified relationship; callback identifies the child | Mark child native status `INACTIVE`; record removal action; emit `MerchantLocationRemoved` |
| `MERStatusCallbackAccepted` | Verified relationship and callback version is current | Update only that child's native status; store sanitized PFC metadata; emit `MerchantLocationStatusObserved` |
| `PFCReady` | MER is known and active; PFC ID belongs to that MER | Queue a secure retrieval command containing MER/PFC IDs only |
| `PFCSecretRetrieved` | Acquirer response matches requested MER/PFC IDs and validates | Write secret material to the approved secrets vault; persist vault reference and metadata; emit `PlatformConfigurationCredentialsAvailable` without secret material |
| `PFCSecretRetrievalFailed` | Retry/reconciliation policy allows | Keep PFC pending; retry idempotently or raise an operator incident; never emit success |

`AcquirerApplicationStatusObserved`, location lifecycle events, and PFC metadata events are facts committed with the projection. No state-machine action calls the provider or secrets vault while the PostgreSQL transaction is open; external effects use durable outbox commands/adapters and idempotent reconciliation.

## ExtendedState and persistence

ExtendedState is an allowlisted, versioned orchestration context: `schemaVersion`, opaque `journeyId`, tenant and partner application IDs, BAP ID, application reference, internal parent state, native BAP status/description code, callback action watermark, location-ID set, per-MER native status and last action/time, per-PFC ID/type/status/vault reference, and version/deadline metadata. Store free-form provider status descriptions in a separately access-controlled, bounded audit field if operationally necessary; never use them as metric labels. Do not store raw callback payloads, launch URLs, contact/owner/address data, bank account data, provider credentials, or PFC secret values in ExtendedState.

PostgreSQL persists parent and child records with `@Version`, an inbox uniqueness constraint on provider/action ID, append-only transition/callback audit, timeout/reconciliation records, and outbox rows. A single transaction updates callback inbox, relevant parent/child projection, audit record, aggregate summary, and emitted outbox facts. The create call's database request record is committed before the provider call with idempotency reservation; the synchronous response is committed before returning. An ambiguous timeout is reconciled by partner reference/provider lookup before retry; it is not blindly re-created. Spring State Machine context uses a versioned JSON codec; Java native serialization is prohibited.

## Failure, timeout, and recovery

Configure HTTP timeouts, retry limits, and reconciliation schedules per acquirer API operation based on the provider contract; this guide defines no provider completion SLA or merchant remediation expiry. A create request with ambiguous transport outcome is reconciled by stable partner reference or provider lookup before another create. Webhook failures are acknowledged only after durable acceptance; use the provider's documented retry expectations, and expose an operational replay path. Outbox delivery is at least once with bounded exponential backoff; consumers deduplicate by event ID. A stale/duplicate callback does not regress the projection; a valid unknown status is stored and raised for adapter mapping rather than dropped.

PFC retrieval failure leaves credentials pending for retry/reconciliation. If a PFC is returned for the wrong MER/PFC, reject and raise a security incident. On vault failure, do not mark credentials available or publish an availability event. Credential rotation/retrieval never logs or exposes secret material in Kafka; incident and support paths use vault references and metadata only.

## Contract and operational invariants

- Acquirer-native status and action values are stored separately from internal saga states and are never presented as equivalent enums.
- The acquirer is authoritative for application completion, MPA signing, review, approval, MER activation, and PFC readiness; the platform is authoritative only for its receipt, projection, and secret-vault persistence.
- Parent BAP and child MER progress are independent. Native BAP status `PARTIAL_APPROVAL` maps to the distinct internal projection `BAP_PARTIALLY_APPROVED`; neither it nor native parent `APPROVED` proves every PFC credential was retrieved.
- The same MER may have multiple PFCs. Store no credential values in SQL outbox/inbox, Kafka payloads, DLQ records, logs, traces, audit text, or metrics.
- Changes to adapter mappings, callback verification, status handling, or required-PFC aggregation are contract/ARB changes. Provider-specific formats remain behind versioned adapter configuration.
