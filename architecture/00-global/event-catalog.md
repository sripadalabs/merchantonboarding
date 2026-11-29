# Acquirer Boarding Event Catalog

## Topic and ownership conventions

Kafka topics use lowercase dotted names:

- Commands: `acquirer.onboarding.<domain>.commands.v1`
- Events: `acquirer.onboarding.<domain>.events.v1`
- Retry and dead-letter topics append `.retry` or `.dlq` to the canonical topic.

For commands, `<domain>` is the owning target. For events, it is the producer that committed the fact. Acquirer BAP/MER wire formats and endpoint behavior remain behind the versioned `AcquirerBoardingAdapter`; these internal event schemas are not vendor payload copies. Topics are provisioned with explicit ACLs, retention, partitions, replication, and schema compatibility. Partition by BAP/journey ID for parent ordering; MER-specific order is tracked per child and must not be inferred across partitions.

The acquirer sends callbacks over the configured verified inbound endpoint. The adapter verifies the provider's configured authentication/integrity profile, normalizes the verified callback, and commits it through the orchestrator's PostgreSQL inbox/outbox. Only sanitized facts are published internally. Callback IDs/action IDs are deduplication keys; no raw callback body or hosted launch URL is sent to Kafka.

## CloudEvents envelope

Use CloudEvents 1.0 JSON structured content for Kafka values. W3C `traceparent`/`tracestate` are carried in Kafka headers. Standard envelope and routing fields are:

```json
{
  "specversion": "1.0",
  "id": "018f0000-0000-7000-8000-000000000001",
  "source": "urn:acquirer:onboarding:orchestrator",
  "type": "com.acquirer.onboarding.orchestrator.merchant-location-status-observed.v1",
  "time": "2026-01-15T10:30:00Z",
  "datacontenttype": "application/json",
  "dataschema": "urn:acquirer:schema:onboarding/merchant-location-status-observed/v1",
  "tenantid": "opaque-tenant-reference",
  "correlationid": "018f0000-0000-7000-8000-000000000003",
  "sagaid": "018f0000-0000-7000-8000-000000000002",
  "idempotencykey": "opaque-provider-action-reference",
  "causationid": "018f0000-0000-7000-8000-000000000004",
  "data": {
    "boardingApplicationId": "opaque-bap-reference",
    "merchantId": "opaque-mer-reference",
    "nativeStatus": "ACTIVE",
    "platformConfigurationIds": ["opaque-pfc-reference"]
  }
}
```

`BAP`, `MER`, and `PFC` identifiers are opaque acquirer references. Event data must not include contact/owner/address fields, hosted URLs, raw provider payloads, credential values, vault secrets, or cardholder data.

## Internal event catalog

| Owning context | Event | Contract meaning |
|---|---|---|
| Merchant intake | `BoardingApplicationCreated` | Synchronous acquirer create succeeded; carries BAP ID/reference and initial MER IDs/references/native statuses; never application PII or hosted URL |
| Orchestrator | `AcquirerApplicationStatusObserved` | Verified BAP callback status, bounded native status/description code and action ID; preserves acquirer status separately from internal state |
| Orchestrator | `MerchantLocationAdded` | Verified hosted-flow add callback established a new child MER ID/reference |
| Orchestrator | `MerchantLocationRemoved` | Verified remove callback set the identified MER inactive; historical child retained |
| Orchestrator | `MerchantLocationStatusObserved` | Native status change for one MER and its PFC metadata IDs/types only |
| Orchestrator | `BoardingJourneyStateChanged` | Internal parent projection changed; not an acquirer-native status |
| Orchestrator | `MerchantLocationLifecycleChanged` | Internal child projection changed; not an acquirer-native status |
| Provisioning | `PlatformConfigurationCredentialsAvailable` | Credential retrieval and vault write succeeded; contains MER/PFC IDs, credential type, and opaque vault reference only |
| Provisioning | `PlatformConfigurationRetrievalFailed` | Bounded failure code and identifiers for retry/operations; contains no provider response/secret |
| Location setup | `LocationSetupProfileChanged` | Non-sensitive payment-method/product request codes changed for a location |

Acquirer-native callback values are preserved as bounded strings (and optionally a redacted description code) to allow provider evolution; unknown values are never treated as approved/active. The platform does not publish separate KYB, KYC, bureau, bank-validation, or internal underwriting-decision events for this acquirer flow.

## Command catalog

Commands target one owning context and express intent:

- `CreateBoardingApplication` — sent synchronously through the adapter port; request data includes the minimum partner-captured application fields, and the response returns BAP/MER IDs. Personal data is not transported over Kafka for this action.
- `OpenHostedOnboarding` — authorized launch lookup by internal BAP reference; returns a short-lived acquirer URL only over TLS to the merchant session, never over Kafka.
- `RetrievePlatformConfigurationCredentials` — secure provisioning command containing MER ID and PFC ID only; the secret returned by the acquirer is handed directly to the approved vault adapter.
- `ReconcileBoardingApplication` / `ReconcilePlatformConfiguration` — audited reads keyed by opaque provider IDs/references; no repeat create or credential publication.

## Callback verification, delivery, and DLQ

Before state mutation, verify the configured provider authentication/integrity mechanism, request size, content type, timestamp/replay window where supplied, BAP-to-MER relationship, and allowed action family. Do not invent a signature header or algorithm: use the versioned acquirer profile populated from its onboarding/security contract, fail closed when no verifiable profile is configured, and document key rotation. Deduplicate by `(provider, actionId, actionType)`; if a callback family lacks an action ID, use a keyed digest of the canonical verified payload and provider timestamp with bounded retention. A byte-different repeat under the same action ID is a security anomaly. Acknowledge only after durable inbox/projection/outbox commit; duplicates return the original accepted outcome.

Outbox and inbox commit atomically with the corresponding records. Delivery is at least once; consumers deduplicate by `eventId` and preserve BAP/MER causality. Retry transient errors with bounded backoff and jitter; quarantine malformed, unverifiable, unknown action, or unsupported schema messages with redacted metadata and an alert. DLQ replay is a privileged, audited action; never rewrite or silently discard a callback. Out-of-order callbacks are retained for audit but cannot regress an entity projection.

## Schema and compatibility rules

Additive optional fields and new event types are backward compatible when safe. Do not change the meaning of native status values, collapse parent and child status, remove callback action identity, or turn a vault reference into a credential value. Version incompatible contracts under a new major topic/schema. Adapter-specific status mapping is configuration-versioned, tested against sanitized fixtures, and never broadened by guessing unknown values.
