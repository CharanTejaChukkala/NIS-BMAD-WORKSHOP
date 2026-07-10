# STORY REG-ER-06 — React | Employer review, consent, submit & confirmation

**Summary:** `React | REG-ER-06 | Employer review, consent, submit & confirmation`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The employer reviews a summary, accepts the Privacy Policy & Terms, and submits; a Salesforce Case is created and a confirmation with a reference is shown.
*Layer / Team:* React (public portal).
*Screens:* P-12 Review & submit, P-17 Confirmation.

*Interface (this story):*
- POST /registrations/{id}/submit -> creates/updates Salesforce Registration_Case__c (Channel=portal, RegType=employer, Status=Submitted, ODS_Ref) -> returns {caseRef, status}.
- If the backend is briefly unavailable the Experience API accepts-and-acknowledges (queues) so the submission is not lost.

*Depends on:* REG-ER-UX1 (design); REG-ER-02..05; REG-ER-07 (Mule API); REG-ER-08 (Salesforce case).

*Forms & documents (NIS):* submission of Form R400F1 R1; on approval the system generates Form **R400F2 R0** — "Notification of Registration of Employer" (carrying the Employer Registration Number), emailed to the employer.

*Acceptance Criteria:*
- Given the review screen, when anything mandatory is incomplete, then a form-level error summary blocks submit.
- Given a complete application, when the employer accepts Privacy/Terms (a consequential submit -> confirmation modal) and confirms, then a Registration Case is created referencing the ODS draft and P-17 shows the case reference and next steps.
- Given the backend is briefly unavailable, then the submission is durably accepted (queued) and not lost.

*States:* OK, Block, FErr, SysErr, Off(queued), Modal(confirm).
*Coverage (traceability):* FR-04; Privacy/Terms consent; touchpoint T-ER2.
*Blockers:* BLK-01 (Privacy Policy & Terms text — go-live; owned by GATE-GOLIVE / REG-QA-05).
```
