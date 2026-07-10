# STORY REG-EE-02 — React | Employee personal details (Unicode + alias) + validation

**Summary:** `React | REG-EE-02 | Employee personal details capture (Unicode + alias) with validation`
**Issue Type:** Story · **Parent (Epic):** Employed-Person Registration (J-EE) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Capture personal details with correct name rendering and inline validation; autosave to the ODS.
*Layer / Team:* React (public portal).
*Screen:* P-13 personal details.
*Fields (map to ODS reg_person):* surname, first name, middle name, previous name, alias/call-name, sex, date of birth, mother's name & maiden name, place & country of birth, marital status, occupation.
*Forms & documents (NIS):* part of Form R400F4 R0 (employee registration).
*Depends on:* REG-EE-UX1 (design); REG-EE-01 (account); REG-EE-06 (Mule API); REG-EE-08 (ODS).
*Acceptance Criteria:*
- Given P-13, when the fields are entered, then they validate inline; marital status/occupation/country come from reference lists.
- Given a >20-char accented surname, then it is stored and displayed without truncation.
- Given valid input, then the draft autosaves to the ODS; offline is queued.
*States:* Load, OK, FErr, SysErr, Off, Block.
*Coverage (traceability):* FR-33 (Unicode/length), FR-34 (alias), FR-05 (validation); touchpoint T-EE2.
*Blockers:* SOFT-03 (exact field validation rules to confirm).
```
