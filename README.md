# ai-vendor-risk-assessment

Third-party and AI vendor risk assessment simulating a procurement and GRC governance review across 8 external software and AI tools for **Apex Construction & Operations** (a fictional organization modeled on real construction, site administration, and procurement workflows).

The assessment focuses on practical operational and AI risks—training internal or client data on third-party models, autonomous actions without human approval, external email prompt injection risks, unencrypted or over-broad API access, weak subprocessor transparency, and missing exit/continuity terms.

## Repository Contents

* `AI-Vendor-Risk-Register.csv` — 8-vendor risk assessment table covering vendor type, department/workflow, data and AI usage, risk score (1–25), tier rating, key gaps, and remediation actions.
* `AI-Vendor-Governance-Standard.md` — Baseline vendor onboarding and ongoing governance rules covering data protection, AI model training and human-in-the-loop controls, access/integration hygiene, and contract/exit requirements.
* `Vendor-Risk-Review-and-Remediation-Report.md` — Summary of assessment results, high-priority blockers before go-live or contract renewal, and practical remediation steps.

## Risk Scoring & Tiering Method

Each vendor was scored on a simple 5x5 operational risk scale (**Likelihood 1–5 x Impact 1–5 = Risk Score 1–25**):

* **Critical (20–25):** Block onboarding or renewal until mandatory controls are in place.
* **High (12–19):** Conditional approval only with strict technical, process, or contract safeguards and short remediation deadlines.
* **Medium (6–11):** Acceptable with standard monitoring and scheduled review.
* **Low (1–5):** Routine oversight within normal governance cadence.

## Summary of Assessment Results

* **Total Vendors Assessed:** 8 (5 AI-Enabled / Agentic Tools, 3 Standard Operational Software Vendors)
* **Critical Risk (Score 20–25):** 2 (`VND-001` Automated Invoice & Claims Agent, `VND-003` Supplier Email Intake & Onboarding Copilot)
* **High Risk (Score 12–19):** 3 (`VND-002` Field Site Progress & Photo Logger, `VND-005` Subcontractor Bid & Rate Comparator AI, `VND-007` Project Cost & Schedule Analytics Suite)
* **Medium Risk (Score 6–11):** 2 (`VND-004` Site Shift & Equipment Roster App, `VND-006` HR & Safety Policy Q&A Assistant)
* **Low Risk (Score 1–5):** 1 (`VND-008` Standard Document Archival & Version Vault)
