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
*Coverage (traceability):* FR-12 (one number per person for life; status change not new number).
*Blockers:* none.
```
