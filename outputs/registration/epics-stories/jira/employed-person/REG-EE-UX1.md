# STORY REG-EE-UX1 — UX | Employed-person registration wizard — screen & state design

**Summary:** `UX | REG-EE-UX1 | Employed-person registration wizard — screen, interaction & state design`
**Issue Type:** Story · **Parent (Epic):** Employed-Person Registration (J-EE) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Design the employed-person wizard screens, all states and interaction — the contract the React build implements.
*Layer / Team:* UX / Design.
*Screens:* P-13 personal details, P-14 identity & documents, P-15 employer link, P-16 review & submit, P-17 confirmation.
*Forms & documents (NIS):* digital equivalent of Form R400F4 R0; document checklist = birth certificate (name proof) + one ID.
*Acceptance Criteria:*
- Layout, fields and every applicable state (Load, OK, FErr [inline + error-summary], SysErr, Off, Block, Dup, Modal) designed for each screen — not only the happy path.
- Accented/hyphenated name rendering and the alias/call-name field designed (FR-33/34).
- Validation uses inline markers + error summary (no popup for field validation); WCAG 2.1 AA.
*States (designed):* Load, OK, FErr, SysErr, Off, Block, Dup, Modal.
*Coverage (traceability):* UX for FR-33/34/05; PII to ODS not Salesforce; touchpoint T-EE2.
*Blockers:* NIS brand (final visuals).
```
