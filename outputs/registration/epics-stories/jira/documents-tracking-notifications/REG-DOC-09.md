# STORY REG-DOC-09 — Mule | Notification & certificate generation service (on-prem, PII-safe)

**Summary:** `Mule | REG-DOC-09 | Notification & certificate generation (R400F2/R400F2A/VC notices) — on-prem, PII-safe`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The service that actually GENERATES the official letters/certificates on approval — until now asserted in acceptance criteria (REG-OFF-07, REG-ER-06) but built by nobody. Because these documents contain PII (name, address, the issued number), generation MUST run on-prem (never in Salesforce) and outputs are stored in Mayan.
*Layer / Team:* MuleSoft / on-prem service (+ templates).
*Documents generated (NIS, from records):*
- R400F2 R0 — Notification of Registration of Employer (carries the Employer Registration Number).
- R400F2A R0 / R400F2A-1 R0 — Self-Employed notification + letter (Phase 3).
- R400F5 VC R0 / R400F6 VC R0 — VC Notice of Issue / Disallowance (Phase 3, GM-signed).
- Rejection / request-more-info letters.
*Rules:* every printed/printable form carries the ISO document-control number + revision date (NIS ISO 9001 practice, NFR-09); GM signature on certificates is subject to BLK-02 (digital-signature legal standing) — template carries a signature block either way.
*Interface:* triggered by Salesforce on state transitions via a non-PII call (caseRef + template id); the generator pulls PII from the ODS on-prem, renders the PDF, stores it in Mayan (opaque ref back to Salesforce), and hands off to sys-notify for e-mail dispatch.
*Depends on:* REG-FND-09 (Mule scaffolding); REG-DOC-04 (Mayan + notify); ODS (data).
*Acceptance Criteria:*
- Given an approved employer case, when the case flips to Registered, then an R400F2-equivalent notification PDF is generated on-prem with the correct data (name, Trade Name, Employer Number), stored in Mayan, and dispatched via notify; Salesforce receives only the opaque document ref.
- Given any generated document, then it carries the ISO document-control number + revision date.
- Given generation failure, then the case remains Registered and generation is retried (alert per REG-OPS-03); the applicant is never blocked from their number by a letter failure.
- No PII transits Salesforce during generation (residency test REG-QA-01 applies).
*Technical Context:*
- Triggered by Salesforce on `Registration_Case__c.Status__c` (Interface_Data_Design.md §3) flipping to `Registered`, via a non-PII call (caseRef + template id) — no PII crosses into Salesforce to fire generation.
- The generator pulls PII on-prem via `sys-ods` person/employer reads (`GET /persons/{id}` / employer equivalent, §2.2, AD-3), renders the PDF, then stores it via `sys-mayan POST /documents` (§2.2); only the resulting opaque document reference is handed back to Salesforce (AD-20) — never the PII payload.
- E-mail dispatch is handed off to `sys-notify POST /notify` (§2.2, BM-10, AD-12 — consume the shared service, never rebuild).
- This is distinct from `Verification_Item__c` (§3), which tracks applicant-uploaded verification documents (REG-DOC-01/04/05) — R400F2/F2A/F5/F6 are NIS-issued outbound certificates/notices with their own Mayan refs, not verification items.
*Coverage (traceability):* NFR-09, NFR-11, AD-20; realizes the "R400F2 prepared → checked → issued" steps of the legacy flow (REG-PROC-6).
*Blockers:* BLK-02 (GM signature form on certificates).
```
