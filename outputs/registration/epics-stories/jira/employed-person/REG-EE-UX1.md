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
*Technical Context:*
- Screens map 1:1 to Experience API ops (§2.1) the React build will call: P-13 -> `GET /metadata/forms/{type}` (type=employed) + `PATCH /registrations/{id}`; P-14 -> `POST /registrations/{id}/documents` / `GET /documents/{docRef}` / `DELETE .../documents/{docRef}`; P-15 -> `PATCH /registrations/{id}` (employer link, validated against `reg_employer`); P-16 -> `POST /registrations/{id}/submit`; P-17 -> `GET /cases/{caseId}/status`.
- P-13 field set to design against `reg_person` (REG-DE-13/14): surname/first_name/middle_name/previous_name/alias_name, sex, date_of_birth, mother_name/mother_maiden_name, place_of_birth_code/nationality_code, marital_status_code, occupation_code — alias/call-name (FR-34) is a distinct field from legal surname, and long/accented surnames (FR-33) must not truncate at the legacy 20-char width.
- Error/empty/offline states should assume the single canonical MuleSoft error envelope (all tiers return the same shape) and the accept-and-ack pattern (submission is durably accepted even through a transient Salesforce outage).
- PII renders only via the applicant's own authenticated session, never via Salesforce (AD-20) — relevant if any officer-facing variant of these screens is designed later.
*Coverage (traceability):* UX for FR-33/34/05; PII to ODS not Salesforce; touchpoint T-EE2.
*Blockers:* NIS brand (final visuals).
```
