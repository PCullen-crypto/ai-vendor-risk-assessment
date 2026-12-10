# Third-Party & AI Vendor Risk Review: Findings and Remediation Plan

**Organization:** Apex Construction & Operations (Simulated Governance Scope)  
**Target Scope:** `AI-Vendor-Risk-Register.csv` (8 vendors assessed)  
**Focus Areas:** AI autonomy and training boundaries, procurement/billing workflows, site data protection, and vendor continuity  

## 1. Key Risk Patterns Identified

### Critical Blockers (Hold Live Deployment Until Fixed)
* **Unchecked payout influence and data retention gaps (`VND-001`):** `PayFlow ClaimBot AI` (Score 20) touches invoice and claim workflows where errors or manipulated inputs can trigger wrong payments, while data training/retention terms are not locked down.
* **External email manipulation risk on vendor records (`VND-003`):** `InboxBridge Vendor Copilot` (Score 20) reads incoming supplier emails to assist with onboarding. External email text is untrusted and should never directly alter payment or vendor master details without independent verification.

### High-Priority Risks (Require Safeguards Before Full Rollout)
* **Confidential commercial bid exposure (`VND-005`):** `BidCompare Pro AI` (Score 12) handles sensitive subcontractor pricing. Allowing vendor model training on bid data risks exposing commercial rates, and automated quote summaries need human review.
* **Site media and retention sprawl (`VND-002`):** `SiteSnap Field Tracker` (Score 15) handles site photos and progress logs that can capture sensitive site details; indefinite retention increases exposure without clear value.
* **Subprocessor visibility and forecast over-reliance (`VND-007`):** `MetricPulse Project BI` (Score 12) relies on undisclosed downstream subprocessors and presents project forecasts that can mislead managers if uncertainty isn't clear.

### Medium & Low Risks (Routine Controls & Hygiene)
* **Site login access hygiene (`VND-004`):** `ShiftGrid Ops Planner` (Score 6) is straightforward operationally, but site-level logins still need enforced MFA and regular review.
* **Policy currency (`VND-006`):** `PolicyDesk HR & Safety Bot` (Score 6) carries low risk if kept synced with updated safety and HR policies.
* **Clean exit readiness (`VND-008`):** `VaultKeep Archive Store` (Score 3) has solid baseline security and simply needs clear export/offboarding terms at renewal.

## 2. Prioritized Action Plan
1. **Enforce human approval gates on money and vendor changes:** Keep AI agents in advisory/draft mode for payments and require out-of-band checks before updating vendor banking or contact details.
2. **Lock down data training and retention terms:** Require contractual opt-out from model training on internal/commercial data and set explicit retention limits.
3. **Tighten access and subprocessor transparency:** Require MFA on operational portals, collect subprocessor lists for analytics/cloud tools, and confirm clean data export terms before signing or renewing contracts.
