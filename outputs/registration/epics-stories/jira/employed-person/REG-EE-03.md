# STORY REG-EE-03 — React | Employee identity & documents

**Summary:** `React | REG-EE-03 | Employee identity & document capture (birth-cert = name proof)`
**Issue Type:** Story · **Parent (Epic):** Employed-Person Registration (J-EE) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Capture ID type and upload the birth certificate + photo ID against the checklist.
*Layer / Team:* React (public portal); documents to Mayan via Mule.
*Screen:* P-14 identity & documents.
*Forms & documents (NIS):* required documents (employed person) = birth certificate (NAME-verification document) + one ID (ID card | valid passport | driver's licence | new Government ID). Photo ID is identity-only.
*Depends on:* REG-EE-UX1; REG-EE-02; REG-EE-06 (Mule API).
*Acceptance Criteria:*
- Given P-14, when an ID type is selected and birth certificate + photo ID are uploaded, then the birth certificate is treated as name proof and photo ID as identity-only.
- Given uploads, then format/size validate (PDF/JPG/PNG <=5MB) with per-file errors; submit blocks until the checklist is complete.
*States:* OK, FErr(file), Block, Off.
*Technical Context:*
- Interface: `POST /registrations/{id}/documents` (upload -> sys-mayan `POST /documents`), `GET /documents/{docRef}` (stream), `DELETE /registrations/{id}/documents/{docRef}` — Experience API §2.1; `sys-mayan` System API: `POST /documents`, `GET /documents/{id}`, `PATCH /documents/{id}` (verification flag), `GET /documents/{id}/metadata`.
- Salesforce mirrors per-document status as `Verification_Item__c` (child of `Registration_Case__c`): `DocType__c`, `Status__c` (missing|uploaded|verified), `MayanRef__c` (opaque), `VerifiedBy__c`, `VerifiedAt__c` — content stays in Mayan, never in Salesforce (AD-2).
- Document metadata masters as `reg_document` (on-prem `core`), separate from `reg_person`; uploads carry no PII into Salesforce.
*Coverage (traceability):* FR-29 (evidence roles), required documents; touchpoint T-EE2.
*Blockers:* none.
```
