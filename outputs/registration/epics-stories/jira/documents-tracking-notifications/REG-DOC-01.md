# STORY REG-DOC-01 — React | Document upload component + checklist (shared)

**Summary:** `React | REG-DOC-01 | Shared document-upload component + checklist`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* A reusable upload component with a required-document checklist, used by the employer and employee wizards.
*Layer / Team:* React (public portal); documents to Mayan via Mule.
*Interface:* POST /registrations/{id}/documents (multipart) -> {docRef}; DELETE .../documents/{docRef}.
*Depends on:* REG-DOC-UX1; Mule (REG-DOC-04).
*Acceptance Criteria:*
- Given a checklist, when a file is uploaded, then format/size (PDF/JPG/PNG <=5MB) are enforced with per-file inline errors and the item status updates (missing/uploaded).
- Given the component, then it is reused by employer (P-11) and employee (P-14) flows.
*States:* OK, FErr(file), SysErr, Off.
*Technical Context:*
- Experience API `POST /registrations/{id}/documents` (multipart upload) proxies to System API `sys-mayan POST /documents`, which returns the opaque reference the component stores as `docRef` (Interface_Data_Design.md §2.1/§2.2).
- `DELETE /registrations/{id}/documents/{docRef}` removes a draft document via the same sys-mayan adapter — no Salesforce call on delete.
- Checklist item status (missing/uploaded) mirrors `Verification_Item__c.Status__c` (missing|uploaded|verified, §3) — this component only ever moves missing->uploaded; "verified" is officer-set (REG-DOC-05/REG-07).
- Document bytes/PII never transit Salesforce (AD-20) — only the opaque `docRef`/`MayanRef__c` crosses tiers.
*Coverage (traceability):* FR-07 (checklist), required documents.
*Blockers:* SOFT-02 (exact size/retention limits TBD).
```
