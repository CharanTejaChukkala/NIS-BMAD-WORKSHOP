# STORY REG-OFF-01 — Salesforce | Officer queue, routing & case-detail chrome

**Summary:** `Salesforce | REG-OFF-01 | Officer queue, routing & case-detail chrome (non-PII)`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The officer home, queue and case-detail chrome that hosts the PII panel.
*Layer / Team:* Salesforce.
*Screens:* O-01 home, O-02 queue, O-03 case detail.
*Depends on:* REG-OFF-UX1; Foundation (case model, territory/queues REG-FND-10).
*Acceptance Criteria:*
- Given the queue, then cases filter by territory/office/type/status with SLA-breach alerts; an empty queue shows an empty state.
- Given a case, then the detail shows non-PII status/timeline/approver and hosts the embedded PII panel (REG-OFF-02).
*States:* Load, Empty, OK, FErr(filter), SysErr.
*Technical Context:*
- Queue/detail chrome is Salesforce-native, non-PII only (AD-2/AD-20) — reads `Registration_Case__c` fields: `Status__c` (Draft|Submitted|InVerification|DuplicateFlagged|Approved|Registered|Rejected), `Office__c`/territory, `SLA_Due__c`, `Submitted_At__c`, `Approver__c`, `Channel__c`, `RegType__c`. No name/DOB/TIN/address field exists on this or any Salesforce object.
- Queue filtering and record visibility are driven by Territory + Queues modelling the 13 NIS offices (AD-7) — role/territory-driven routing and sharing rules, not per-office data stores.
- The case-detail screen (O-03) is the host shell for the embedded on-prem PII panel (REG-OFF-02); it must render the panel's own Load/OK/SysErr states without leaking PII into Salesforce logs, fields, or the SLA/status chrome itself.
*Coverage (traceability):* FR-25 (queue/status visibility); multi-office territory; touchpoint T-OFF1.
*Blockers:* none.
```
