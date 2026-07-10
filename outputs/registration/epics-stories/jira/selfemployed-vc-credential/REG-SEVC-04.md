# STORY REG-SEVC-04 — Salesforce/ODS | Digital NIS card / verifiable credential

**Summary:** `Salesforce | REG-SEVC-04 | Digital NIS card / verifiable credential`
**Issue Type:** Story · **Parent (Epic):** SE/VC/Credential · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Low

**Description:**
```
*Description:* Issue a digital NIS card / verifiable credential via portal/email, alongside or ahead of the physical Social Security Card (R400F6 R0).
*Layer / Team:* Salesforce + ODS/core.
*Acceptance Criteria:* on registration a digital credential is generated and delivered; content = holder name, NIS number, issuance date, issuer signature; format/legal weight per the decision.
*Technical Context:*
- Experience API read surface: `GET /credentials/{ref}` (Interface_Data_Design §2.1, screen D-05, PII) — the issued credential/number view.
- Data ownership per §4 mastering table: `reg_credential` is mastered in **core** (on-prem), alongside `reg_document` metadata — distinct from ODS's mdm tables (`reg_person`/`reg_identifier`/etc.) and never held in Salesforce (AD-20, no PII in Salesforce). Spine ER diagram: `reg_case ||--o| reg_credential : "issues"`.
- No column-level schema for `reg_credential` is defined yet beyond entity/ownership — this story's AC content list (holder name, NIS number, issuance date, issuer signature) is not yet backed by a field spec in Interface_Data_Design.
- **Explicitly deferred (OD-9, ARCHITECTURE-SPINE "Deferred" section):** digital-credential format and legal weight are undecided — do not invent a payload/signature scheme here; this aligns with the story's own BLK-05 blocker.
*Coverage (traceability):* FR-35 (digital credential).
*Blockers:* BLK-05 (credential format / legal weight undecided).
```
