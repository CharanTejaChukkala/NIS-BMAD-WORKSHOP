# STORY REG-VI-04 — Salesforce | SLA targets & escalation

**Summary:** `Salesforce | REG-VI-04 | SLA targets & escalation on breach`
**Issue Type:** Story · **Parent (Epic):** Verify & Instrument · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Configurable SLA turnaround targets with escalation on breach.
*Layer / Team:* Salesforce.
*Acceptance Criteria:* a case exceeding its stage SLA escalates/flags; targets are configurable.
*Technical Context:*
- Fields on `Registration_Case__c` (Interface_Data_Design.md §3, all non-PII): `SLA_Due__c`, `Submitted_At__c`, `Status__c` (Draft|Submitted|InVerification|DuplicateFlagged|Approved|Registered|Rejected) — the case-stage clock and escalation trigger.
- Routing/escalation target is Queues + Territory per the 13 offices (AD-7, ARCHITECTURE-SPINE.md); no physical file transfer between offices — escalation is a Salesforce Flow/time-based workflow entirely within the process tier, no MuleSoft/System-API call needed since it operates only on non-PII case metadata (consistent with AD-17/AD-20).
- SLA duration values are a deferred/config item — "SLA durations (FR-26) — configuration/policy values, set with NIS" (ARCHITECTURE-SPINE.md Deferred); targets must remain configurable rather than hardcoded.
*Coverage (traceability):* FR-26.
*Blockers:* SLA durations TBD with NIS.
```
