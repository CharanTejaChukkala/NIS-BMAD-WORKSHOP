# STORY REG-FND-08 — ODS | One-number-per-person resolution

**Summary:** `ODS | REG-FND-08 | One-number-per-person resolution (status-change branch)`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Detect an existing person before minting so a change of type reuses the number.
*Layer / Team:* ODS / Data.
*Acceptance Criteria:*
- Given a registration for a person who already holds a NIS number, then the system detects it and branches to status-change (updates the existing record) — never minting a new number.
- Given a genuinely new person, then allocation proceeds normally.
*Technical Context:*
- **Endpoint:** `POST /duplicate-check` (`sys-ods`) — name+DOB / business-name+owner match, returns a **non-PII verdict** (FR-13, REG-EXP-062); reused here to detect an *existing* `reg_person`/`reg_employer` before allocation runs.
- **Branch:** on a match, update the existing row via `reg_person_change_name` (REG-DE-22, legacy `IP_CHANGE_NAME`) or `reg_person_transfer` (REG-DE-24, legacy `IP_TRANSFER`) rather than calling `POST /allocate` — no second `reg_identifier` row is created for that person.
- **Guard:** `reg_allocation_ledger`'s `case_id` UNIQUE constraint (REG-FND-07) is the backstop that still prevents a second mint if detection is bypassed.
- **Rule:** FR-12 — one NIS/Employer number per person for life.
*Coverage (traceability):* FR-12 (one number per person for life; status change not new number).
*Blockers:* none.
```
