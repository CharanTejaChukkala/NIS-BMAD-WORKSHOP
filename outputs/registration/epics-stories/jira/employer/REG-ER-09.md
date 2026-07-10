# STORY REG-ER-09 — ODS | reg_employer schema + capture-time validation

**Summary:** `ODS | REG-ER-09 | reg_employer schema (fold ER_* tables) + capture-time validation`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The canonical employer data model in the on-prem PostgreSQL ODS, folding the 6 legacy ER_* tables, with capture-time validation. Holds all employer PII (on-prem, Guyana).
*Layer / Team:* ODS (PostgreSQL) / Data.

*Tables/columns (this story):*
- reg_employer(regno PK, name, trade_name, district_code, region_code, status)
- reg_employer_basic(regno FK, activity_type, industrial_code, sector_code, address_1..3, phone, fax, males_employed, females_employed, exp_mthly_income, date_of_registration, e_mail_address, entered_by, verified_by, ...)
- reg_employer_basic2(regno FK, ownership_code, previous_owner, date_of_acquisition, date_of_incorporation, ...)
- reg_employer_owner(regno FK, name, title, phone); reg_employer_tin(regno FK, tin); reg_employer_note(regno FK, date_note, note, initials)
- UTF-8, extended lengths; Trade Name first-class.
*Data-model note:* the ER_* fields above are the LEGACY NIMS schema — the migration SOURCE + data to preserve, NOT a prescribed target. The ODS canonical schema is a design deliverable that MAY normalize/improve structure, preserving the data + invariants.

*Depends on:* Foundation — ODS provisioning; reference data.

*Acceptance Criteria:*
- Given the schema, then it holds the legacy ER_* fields field-for-field with UTF-8/extended lengths and a Trade Name field.
- Given a write, then format/range validation runs at capture; draft records are allowed (status=draft).
- All employer PII lives here, on-prem — never in Salesforce.
- This story also OWNS the employer duplicate-match implementation (business-name + owner-name matching logic behind POST /duplicate-check) — REG-ER-07 only forwards; the matching runs here.

*Coverage (traceability):* FR-06 (Trade Name), FR-32/33 (governed/Unicode), NFR-05 (data-quality-at-capture), NFR-11 (PII residency).
*Blockers:* SOFT-03 (exact per-field validation rules/lengths); ODS schema is a design deliverable (may improve on legacy).
```
