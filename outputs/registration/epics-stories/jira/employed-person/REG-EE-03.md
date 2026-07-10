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
*Coverage (traceability):* FR-29 (evidence roles), required documents; touchpoint T-EE2.
*Blockers:* none.
```
