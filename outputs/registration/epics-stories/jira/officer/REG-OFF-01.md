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
*Coverage (traceability):* FR-25 (queue/status visibility); multi-office territory; touchpoint T-OFF1.
*Blockers:* none.
```
