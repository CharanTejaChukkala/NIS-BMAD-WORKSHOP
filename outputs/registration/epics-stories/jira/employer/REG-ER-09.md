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

*Technical Context:*
- Full legacy-to-ODS column mapping this schema must preserve (Interface_Data_Design.md §4 + `inputs/registration/01_asis.md` REG-DE-25..30):
  - `reg_employer` <- `ER_MASTER` (REG-DE-25): `regno` NUM picture ^^^^^^ PK [ODS-allocated, AD-4] <- `REGNO*`; `name` CHAR X(40) <- `NAME*`; `trade_name` CHAR X(40) <- `TRADE_NAME*`; `district_code` CHAR X(3) <- `DISTRICT_CODE`; `status` CHAR X(1) <- `STATUS`; `region_code` CHAR X(2) <- `REGION_CODE`.
  - `reg_employer_basic` <- `ER_BASIC` (REG-DE-26, 38 fields): `phone`/`fax` NUM picture ^^^^^^^; `location_1/2` CHAR X(25); `office` CHAR X(3); `activity_type` CHAR X(50); `industrial_code` CHAR X(4); `address_1/2/3` CHAR X(25); `sector_code` CHAR X(2); `males_employed`/`females_employed` NUM picture ^^^^; `arrears`/`legal_action` CHAR X(1); `exp_mthly_income` NUM scale 2,0 dec 2, picture ^^,^^^,^^^.^^; `date_of_registration`/`date_wages_first_paid`/`date_of_closure`/`date_of_application`/`date_of_issue`/`date_of_re_registration`/`date_of_entry`/`date_of_modification`/`date_of_verification` DATE DD-MMM-YYYY; `entered_by`/`modified_by`/`verified_by` CHAR X(4); `verify_status` CHAR X(1); `return_mthly`/`return_qtly`/`return_wkly` CHAR X(1); `e_mail_address` CHAR X(40).
  - `reg_employer_basic2` <- `ER_BASIC2` (REG-DE-27, 10 fields): `ownership_code` CHAR X(1); `previous_owner` CHAR X(40); `address_1/2` CHAR X(25); `date_of_acquisition`/`date_of_incorporation` DATE DD-MMM-YYYY; `computer_payroll` CHAR X(1); `make_model` CHAR X(30); `disk_tape` CHAR X(30).
  - `reg_employer_owner` <- `ER_OWNER` (REG-DE-28, 4 fields): `name` CHAR X(40); `title` CHAR X(20); `phone` NUM picture ^^^^^^^.
  - `reg_employer_tin` <- `ER_TIN` (REG-DE-29, 2 fields): `tin` CHAR X(9).
  - `reg_employer_note` <- `ER_NOTES` (REG-DE-30, 4 fields): `date_note` DATE DD-MMM-YYYY; `note` CHAR X(60); `initials` CHAR X(4).
- `regno` is minted exclusively via `sys-ods POST /allocate {case_id}` (§2.2), idempotent on `case_id` via the UNIQUE constraint in `reg_allocation_ledger` (AD-4/AD-14) — this schema never assigns `regno` itself at insert time; draft rows are created without one (`status`=draft) until sign-off.
- The duplicate-match logic this story owns backs `sys-ods POST /duplicate-check {businessName, ownerName} -> {verdict, candidateRef?}` (§2.2, REG-EXP-062) — matches on `reg_employer.name`/`trade_name` + `reg_employer_owner.name`, returns only a non-PII verdict to callers (AD-20).

*Coverage (traceability):* FR-06 (Trade Name), FR-32/33 (governed/Unicode), NFR-05 (data-quality-at-capture), NFR-11 (PII residency).
*Blockers:* SOFT-03 (exact per-field validation rules/lengths); ODS schema is a design deliverable (may improve on legacy).
```
