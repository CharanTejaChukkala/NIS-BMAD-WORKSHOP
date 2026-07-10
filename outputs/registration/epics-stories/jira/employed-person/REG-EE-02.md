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
*Technical Context:*
- Interface: `POST /registrations` (create draft, returns case_id + ODS draft ref), `PATCH /registrations/{id}` (autosave), `GET /metadata/forms/{type}` (type=employed), `GET /reference/{list}` (marital-status, occupations, countries[ISO3166]) — Experience API §2.1.
- Field mapping to `reg_person` (ODS, folds IP_MASTER/IP_BASIC — REG-DE-13/14): surname (legacy `SURNAME` CHAR X(20), no truncation per FR-33), first_name (`FIRST_NAME` CHAR X(15)), middle_name (`MIDDLE_NAME` CHAR X(15)), previous_name (`PREVIOUS_NAME` CHAR X(25)), alias_name (`ALIAS_NAME` CHAR X(25), distinct searchable field per FR-34), sex (`SEX` CHAR X(1)), date_of_birth (`DATE_OF_BIRTH` DATE DD-MMM-YYYY), mother_name/mother_maiden_name (`MOTHER_NAME`/`MOTHER_MAIDEN_NAME` CHAR X(30), IP_BASIC), place_of_birth_code (`BIRTH_PLACE_CODE` CHAR X(3)), nationality_code (`NATIONALITY_CODE` CHAR X(3)), marital_status_code (`MARITAL_STATUS_CODE` CHAR X(1)), occupation_code (`OCCUPATION_CODE` CHAR X(4)).
- Draft persists to ODS from first capture (AD-20); UTF-8/extended lengths, no legacy 20/15-char truncation (FR-33).
*Coverage (traceability):* FR-33 (Unicode/length), FR-34 (alias), FR-05 (validation); touchpoint T-EE2.
*Blockers:* SOFT-03 (exact field validation rules to confirm).
```
