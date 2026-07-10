# STORY REG-EE-05 — React | Employee review, submit & NIS number

**Summary:** `React | REG-EE-05 | Employee review, submit & NIS-number confirmation`
**Issue Type:** Story · **Parent (Epic):** Employed-Person Registration (J-EE) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Review, submit, create the case; show the NIS number after officer sign-off.
*Layer / Team:* React (public portal).
*Screens:* P-16 review & submit, P-17 confirmation.
*Interface:* POST /registrations/{id}/submit -> Salesforce Registration_Case__c (RegType=employed). NIS number issued later on sign-off (Officer epic).
*Depends on:* REG-EE-UX1; REG-EE-02..04; REG-EE-06 (Mule API); REG-EE-07 (Salesforce case).
*Acceptance Criteria:*
- Given P-16, when the employee submits, then a case is created; if they are an existing person it branches to status-change (not a new number).
- Given officer sign-off, then the lifetime NIS number is issued and the employee + employer are notified.
- Incomplete submit is blocked via an error summary; offline submission is queued; consequential submit uses a confirmation modal.
*States:* OK, Block, FErr, SysErr, Off, Dup, Modal.
*Coverage (traceability):* FR-10, FR-12; touchpoint T-EE2/T-EE4. Spans Officer epic (sign-off→mint), E2E-tested in the Quality epic.
*Blockers:* none.
```
