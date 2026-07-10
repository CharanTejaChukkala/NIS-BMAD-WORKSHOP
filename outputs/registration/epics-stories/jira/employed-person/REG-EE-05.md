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
*Technical Context:*
- Interface: `POST /registrations/{id}/submit` -> Salesforce `Registration_Case__c` (`RegType__c`=employed, `Channel__c`=portal, `Status__c` Draft->Submitted) — Experience API §2.1; `GET /cases/{caseId}/status` drives P-17 confirmation/status polling.
- NIS-number issuance (post sign-off, saga AD-4/AD-14): `sys-ods POST /allocate` (idempotent on `case_id` UNIQUE, `FOR NO KEY UPDATE` counter, check-digit + A/B prefix — exact `CHK_FOR_UPDATE` fidelity per REG-BR-4) writes `reg_identifier` + `reg_allocation_ledger` (`case_id` UNIQUE, `state`=PENDING_ACK); Salesforce then calls `POST /allocate/{case_id}:ack` to advance the ledger to `ISSUED`.
- The NIS number is never returned to/stored in Salesforce (`NIS_Number__c` NOT stored, AD-20) — the Case only flips `Status__c` to Registered; the employee views the number via `GET /credentials/{ref}` (PII path).
- Existing-person branch (no new number) is the status-change path on `reg_person` (see REG-EE-08/REG-FND-08) rather than a second allocation.
*Coverage (traceability):* FR-10, FR-12; touchpoint T-EE2/T-EE4. Spans Officer epic (sign-off→mint), E2E-tested in the Quality epic.
*Blockers:* none.
```
