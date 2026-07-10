# STORY REG-FND-04 — ODS | Canonical person & employer data model

**Summary:** `ODS | REG-FND-04 | Canonical person & employer data model (fold 18 legacy schemas)`
**Issue Type:** Story · **Parent (Epic):** Foundation · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* Create the ODS PostgreSQL canonical model, folding the 18 legacy IP_*/ER_* schemas, with modern names and capture-time validation. All PII lives here (on-prem, Guyana).
*Layer / Team:* ODS / Data.
*Depends on:* REG-CFG-06 (BMAD Sprint 1 — PostgreSQL instance provisioned, reachable, hardened) — this story is the logical schema that instance hosts.
*Tables (legacy fold — see data-model note):* reg_person(+_address/_tin/_employer/_note/_selfemployed/_dependant/_change_name/_transfer) folding the 12 legacy IP_* tables; reg_employer(+basic/_basic2/_owner/_tin/_note) folding the 6 ER_* tables; reg_identifier.
*Data-model note:* the legacy IP_*/ER_* structure is the MIGRATION SOURCE and the data to PRESERVE — NOT the prescribed ODS target. The ODS canonical schema is a design deliverable that MAY normalize/improve names, types and structure, provided it preserves the data + invariants (number format, one-number-per-person, PII residency).
*Acceptance Criteria:*
- Given the schema, then it holds every legacy field field-for-field, as UTF-8 and extended-length, with a searchable alias (call-name) field.
- Given a write, then format/range validation runs at capture; draft records are allowed (status=draft).
- No PII leaves the ODS to Salesforce.
- Given a single-name applicant (no separate given/surname), then the record is accepted — name presence is validated as "surname OR other-names present," not both required.
*Technical Context:*
- **`reg_person` cluster** (folds `IP_MASTER`/`IP_BASIC`/`IP_BASIC2`): `reg_person` (`person_id` PK, `nis_number` [null until issued], `surname`, `first_name`, `middle_name`, `previous_name`, `alias_name`, `sex`, `date_of_birth`, `mother_name`, `mother_maiden_name`, `place_of_birth_code`, `nationality_code`, `marital_status_code`, `occupation_code`, `self_employed`, `voluntary_contributor`, `status` [draft|active|…]) — REG-DE-13/14/15. Children: `reg_person_address`, `reg_person_tin`, `reg_person_employer`, `reg_person_note`, `reg_person_selfemployed`, `reg_person_dependant`, `reg_person_change_name`, `reg_person_transfer` — REG-DE-16..24 (legacy `IP_TIN`, `IP_EMPLOYER`, `IP_NOTES`, `IP_SELF_EMPLOYED`/`2`, `IP_DEPEND`, `IP_CHANGE_NAME`, `IP_TRANSFER`).
- **`reg_employer` cluster** (folds `ER_MASTER`/`ER_BASIC`/`ER_BASIC2`): `reg_employer` (`regno` PK [allocated], `name`, `trade_name`, `district_code`, `region_code`, `status`) — REG-DE-25. Children: `reg_employer_basic`, `reg_employer_basic2`, `reg_employer_owner`, `reg_employer_tin`, `reg_employer_note` — REG-DE-26..30 (legacy `ER_BASIC`, `ER_BASIC2`, `ER_OWNER`, `ER_TIN`, `ER_NOTES`).
- **`reg_identifier`:** the minted-number table (`identifier` PK, `type` [NIS|EMPLOYER], `person_id`/`employer_regno`, `prefix`, `base`, `check_digit`, `issued_at`) — populated by REG-FND-06, not this story.
- **Legacy fidelity:** every field of the 18 legacy tables (17/46/11/2/6/4/8/3/2/14/6/4 fields for IP_*; 6/38/10/4/2/4 for ER_*) must carry field-for-field, UTF-8, extended length (no legacy 20/15-char truncation, FR-33), with a distinct searchable `alias_name` (FR-34).
- **Single-name applicants (confirmed constraint, client TDD Part 6 `person_basic`, GAP-REG-009):** the client's own confirmed model does NOT require both surname and other-names — the constraint is "surname IS NOT NULL OR other_names IS NOT NULL." Model `reg_person`'s name-presence check the same way (currently unstated in our schema) rather than requiring both fields.
- **UTF-8 re-encoding at migration (confirmed, client TDD Part 6 §8.10.2):** legacy `IP_SURNAME`/`IP_OTHERNAME`/`ER_NAME`/`ER_OWNER` are re-encoded to UTF-8 and accents preserved during load — validates FR-33; use the same transform rule for our migration mapping.
- **Governance:** all PII stays here, on-prem (AD-3/AD-4/AD-20) — Salesforce never receives these columns.
*Coverage (traceability):* FR-33 (Unicode/length), FR-34 (alias), NFR-05 (data-quality-at-capture), NFR-11 (PII residency).
*Blockers:* SOFT-03 (exact per-field validation rules/lengths to confirm); ODS canonical schema is a design deliverable (may improve on the legacy fold).
```
