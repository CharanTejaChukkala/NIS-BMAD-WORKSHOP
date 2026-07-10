# STORY REG-OFF-10 — Salesforce | Physical card production & dispatch tracking

**Summary:** `Salesforce | REG-OFF-10 | Physical Social Security Card (R400F6) production & dispatch tracking`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* The physical Social Security Card (Form R400F6 R0) still exists in Phase 1 (the digital credential is Phase 3, BLK-05). From the records: cards are issued to the EMPLOYER for distribution to employees (REG-PROC-8), and a Dispatch Clerk signs off dispatch (REG-ACT-12). This story tracks production + dispatch in the case workflow — the printing itself is an NIS physical process.
*Layer / Team:* Salesforce (workflow/tracking) + on-prem print feed.
*Forms & documents (NIS):* R400F6 R0 — Social Security Card; for employer-bulk registrations, cards are dispatched to the employer with the employee list showing allotted numbers (REG-PROC-8).
*Acceptance Criteria:*
- Given an issued NIS number, then a card-production item is created (a non-PII tracking record in Salesforce; the print feed with PII is produced on-prem from the ODS — same residency rule as documents).
- Given production, then a Dispatch Clerk role records dispatch (to the employer for employee cards, or to the applicant) with who/when — mirroring the legacy dispatch sign-off (audit, NFR-06).
- Given an employer-bulk registration, then cards dispatch to the employer together with the list of employees + allotted numbers (digital equivalent of the R400F5 copy).
- Given the applicant's tracking view, then "card dispatched" appears as a stage.
*Coverage (traceability):* REG-PROC-8 (card issuance flow), REG-ACT-12 (Dispatch Clerk), NFR-06, NFR-11 (print feed on-prem); card layout from NIS client docs.
*Blockers:* card layout/template from NIS client docs (may require the holder's SIGNATURE — if so, signature capture for remote/rural/offshore workers applies, REG-EXP-056 / assisted-digital REG-DOC-08); physical print process is NIS-operated.
```
