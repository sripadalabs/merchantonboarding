# 05 — Settlement & Terminals

## 1. C4 Component Diagram

```mermaid
C4Component
    title Settlement and Terminals - Components
    Container_Boundary(settlement, "Settlement & Terminals Service") {
        Component(api, "Setup Status API", "Spring MVC", "Returns safe validation and terminal-request status")
        Component(handler, "Setup Command Handler", "Kafka adapter", "Deduplicates validation and terminal commands")
        Component(profile, "Settlement Profile", "DDD aggregate", "Owns settlement account reference and validation state")
        Component(bank, "Bank Validation Adapter", "Hexagonal adapter", "Validates account ownership using tokenized reference")
        Component(terminal, "Terminal Request", "DDD aggregate", "Tracks non-sensitive terminal request lifecycle")
        Component(acquirer, "Acquirer Terminal Adapter", "Hexagonal adapter", "Submits safe terminal configuration request")
        Component(outbox, "Inbox / Outbox", "Kafka + PostgreSQL", "Deduplication and durable result events")
    }
    ContainerDb(db, "Settlement PostgreSQL", "PostgreSQL", "Token references, validation state, terminal requests")
    ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "Bank and terminal commands/results")
    System_Ext(bankApi, "Bank Validation API", "Account ownership validation")
    System_Ext(host, "Core Acquirer Host", "Terminal request endpoint")
    Rel(kafka, handler, "Delivers setup commands")
    Rel(handler, profile, "Starts validation or terminal request")
    Rel(profile, bank, "Validates tokenized settlement reference")
    Rel(bank, bankApi, "Authenticated validation request")
    Rel(profile, terminal, "Creates terminal request after policy checks")
    Rel(terminal, acquirer, "Submits non-sensitive setup")
    Rel(acquirer, host, "Authenticated acquirer request")
    Rel(profile, db, "Persists state and outbox")
    Rel(outbox, kafka, "Publishes validation and terminal outcomes")
    Rel(api, profile, "Reads status and authorized corrections")
```

## 2. Tech Stack & Runtime Isolation

Java 21+, Spring Boot 3.x/Security, PostgreSQL/Flyway, Kafka, OpenAPI 3.1, AsyncAPI 2.6, OpenTelemetry, and React 18+ Settlement & Terminals MFE. Separate service/database/identities and explicit egress access isolate bank validation and acquirer host adapters. Account values are held by an approved payment-data/tokenization provider; this service stores only tokenized or opaque references and normalized outcomes.

## 3. Domain Model & Spring State Machine Persistence Schema

**Business responsibility:** validate settlement-account ownership and coordinate non-sensitive terminal setup requests after MID provisioning; report each result independently so the orchestrator can activate only after all required setup succeeds.

**Owned aggregates:** `SettlementProfile` (opaque settlement reference, bank-validation lifecycle, masked display metadata if approved); `BankValidationAttempt` (provider correlation, attempt/deadline, normalized result); `TerminalRequest` (MID reference, terminal profile code, quantity/configuration codes, acquirer request reference, status). No bank credentials or card/terminal cryptographic keys are owned here.

**Published domain events:** `SettlementBankValidated`, `SettlementBankValidationFailed`, `TerminalRequestAccepted`, `TerminalRequestFailed`. **Consumed orchestrator commands:** `ValidateSettlementBank`, `RequestTerminal`, `CancelSetupOperation`. Both operations are idempotent and correlated to the provisioned merchant and application.

**PCI-DSS scope classification:** settlement account information is sensitive financial data but not cardholder data; minimize and tokenize it, encrypt all allowed references, and do not place account/routing numbers in events or telemetry. Terminal configuration is restricted operational data. This service is not a CDE and must not receive PAN, SAD, CVV/CVC, PIN, track data, cryptographic keys, or payment transaction data. Terminal key injection and payment processing belong to separately assessed systems.

Use optimistic locking and transactionally persisted inbox/outbox records. Bank validation and terminal request are independent operations with independent outcomes/deadlines; activation requires the orchestrator to observe both required successes. Never mark one operation successful based on the other's result.

## 4. OpenAPI 3.1 & AsyncAPI 2.6 Contracts

REST exposes authorized setup status and settlement-reference correction workflows; raw account identifiers and provider details are never returned. AsyncAPI defines `ValidateSettlementBank`, `RequestTerminal`, and cancellation commands plus normalized bank and terminal result events. Messages include only application/MID opaque references, attempt, outcome, stable reason code, and safe terminal profile identifiers. Account tokens are not copied into general events unless the owning token provider's contract explicitly requires a scoped opaque token.

## 5. Error Handling, Outbox Retry, & DLQ Strategy

Bank provider timeout, invalid response, mismatch, and unavailable states are distinct; retry only where provider idempotency permits and route ambiguous ownership to remediation/manual review. Do not accept terminal requests until provisioning prerequisites are validated. Host acknowledgements are reconciled before retry after connection loss. Outbox is committed with each operation result; inbox deduplicates commands. Transient errors use bounded backoff/circuit breakers; invalid schemas and exhausted retries go to DLQ with redacted metadata and actionable reason codes. No failure is coerced to success to unblock activation.

## 6. Security, RBAC, & PCI/PII Scope

Use workload identity, authenticated bank/acquirer connections, isolated secrets, strict egress, TLS, encryption at rest, and least-privilege database access. Merchant settlement changes require strong authentication and verification; staff overrides require separate role, reason, and audit. Mask references in the UI and logs. No raw bank account/routing numbers, PAN, SAD, PIN, CVV/CVC, track data, terminal cryptographic keys, or provider payloads in Kafka/logs/traces. Tokenized references are treated as sensitive and scoped to the authorized provider.

## 7. OpenTelemetry Spans, Metrics, & Alerts

Trace validation and terminal request lifecycles with W3C context; record provider operation name and bounded outcome only. Metrics include validation and terminal success/failure, provider latency/timeouts, ambiguous acknowledgements, remediation age, independent operation backlog, outbox age, consumer lag, and DLQ count. No account numbers, token values, MID raw host references, or card data in attributes or labels. Alert on provider degradation, stale setup, failed required operation, and unexplained activation-blocked backlog.

## 8. Non-Functional Requirements (Latency, SLA, Concurrency)

Status API p95 <= 300 ms and durable command acceptance p95 <= 500 ms. Provider workflows are asynchronous and use a 24-hour default deadline; activation remains blocked until all required setup outcomes are durable. Apply provider-specific concurrency limits, idempotency, circuit breakers, and fair tenant quotas. Initial API availability objective is 99.9%; provider completion SLO is tracked separately. Recovery reconciles in-flight bank and terminal operations before replay.

## 9. Hexagonal Package Layout & Coding Agent Guardrails

```text
com.acquirer.onboarding.settlement
  domain/profile/                # SettlementProfile and validation attempts
  domain/terminal/               # TerminalRequest lifecycle
  application/port/in/           # Validate, request, query, correct use cases
  application/port/out/          # Repository, bank, acquirer, outbox ports
  adapter/in/kafka/              # Setup command consumers
  adapter/in/web/                # Safe status and authorized correction APIs
  adapter/out/bank/               # Bank validation integration
  adapter/out/acquirer/           # Terminal request integration
  adapter/out/persistence/       # JPA, inbox/outbox, migrations
  configuration/
```

Never persist raw account credentials or cardholder/terminal secrets. Do not activate based on partial setup, retry ambiguous host operations blindly, or log request/response payloads. Keep bank validation and terminal outcomes separate, preserve idempotency and audit, and update both event contracts and negative-path tests when behavior changes.
