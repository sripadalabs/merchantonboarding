# Merchant Onboarding Platform Architecture

This directory is the architecture source of truth for the Merchant Onboarding Platform. It is organized around independently owned, deployable **vertical slices** rather than technical layers: each slice owns a coherent business capability, its APIs and events, persistence, runtime, operational controls, and user experience. A slice is a self-contained system at the team boundary, while participating in the shared onboarding journey through versioned contracts and the orchestrator.

## Architecture review sign-off

Each slice progresses through Draft, In Review, and Approved. Approval records an explicit architecture decision, accountable reviewers, date, and any conditions; a checked status is not implied by the presence of documentation.

| Slice | Draft | In Review | Approved |
|---|---:|---:|---:|
| 00 — Onboarding Orchestrator | ☒ | ☐ | ☐ |
| 01 — Merchant Intake | ☒ | ☐ | ☐ |
| 02 — KYB/KYC Compliance | ☒ | ☐ | ☐ |
| 03 — Underwriting & Risk | ☒ | ☐ | ☐ |
| 04 — MID Provisioning | ☒ | ☐ | ☐ |
| 05 — Settlement & Terminals | ☒ | ☐ | ☐ |

**ARB sign-off record:** No slice is approved until the ARB records its decision, decision date, approvers, and follow-up conditions in the applicable `SPEC.md`. Reviewers verify the global standards, data ownership, security and PCI scope, API/event compatibility, failure recovery, observability, and NFR evidence.

## Coding agent execution guide

For each implementation task, load **every file in `architecture/00-global/`** and the three files (`SPEC.md`, `openapi.yaml`, `asyncapi.yaml`) from **exactly one** target directory under `architecture/slices/<name>/`. The global documents define cross-platform invariants; the selected slice documents define the bounded context, owned data, interfaces, security classification, and runtime guardrails. Do not load all slices as implementation authority or change another slice's contract as a side effect. Cross-slice changes require explicit coordination and corresponding contract/version updates.

Before coding, identify the aggregate and owning slice, the triggering command/event, idempotency boundary, failure and retry behavior, and relevant PCI/PII classification. Preserve OpenAPI and AsyncAPI compatibility, add/update focused tests, and update the selected slice's specification and contracts when behavior changes. For changes to shared journey semantics, topic conventions, common security controls, or platform-wide SLOs, update the relevant global document and obtain ARB review. Never place PAN, SAD, credentials, or unrestricted provider payloads in application logs, Kafka, or the orchestrator database.

## Document map

- [`00-global/`](00-global/) — system context, orchestration policy, event catalog, and mandatory standards.
- [`slices/00-onboarding-orchestrator/`](slices/00-onboarding-orchestrator/) — journey state, command/event coordination, and saga persistence.
- [`slices/01-merchant-intake/`](slices/01-merchant-intake/) — application capture and submission.
- [`slices/02-kyb-kyc-compliance/`](slices/02-kyb-kyc-compliance/) — business and identity verification.
- [`slices/03-underwriting-risk/`](slices/03-underwriting-risk/) — decisioning and risk review.
- [`slices/04-mid-provisioning/`](slices/04-mid-provisioning/) — acquirer merchant identifier provisioning.
- [`slices/05-settlement-and-terminals/`](slices/05-settlement-and-terminals/) — settlement bank validation and terminal requests.
