# STORY REG-ER-09 — ODS | reg_employer schema + capture-time validation

**Summary:** `ODS | REG-ER-09 | reg_employer schema (fold ER_* tables) + capture-time validation`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Labels:** NISPHASE-1 · **Priority:** High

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

*Depends on:* Foundation — ODS provisioning; reference data.

*Acceptance Criteria:*
- Given the schema, then it holds the legacy ER_* fields field-for-field with UTF-8/extended lengths and a Trade Name field.
- Given a write, then format/range validation runs at capture; draft records are allowed (status=draft).
- All employer PII lives here, on-prem — never in Salesforce.

*Coverage (traceability):* FR-06 (Trade Name), FR-32/33 (governed/Unicode), data-quality-at-capture, PII residency (Guyana).
*Blockers:* exact per-field validation rules/lengths to confirm.
```
