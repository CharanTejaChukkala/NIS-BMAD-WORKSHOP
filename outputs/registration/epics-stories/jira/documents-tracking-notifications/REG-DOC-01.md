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
*Coverage (traceability):* FR-07 (checklist), required documents.
*Blockers:* SOFT-02 (exact size/retention limits TBD).
```
