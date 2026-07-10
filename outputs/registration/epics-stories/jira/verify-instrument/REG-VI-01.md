# STORY REG-VI-01 — Salesforce | Digital document verification (evidence-scored)

**Summary:** `Salesforce | REG-VI-01 | Digital document verification (evidence-scored, replaces manual)`
**Issue Type:** Story · **Parent (Epic):** Verify & Instrument · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Replace baseline manual sighting with a scored digital-evidence check (GPG45-style).
*Layer / Team:* Salesforce (+ verification service via Mule).
*Acceptance Criteria:* documents are scored/flagged against a defined evidence standard; birth certificate = name proof, photo ID = identity; audit retained.
*Technical Context:*
- Endpoints (`sys-mayan` System API, Interface_Data_Design.md §2.2): `POST /documents`, `GET /documents/{id}`, `PATCH /documents/{id}` (verification flag), `GET /documents/{id}/metadata`.
- Experience API surface (§2.1): `POST /registrations/{id}/documents` (upload, P-11/P-14), `GET /documents/{docRef}` (retrieve/stream, P-11/D-03), `DELETE /registrations/{id}/documents/{docRef}`.
- Salesforce child object `Verification_Item__c` (§3, non-PII): `DocType__c`, `Status__c` (missing|uploaded|verified), `MayanRef__c` (opaque pointer), `VerifiedBy__c`, `VerifiedAt__c` — document content/evidence stays in Mayan, never on the Salesforce record.
- Sequence (§6): "Document verify: panel upload → `sys-mayan`; officer verify → `Verification_Item__c.Status=verified` + `sys-mayan PATCH` flag (REG-07)." The evidence score/standard itself must be computed against the document in Mayan (on-prem); only the resulting status/flag crosses to Salesforce (AD-20 — PII/document content never rendered through Salesforce).
*Coverage (traceability):* FR-28, NFR-06.
*Blockers:* evidence standard TBD.
```
