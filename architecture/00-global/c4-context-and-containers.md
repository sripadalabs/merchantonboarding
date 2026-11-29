# Platform Context and Containers

## System context

The platform coordinates merchant applications from intake through compliance, underwriting, MID provisioning, settlement-bank validation, terminal request, and activation. Human decisions and external-provider responses are asynchronous inputs; the orchestrator owns journey progression, not the domain records of participating slices.

```mermaid
C4Context
    title Merchant Onboarding Platform - System Context
    Person(merchant, "Merchant", "Submits an application and responds to remediation requests")
    Person(underwriter, "Underwriter", "Reviews exceptions and records a decision")
    Person(ops, "Operations Administrator", "Monitors journeys and resolves operational exceptions")
    System(platform, "Merchant Onboarding Platform", "Coordinates intake, verification, risk, provisioning, and activation")
    System_Ext(kyb, "KYB/KYC Providers", "Business and identity verification")
    System_Ext(bureau, "Credit Bureau", "Business credit and risk data")
    System_Ext(bank, "Bank Validation API", "Validates settlement account ownership")
    System_Ext(acquirer, "Core Acquirer Host", "Creates merchant identifiers and terminal requests")
    System_Ext(notifications, "Notification Service", "Delivers email, SMS, and in-product notifications")
    System_Ext(documents, "Document Blob Store", "Encrypted, access-controlled evidence objects")
    Rel(merchant, platform, "Submits application, evidence, and remediation")
    Rel(underwriter, platform, "Reviews and decides")
    Rel(ops, platform, "Monitors and administers")
    Rel(platform, kyb, "Requests verification; receives result")
    Rel(platform, bureau, "Requests credit data; receives result")
    Rel(platform, bank, "Requests account validation; receives result")
    Rel(platform, acquirer, "Requests MID and terminal provisioning")
    Rel(platform, notifications, "Sends notification commands")
    Rel(platform, documents, "Stores and retrieves evidence by opaque reference")
```

## Container view

The five independently deployed domain MFEs map to slices 01–05. The operations Journey Tracker React MFE is delivered as an App Shell-hosted route/capability rather than a sixth domain MFE. All service-to-service business communication is contract-first and asynchronous through Kafka where a request requires a long-running workflow; synchronous APIs are for user-facing queries, submission, and explicitly bounded commands.

```mermaid
C4Container
    title Merchant Onboarding Platform - Runtime Containers
    Person(merchant, "Merchant", "Uses onboarding experience")
    Person(staff, "Underwriter / Operations", "Uses staff experience")
    System_Boundary(platform, "Merchant Onboarding Platform") {
        Container(shell, "React App Shell", "React 18+, Module Federation", "Authentication bootstrap, navigation, route composition, shared design system, Journey Tracker route")
        Container(mfe1, "Merchant Intake MFE", "React 18+, Module Federation", "Application capture and submission")
        Container(mfe2, "KYB/KYC Compliance MFE", "React 18+, Module Federation", "Verification and remediation workbench")
        Container(mfe3, "Underwriting & Risk MFE", "React 18+, Module Federation", "Decision and manual review workbench")
        Container(mfe4, "MID Provisioning MFE", "React 18+, Module Federation", "Provisioning status and exception handling")
        Container(mfe5, "Settlement & Terminals MFE", "React 18+, Module Federation", "Bank validation and terminal setup")
        Container(gateway, "API Gateway / BFF", "Spring Boot / managed gateway", "OIDC enforcement, routing, request shaping, rate limits; no domain ownership")
        Container(orchestrator, "Onboarding Orchestrator", "Java 21+, Spring Boot 3, Spring State Machine", "Persisted journey state, guards, timers, transactional outbox")
        Container(intake, "Merchant Intake Service", "Java 21+, Spring Boot 3", "Application aggregate and evidence references")
        Container(compliance, "KYB/KYC Compliance Service", "Java 21+, Spring Boot 3", "Verification cases and provider adapters")
        Container(underwriting, "Underwriting & Risk Service", "Java 21+, Spring Boot 3", "Risk assessment and decision")
        Container(provisioning, "MID Provisioning Service", "Java 21+, Spring Boot 3", "Acquirer provisioning request and MID lifecycle")
        Container(settlement, "Settlement & Terminals Service", "Java 21+, Spring Boot 3", "Settlement account validation and terminal requests")
        ContainerDb(db0, "Orchestrator PostgreSQL", "PostgreSQL", "Journey, state-machine context, inbox, outbox")
        ContainerDb(db1, "Intake PostgreSQL", "PostgreSQL", "Intake-owned application data")
        ContainerDb(db2, "Compliance PostgreSQL", "PostgreSQL", "Compliance cases and minimized verification outcomes")
        ContainerDb(db3, "Underwriting PostgreSQL", "PostgreSQL", "Risk assessment and decisions")
        ContainerDb(db4, "Provisioning PostgreSQL", "PostgreSQL", "Provisioning requests and MID references")
        ContainerDb(db5, "Settlement PostgreSQL", "PostgreSQL", "Validation results and terminal requests")
        ContainerQueue(kafka, "Kafka Event Broker", "Apache Kafka", "Versioned commands/events, durable partitions, retry and DLQ topics")
    }
    System_Ext(providers, "External Providers and Acquirer", "KYB/KYC, bureau, bank validation, core acquirer, notifications, document store")
    Rel(merchant, shell, "Uses")
    Rel(staff, shell, "Uses")
    Rel(shell, mfe1, "Loads federated route")
    Rel(shell, mfe2, "Loads federated route")
    Rel(shell, mfe3, "Loads federated route")
    Rel(shell, mfe4, "Loads federated route")
    Rel(shell, mfe5, "Loads federated route")
    Rel(mfe1, gateway, "HTTPS / OIDC")
    Rel(mfe2, gateway, "HTTPS / OIDC")
    Rel(mfe3, gateway, "HTTPS / OIDC")
    Rel(mfe4, gateway, "HTTPS / OIDC")
    Rel(mfe5, gateway, "HTTPS / OIDC")
    Rel(gateway, intake, "REST / OpenAPI 3.1")
    Rel(gateway, compliance, "REST / OpenAPI 3.1")
    Rel(gateway, underwriting, "REST / OpenAPI 3.1")
    Rel(gateway, provisioning, "REST / OpenAPI 3.1")
    Rel(gateway, settlement, "REST / OpenAPI 3.1")
    Rel(gateway, orchestrator, "REST / OpenAPI 3.1")
    Rel(orchestrator, kafka, "Publishes commands/events")
    Rel(kafka, orchestrator, "Delivers journey results")
    Rel(kafka, intake, "Delivers commands/events")
    Rel(kafka, compliance, "Delivers commands/events")
    Rel(kafka, underwriting, "Delivers commands/events")
    Rel(kafka, provisioning, "Delivers commands/events")
    Rel(kafka, settlement, "Delivers commands/events")
    Rel(orchestrator, db0, "JPA / optimistic locking")
    Rel(intake, db1, "JPA")
    Rel(compliance, db2, "JPA")
    Rel(underwriting, db3, "JPA")
    Rel(provisioning, db4, "JPA")
    Rel(settlement, db5, "JPA")
    Rel(compliance, providers, "KYB/KYC provider adapters")
    Rel(underwriting, providers, "Credit bureau adapter")
    Rel(provisioning, providers, "Core acquirer adapter")
    Rel(settlement, providers, "Bank validation and terminal adapters")
    Rel(orchestrator, providers, "Notification commands via integration")
```

Each service has its own PostgreSQL database/schema and migration ownership; cross-service database reads and writes are prohibited. The gateway is not an authorization substitute: services enforce audience, subject, tenant, and role permissions. The Blob Store is reached through the evidence-owning service using short-lived scoped access; the orchestrator stores only opaque references and never raw documents.

## Cross-cutting runtime boundaries

- Java 21+ / Spring Boot 3.x services use Hexagonal Architecture and DDD aggregates. The orchestrator is the sole owner of journey progression; domain services remain authoritative for their decisions and records.
- React 18+ MFEs are independently built and versioned. The Shell pins compatible remote manifests, provides shared OIDC/session context, and degrades safely when a remote is unavailable.
- Kafka topics are domain- and version-scoped. The transactional outbox makes database state and event intent atomic; delivery is at least once, so consumers must deduplicate.
- OpenTelemetry trace context is propagated across HTTP and Kafka. Sensitive values are excluded from span names, attributes, baggage, and logs.
