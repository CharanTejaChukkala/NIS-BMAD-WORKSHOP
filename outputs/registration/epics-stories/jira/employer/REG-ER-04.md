# STORY REG-ER-04 — React | Employer document checklist, upload & block-on-incomplete

**Summary:** `React | REG-ER-04 | Employer document checklist, upload & block-on-incomplete`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The employer uploads required documents against an entity-type checklist; submission is blocked until mandatory documents are present.
*Layer / Team:* React (public portal); documents go to Mayan via Mule.
*Screen:* P-11 Documents.
*Checklist (by entity type):* business registration / certificate of incorporation; TIN certificate; one form of ID. (State-allowance employers: form + ID only — see REG-ER-10.)

*Interface (this story):*
- POST /registrations/{id}/documents (multipart) -> returns {docRef}; DELETE .../documents/{docRef}.
- Accepted formats PDF/JPG/PNG, max 5MB (exact limits TBC).

*Depends on:* REG-ER-UX1 (design); REG-ER-02 (entity type); REG-ER-07 (Mule API).

*Forms & documents (NIS):* implements the Records Section required-documents list for an employer — business registration OR certificate of incorporation / corporation documents; TIN certificate; one form of ID (ID card | valid passport | driver's licence | new Government ID). (Attached to Form R400F1 R1.)

*Acceptance Criteria:*
- Given the checklist, when a document is uploaded, then format/size are enforced with a per-file inline error on failure and the item status shows uploaded.
- Given a mandatory document is missing, then submit is disabled and the missing items are listed (block-on-incomplete).
- Given a state-allowance employer, then business registration is not required.

*States:* OK, FErr(file), Block, Off, SysErr.

*Technical Context:*
- Experience API: `POST /registrations/{id}/documents` (multipart, §2.1, PII "yes (doc)") returns `{docRef}`; `DELETE /registrations/{id}/documents/{docRef}` removes a draft doc; retrieval later via `GET /documents/{docRef}` (stream).
- Mule forwards to `sys-mayan POST /documents` (§2.2) — the only adapter to Mayan; the `docRef` returned here is the opaque reference later stored as `Verification_Item__c.MayanRef__c` (§3) once the Salesforce case is created (REG-ER-08).
- Document verification (officer marks verified) is a later flow (`sys-mayan PATCH /documents/{id}` verification flag + `Verification_Item__c.Status__c`=verified, §6 "Document verify") — out of scope here, but this story's upload is what populates the `MayanRef__c` pointer that flow updates.
- No `reg_employer` table stores document content/metadata; document metadata (`reg_document`) is mastered by the on-prem "core" component, separate from the employer cluster (§4 Mastering note).

*Coverage (traceability):* FR-07; document rules; touchpoint T-ER2.
*Blockers:* SOFT-02 (exact document size/retention limits TBC).
```
