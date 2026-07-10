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
- **Duplicate-match index — CONFIRMED matches client's design (TDD Part 6 §8.8, REG-FR-015/016):** person match key is lower(surname) + date_of_birth + lower(mother_name); employer match key is lower(business_name) + lower(owner_name). Our own duplicate-check design already aligns with this — no change needed, cited here as validation.
- **Legacy number-type resolution (client-confirmed model, TDD Part 6 §8.4.8/8.4.9/8.6.4, still open on prefix/merge edge cases per GAP-REG-003):** six legacy number types — `PERMANENT`, `INVALID`, `SUSPENSE`, `GLOBAL_TRANSFER`, `VOLUNTARY`, `ELECTRONIC_ERROR`. Only `PERMANENT` numbers populate the live person record directly; the other five are held in a legacy-number-map (keyed by the legacy identifier, e.g. `ERN+DOB` for `SUSPENSE`) and resolved to a permanent number via a merge operation (client's `global_transfer()`) — a single transaction that repoints contribution history and marks the old record `MERGED`, rolling back fully on any failure (no partial merge). Model this as `reg_person_transfer`/a `reg_legacy_number_map` rather than assuming a Global Transfer is always person-to-person — some are "legacy identifier → newly-confirmed permanent number" with no prior `reg_person` row at all.
- **Guard:** `reg_allocation_ledger`'s `case_id` UNIQUE constraint (REG-FND-07) is the backstop that still prevents a second mint if detection is bypassed.
- **Rule:** FR-12 — one NIS/Employer number per person for life.
*Coverage (traceability):* FR-12 (one number per person for life; status change not new number); OD-8 (legacy number quality).
*Blockers:* GAP-REG-003 (client-side, legacy number-type prefix/merge edge-case write-up, owner NIS IT) — shared with REG-FND-06.
```
