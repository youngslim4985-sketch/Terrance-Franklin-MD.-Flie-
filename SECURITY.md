# Security policy and engineering baseline

[Home](README.md) · [Architecture](ARCHITECTURE.md) · [Portfolio](PORTFOLIO.md)

## Scope

This repository is a documentation hub. The following baseline is a **proposed engineering standard** for T&F projects, not a certification that every product complies. Follow each project's own security policy and operating instructions when applicable.

## Minimum controls

| Domain | Required baseline before customer-facing release |
| --- | --- |
| Identity and authorization | Authenticate requests; validate authorization server-side; default-deny; test missing, invalid and inappropriate credentials. |
| Tenant isolation | Use nonprivileged application roles, enforce tenant ownership in database/API layers, and test cross-tenant reads and writes plus same-tenant controls. |
| Secrets and configuration | Keep credentials server-side, out of source/build output/logs; separate development and production; verify rotation and redeployment after exposure. |
| Transport and storage | Verify TLS certificates for connections; minimize sensitive data; define retention, deletion and backup access. |
| Billing and automation | Verify webhook authenticity, handle duplicate/out-of-order events, use idempotent actions and enforce subscription/entitlement rules. |
| AI safety | Limit model context to authorized data, validate output, defend against instruction injection, label demo/fallback responses and require approval for consequential actions. |
| Supply chain | Review dependencies, lock versions, scan for exposed secrets, run tests and review deployment artifacts. |
| Observability | Use redacted structured logs and correlation IDs; define alerts, escalation, monitoring and audit retention. |
| Recovery | Test restores, rollback procedures, incident response and service shutdown controls before adding customers. |

## Release security gate

- [ ] Review current source, configurations and dependency inventory.
- [ ] Confirm no privileged credentials are exposed in generated browser artifacts.
- [ ] Validate authorized and unauthorized requests against a target-like environment.
- [ ] Test pairwise tenant isolation for reads, inserts, updates, deletes and relationships.
- [ ] Test subscription lifecycle and workflow retry/idempotency behavior.
- [ ] Prove documented failure states and human escalation work.
- [ ] Verify monitoring, backups, restore and rollback.
- [ ] Complete privacy, terms and customer communication requirements appropriate to the product.
- [ ] Record test environment, commit, date, result and reviewer; resolve or explicitly accept residual risk.

A checkbox can only be marked complete on current evidence. A failed or unknown critical gate blocks the production release decision.

### Front-Desk-AI evidence boundary

Source review confirms API-key hashing, tenant context helper and subscription-check code exists. The repository [RLS script](https://github.com/youngslim4985-sketch/Front-Desk-AIv2.1/blob/main/db/test_rls.sql) itself states execution is required before marking the security gate passed. This documentation does not attest to production database configuration, full route enforcement, key rotation, billing lifecycle or incident closure.

### Research and disclosure

Security assessments, smart-contract research, reconnaissance and stress tests must be performed only within owned systems or explicit authorization and program scope. Do not use production customer data for experiments. Respect disclosure timelines and program rules. Report suspected vulnerabilities privately through an enabled project security advisory or a private contact agreed with its maintainer; use a public issue only for non-sensitive documentation defects. Do not post secrets, customer data, unpatched reproduction details or confidential reports publicly.

For a report include affected component/version, impact, authorization scope, reproducibility, remediation proposal and verification limits. For third-party projects, follow the maintainer's disclosure process.

## Incident response

1. Triage and confirm using authorized evidence.
2. Contain exposure, disable unsafe operations and preserve relevant logs.
3. Rotate affected credentials where appropriate; assess the impact of rotation separately from containment.
4. Fix root cause, test the fix and deploy through an approved change.
5. Verify containment in the deployed environment, assess notification obligations and document lessons.

This document does not replace legal or regulatory review or a product-specific security assessment.
