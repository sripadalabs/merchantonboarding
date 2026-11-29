# Acquirer Boarding Context and Containers

## System context

```mermaid
C4Context
    title Merchant Onboarding - Acquirer Boarding Context
    Person(merchant, "Merchant", "Reviews, edits, completes, and signs the acquirer-hosted application")
    Person(partnerOps, "Partner Operations", "Tracks BAP and per-location status; handles integration exceptions")
    System(platform, "Merchant Onboarding Platform", "Creates partial boarding applications, receives verified callbacks, aggregates location readiness")
    System_Ext(acquirerApi, "Acquirer Boarding API", "Creates BAP and MER resources; returns synchronous identifiers; reports statuses and PFC references")
    System_Ext(hosted, "Acquirer Hosted Onboarding", "Merchant-editable application completion, location add/remove, and MPA signing")
    System_Ext(secretVault, "Platform Secrets Vault", "Stores retrieved per-location payment credentials under restricted access")
    Rel(merchant, platform, "Starts onboarding and views partner journey")
    Rel(platform, acquirerApi, "Creates PARTIAL BAP and queries MER/PFC by opaque IDs")
    Rel(acquirerApi, platform, "Posts verified BAP/MER status and lifecycle callbacks")
    Rel(merchant, hosted, "Redirects to or embeds hosted experience")
    Rel(hosted, acquirerApi, "Completes/edit application, adds/removes locations, signs MPA")
    Rel(partnerOps, platform, "Views parent and per-MER progress")
    Rel(platform, secretVault, "Writes retrieved PFC secrets by opaque vault reference")
```

The acquirer is authoritative for the BAP, each MER, hosted data collection and editability, MPA signing, compliance/underwriting review, partial/full approval, and PFC creation. The platform owns only its partner application data, callback verification and audit, internal journey projection, and protected handling of retrieved credentials. The examples and contracts use sanitized fields; no acquirer sample identities, IDs, secrets, or launch URLs are reproduced.

## Container view

```mermaid
C4Container
    title Merchant Onboarding - Acquirer Adapter Containers
    Person(merchant, "Merchant", "Uses partner onboarding and acquirer-hosted application")
    Person(partnerOps, "Partner Operations", "Monitors BAP and MER progress")
    System_Boundary(platform, "Merchant Onboarding Platform") {
        Container(shell, "React App Shell", "React 18+, Module Federation", "Authentication, routes, merchant redirect/iframe launch, partner operations shell")
        Container(mfe1, "Merchant Intake MFE", "React 18+", "Captures partner-known BAP/MER minimum and optional fields")
        Container(mfe2, "BAP Status MFE", "React 18+", "Displays acquirer-native BAP status and description without re-labeling it")
        Container(mfe3, "Location Approval MFE", "React 18+", "Displays independent per-MER status and parent/child aggregation")
        Container(mfe4, "Credential Readiness MFE", "React 18+", "Shows per-MER/PFC readiness metadata, never credential values")
        Container(mfe5, "Location Setup MFE", "React 18+", "Tracks per-location payment method and requested equipment configuration")
        Container(gateway, "API Gateway / BFF", "Managed gateway / Spring Boot", "OIDC, tenant and role routing; no domain ownership")
        Container(orchestrator, "Onboarding Orchestrator", "Java 21+, Spring Boot 3, Spring State Machine", "BAP/MER parent-child projection, verified webhook inbox, callback aggregation, outbox")
        Container(intake, "Merchant Intake Service", "Java 21+, Spring Boot 3", "Partner application data and synchronous BAP/MER create response")
        Container(status, "Acquirer Application Status Service", "Java 21+, Spring Boot 3", "Read model of native parent status and acquirer-managed progress")
        Container(locationStatus, "Merchant Location Approval Service", "Java 21+, Spring Boot 3", "Per-MER native lifecycle and partial-approval projection")
        Container(provisioning, "Platform Configuration Service", "Java 21+, Spring Boot 3", "Per-MER/PFC metadata and secure credential retrieval/vault handoff")
        Container(locationSetup, "Location Setup Service", "Java 21+, Spring Boot 3", "Per-location payment method and equipment request metadata")
        ContainerDb(db0, "Orchestrator PostgreSQL", "PostgreSQL", "Versioned BAP/MER state, callback inbox, audit, outbox")
        ContainerDb(db1, "Intake PostgreSQL", "PostgreSQL", "Partner-supplied application fields and partner references")
        ContainerDb(db2, "Status Projection PostgreSQL", "PostgreSQL", "Redacted acquirer parent status history")
        ContainerDb(db3, "Location Status PostgreSQL", "PostgreSQL", "Per-MER native status and parent/child summary")
        ContainerDb(db4, "PFC Metadata PostgreSQL", "PostgreSQL", "MER/PFC IDs, types, readiness, opaque vault references")
        ContainerDb(db5, "Location Setup PostgreSQL", "PostgreSQL", "Non-sensitive location payment/product request codes")
        ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "ID-only commands/events, inbox/outbox, retry and DLQ")
    }
    System_Ext(acquirer, "Acquirer APIs and Hosted Experience", "BAP/MER creation, merchant-editable hosted form and MPA signing, status callbacks, MER/PFC retrieval")
    System_Ext(vault, "Platform Secrets Vault", "Restricted storage for retrieved PFC credential values")
    Rel(merchant, shell, "Starts journey")
    Rel(partnerOps, shell, "Views application and location readiness")
    Rel(shell, mfe1, "Loads federated intake route")
    Rel(shell, mfe2, "Loads BAP status route")
    Rel(shell, mfe3, "Loads location approval route")
    Rel(shell, mfe4, "Loads credential readiness route")
    Rel(shell, mfe5, "Loads location setup route")
    Rel(mfe1, gateway, "HTTPS / OIDC")
    Rel(mfe2, gateway, "HTTPS / OIDC")
    Rel(mfe3, gateway, "HTTPS / OIDC")
    Rel(mfe4, gateway, "HTTPS / OIDC")
    Rel(mfe5, gateway, "HTTPS / OIDC")
    Rel(gateway, intake, "REST / OpenAPI 3.1")
    Rel(intake, gateway, "Returns no-store hosted launch URL for merchant redirect")
    Rel(gateway, status, "REST / OpenAPI 3.1")
    Rel(gateway, locationStatus, "REST / OpenAPI 3.1")
    Rel(gateway, provisioning, "Privileged REST / OpenAPI 3.1")
    Rel(gateway, locationSetup, "REST / OpenAPI 3.1")
    Rel(intake, acquirer, "Synchronous PARTIAL BAP create; receives BAP/MER IDs and hosted URL")
    Rel(shell, acquirer, "Redirects or embeds hosted experience using no-store launch URL")
    Rel(acquirer, orchestrator, "Verified HTTPS callback")
    Rel(orchestrator, kafka, "Commits minimized lifecycle events and secure retrieval intents")
    Rel(kafka, orchestrator, "Delivers intake/PFC results")
    Rel(kafka, status, "Delivers BAP-native status projection events")
    Rel(kafka, locationStatus, "Delivers per-MER lifecycle events")
    Rel(kafka, provisioning, "Delivers per-MER PFC retrieval commands")
    Rel(kafka, locationSetup, "Delivers location add/remove/status events")
    Rel(orchestrator, db0, "JPA / @Version / inbox + outbox")
    Rel(intake, db1, "JPA / encrypted PII")
    Rel(status, db2, "JPA / redacted status projection")
    Rel(locationStatus, db3, "JPA / per-MER status projection")
    Rel(provisioning, db4, "JPA / non-secret PFC metadata")
    Rel(locationSetup, db5, "JPA")
    Rel(provisioning, acquirer, "Retrieves active PFC by MER ID and PFC ID")
    Rel(provisioning, vault, "Stores credential values; publishes only vault reference")
```

Each service owns its database and migration lifecycle; cross-service table access is prohibited. The hosted page is acquirer-owned; the MFE launches it via a short-lived URL handoff and does not proxy or capture the acquirer's sensitive form. BAP create is synchronous by contract because the caller needs BAP and initial MER identifiers immediately. All subsequent status and child-location updates are callback-driven. PFC secret retrieval runs in a restricted backend boundary and never flows through the browser, Kafka, logs, traces, or general database rows.

## Cross-cutting runtime boundaries

- The acquirer adapter owns vendor wire schemas, status/action mapping, callback verification profile, versioning, and provider-specific retry/reconciliation. Domain services consume internal contracts only.
- Acquirer-native `BAP.status`, `BAP.status_description`, `MER.status`, and action values remain distinct from internal parent/child saga states. Preserve unknown native values for review; do not map them to approval.
- Parent BAP state and each child MER/PFC lifecycle are independent. Native BAP status `PARTIAL_APPROVAL` is projected internally as `BAP_PARTIALLY_APPROVED`; active locations and multiple card/ACH PFCs progress independently.
- Application PII enters through authorized HTTPS and is encrypted/minimized at rest. Kafka contains only opaque IDs/references, bounded status codes, and non-sensitive configuration codes.
- Retrieved PFC credential values are high-impact secrets; access is backend-only and may bring the integration boundary into PCI/connected-to scope. The QSA/security owner must decide final scope; the platform must not assume these credentials are out of scope.
- Outbound and inbound HTTP/Kafka propagation uses OpenTelemetry with secret-safe allowlisted attributes. Never record hosted URLs, credential values, raw callback bodies, names, email, addresses, or account details.
