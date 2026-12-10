# Third-Party and AI Vendor Governance Standard

**Organization:** Apex Construction & Operations (Simulated Governance Scope)  
**Owner:** Governance, Risk, and Compliance (GRC)  
**Review Cadence:** Pre-Onboarding & Annual (Semi-Annual for Critical/High Vendors)  

## 1. Purpose
This standard sets practical rules for evaluating, approving, and monitoring third-party software and AI vendors used by Apex Construction & Operations. The goal is to prevent data leaks, unauthorized financial or operational actions, and vendor lock-in before tools go live.

## 2. Core Governance Rules

* **Data Confidentiality & Model Training Boundaries:**
  * Internal operational records, commercial rates, subcontractor bids, and personal/employee details must not be used to train public or shared vendor AI models without explicit written approval and contractual protection.
  * Require clear data retention limits and secure deletion when a pilot ends or a contract closes.
* **Human-in-the-Loop for High-Impact Actions:**
  * AI tools may assist with drafting, summarizing, or flagging anomalies, but humans must approve high-impact decisions—especially payment approvals, vendor bank/contact updates, contract awards, and access changes.
  * Treat external messages (such as supplier emails or attachments) as untrusted inputs that cannot override approval rules.
* **Access, Integrations, and Subprocessors:**
  * Limit vendor and API permissions to only the data and systems required for the specific workflow.
  * Require multi-factor authentication (MFA) and named accounts for human users accessing vendor portals.
  * Require vendors to disclose key subprocessors and notify Apex Construction & Operations before material changes.
* **Operational Continuity & Exit Rights:**
  * Every critical or high-risk vendor must support clean data export in standard formats and define clear transition timelines if the relationship ends.

## 3. Approval Gates
* **Critical Risk (Score 20–25):** Do not deploy into live operations until blocking gaps are closed and signed off by Risk/GRC and the business owner.
* **High Risk (Score 12–19):** Requires documented compensating controls, a named internal owner, and a tracked remediation deadline before full rollout.
* **Medium / Low Risk (Score 1–11):** Approved with standard operational oversight and periodic review.
