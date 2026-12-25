# Achievements and evidence

[Home](README.md) · [Skills](SKILLS.md) · [Portfolio](PORTFOLIO.md)

This log distinguishes **source-reviewed artifacts**, **documented project outcomes** and **founder-reported milestones**. The December 25, 2026 review did not rerun application tests, verify external certificates, or independently assess production services.

## Documented engineering milestones

### The Ledger — IBM Bob modernization (September–October 2026)

The [modernization log on the integration branch](https://github.com/youngslim4985-sketch/The-Ledger-IBM-Bob/blob/integration/ledger-unified/docs/IBM_BOB_MODERNIZATION_LOG.md) attributes the baseline freeze, read-only AI-assisted assessment, human verification and PDF extraction work to Terrance.

The log records Ticket 1 implementation at commit `4b3b4b5` with local TypeScript and production build checks passing and four runtime cases passing: valid PDF, encrypted PDF rejection, oversize rejection and insufficient text validation. It explicitly leaves independent teammate verification pending. These are historical recorded results, not a fresh run or production release guarantee.

The [phase-one assessment](https://github.com/youngslim4985-sketch/The-Ledger-IBM-Bob/blob/integration/ledger-unified/docs/IBM_BOB_PHASE1_ASSESSMENT.md) is the associated audit artifact. The separate [honesty audit](https://github.com/youngslim4985-sketch/The-Ledger-IBM-Bob/blob/integration/ledger-unified/docs/BOB_SESSION_2026-10-06_HONESTY_AUDIT.md) credits another team member for distinct corrections and verification; those results are not represented as Terrance's individual achievements.

### Front-Desk-AI v2.1 — multi-tenant SaaS engineering

Source-reviewed artifacts include the [authentication middleware](https://github.com/youngslim4985-sketch/Front-Desk-AIv2.1/blob/main/server/auth.middleware.ts), [tenant transaction helper](https://github.com/youngslim4985-sketch/Front-Desk-AIv2.1/blob/main/server/db.ts), [knowledge service](https://github.com/youngslim4985-sketch/Front-Desk-AIv2.1/blob/main/server/knowledge.service.ts) and [billing route modules](https://github.com/youngslim4985-sketch/Front-Desk-AIv2.1/tree/main/server). These demonstrate work on an AI receptionist application with backend, database and billing concerns. The full deployed security gate and commercial readiness remain to be demonstrated.

### Developer governance and defensive security portfolio

The [Standard Kit application](https://github.com/youngslim4985-sketch/tf-standard-kit/blob/main/src/App.tsx) demonstrates development of reusable document and scaffolding workflows. Security learning and research are represented by the [Wazuh SOC Lab](https://github.com/youngslim4985-sketch/wazuh-soc-lab), [PPLGuard AI](https://github.com/youngslim4985-sketch/PPLGuard-AI-LSASS-Threat-Detection-Pipeline), [T-F SOC](https://github.com/youngslim4985-sketch/T-F-SOC) and [Aegis Recon](https://github.com/youngslim4985-sketch/Aegis-Recon). These are portfolio research and labs, not proof of a staffed production security operation.

## Founder-reported milestones (verification pending)

| Milestone | Reported scope | Evidence needed for stronger claim |
| --- | --- | --- |
| ADAP security assessment | Review of delegated agent authorization, concurrency-related finding and remediation testing | Authorized public contribution or sanitized report and test evidence; referenced short commit IDs could not be located in the upstream repository during review |
| Smart-contract bug bounty research | Repeated practice and vulnerability investigation | Public report IDs or authorized, redacted program evidence; no accepted finding, payout or credit asserted |
| McKinsey.org Forward | December 2026 coursework and structured problem-solving activity | Completion badge or official verification |
| IBM SkillsBuild ALM | Founder-reported course completion October 2026 | Official completion credential |
| Hack The Box Academy | HTTP fundamentals coursework and JavaScript deobfuscation study | Module completion/profile evidence |
| Company formation | Founder reports launching T&F Investments and Holdings LLC in December 2026 | Official entity record or formation documentation; no registration number or financial performance asserted |
| AMD hackathon work | Ledger repository README describes a hackathon edition | Submission record or published results; no placement or prize asserted |

## Evidence rules

For each future achievement record the date, scope, role (individual or teammate), artifact, commit or report, verification method, result and remaining limitations. Publish only evidence permitted by relevant maintainers and clients. Never replace a missing public source with a fabricated credential, award or metric.
