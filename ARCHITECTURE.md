# Architecture | T&F Operating System v2.0

[Home](README.md) · [Portfolio](PORTFOLIO.md) · [Security](SECURITY.md)

## Scope and boundaries

The T&F Operating System is a conceptual engineering and governance framework. Its six layers classify independent repositories and guide future integration. Shared deployment, shared identity, shared databases and cross-product messaging are design possibilities, not verified existing infrastructure.

## Logical portfolio architecture

```mermaid
flowchart TD
    G["T&F Investments and Holdings LLC"] --> O["Operating System: engineering governance"]
    O --> A["AI Core"]
    O --> I["Infrastructure"]
    O --> S["Security / Ledger"]
    O --> W["Orchestration"]
    O --> K["Knowledge"]
    O --> R["Experimentation"]
    A --> F["Front-Desk-AI / The Ledger / PropOS"]
    I --> T["Deployment / Standard Kit"]
    S --> C["PPLGuard / T-F SOC / Wazuh / Aegis"]
    W --> B["T&F Automate / business workflows"]
    K --> D["Document intelligence / documentation"]
    R --> E["Entity resolution / future products"]
```

Arrows denote classification, not demonstrated network or data connections.

## Layer responsibilities

| Layer | Contract | Examples |
| --- | --- | --- |
| AI Core | Accept bounded inputs; return validated outputs with provenance and uncertainty | Model-assisted analysis, customer assistance |
| Infrastructure | Maintain environment separation, configuration, deployability and recovery | Node/Express services, PostgreSQL, Vercel, build tooling |
| Security / Ledger | Enforce identity, authorization, isolation and auditable decisions | Tenant-scoped APIs, SOC labs, security controls |
| Orchestration | Validate workflow inputs; authorize actions; handle retries safely | Appointments, billing webhooks, business automation |
| Knowledge | Maintain document ownership, retrieval boundaries and versioned specifications | Contract PDFs, knowledge chunks, Markdown suite |
| Experimentation | Isolate lab workloads, record hypotheses and measured outcomes | Entity resolution, database research, future ventures |

## Reference flow: AI-assisted SaaS

```mermaid
flowchart LR
    U["User / client"] --> API["Application API"]
    API --> AUTH["Authentication and authorization"]
    AUTH --> W["Tenant-scoped workflow"]
    W --> DB["Tenant data"]
    W --> RET["Approved retrieval"]
    RET --> M["AI model"]
    M --> V["Validate / review"]
    V --> OUT["Response or authorized action"]
    W -. "events" .-> LOG["Audit and monitoring"]
    V -. "events" .-> LOG
```

This is a **target reference pattern**. Each product must document its actual implementation and any divergence.

### Source-reviewed example: Front-Desk-AI

- [Package manifest](https://github.com/youngslim4985-sketch/Front-Desk-AIv2.1/blob/main/package.json): React/Vite, Express, PostgreSQL client, Gemini and Stripe dependencies.
- [Authentication middleware](https://github.com/youngslim4985-sketch/Front-Desk-AIv2.1/blob/main/server/auth.middleware.ts): SHA-256 API-key lookup and an active/trialing subscription check.
- [Database helper](https://github.com/youngslim4985-sketch/Front-Desk-AIv2.1/blob/main/server/db.ts): transaction-local tenant context with rollback and connection release.
- [Knowledge service](https://github.com/youngslim4985-sketch/Front-Desk-AIv2.1/blob/main/server/knowledge.service.ts): tenant-scoped document retrieval with keyword scoring. Do not infer that every deployed retrieval path uses embeddings.
- [RLS test script](https://github.com/youngslim4985-sketch/Front-Desk-AIv2.1/blob/main/db/test_rls.sql): authored validation artifact; it explicitly requires execution against the target environment before marking the gate passed.

Source inspection demonstrates design and code, not route coverage, runtime configuration or operational security.

## Integration contracts (proposed)

- APIs: documented schemas, versioning, stable IDs, validation and explicit status/error semantics.
- Identity: authenticate at the boundary; derive tenant context from trusted server-side identity rather than untrusted request fields.
- Events: correlation IDs, durable processing and idempotency keys when retries are possible; no cross-product event bus assumed today.
- AI: approved context, bounded output, explicit model or demo status, rejection of invalid output and review for sensitive actions.
- Data: minimize access and retention, isolate tenants and document migrations, backups and deletion.
- Operations: logs, metrics, traces where appropriate; redact secrets and sensitive customer content.

## Lifecycle and decisions

For each module maintain an owner, scope, data classification, dependency list, threat model, test commands, release gates, runbook and rollback path. Record significant architecture decisions as dated ADRs, including alternatives, rationale and consequences. Before integration, confirm the interface contract, failure behavior and access permissions in a disposable environment.

See [SECURITY.md](SECURITY.md) for minimum controls and [ROADMAP.md](ROADMAP.md) for sequencing.
