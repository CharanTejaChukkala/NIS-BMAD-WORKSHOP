# STORY REG-EE-08 — ODS | Employee record, duplicate-check & status-change branch

**Summary:** `ODS | REG-EE-08 | reg_person capture, duplicate-check & status-change branch`
**Issue Type:** Story · **Parent (Epic):** Employed-Person Registration (J-EE) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Persist the employee master record, run the duplicate match, and branch existing persons to status-change.
*Layer / Team:* ODS / Data.
*Tables:* reg_person(+_address/_tin/_employer). PII on-prem.
*Data-model note:* the legacy IP_* fields are the migration SOURCE + data to preserve, NOT the prescribed target. The ODS canonical schema is a design deliverable that MAY improve on the legacy structure, preserving the data + invariants.
*Depends on:* Foundation (ODS model REG-FND-04; one-number resolution REG-FND-08).
*Acceptance Criteria:*
- Given an employee draft, when saved, then it persists to reg_person with capture validation (draft status allowed).
- Given duplicate-check on surname+firstName+DOB (+previous name, +mother's name), then a NON-PII verdict is produced.
- Given an existing person, then status-change is applied (no new number) per REG-FND-08.
*Technical Context:*
- Tables (REG-DE-13/14/15/17): `reg_person` (`person_id` PK, `nis_number` null until issued, `surname`, `first_name`, `middle_name`, `previous_name`, `alias_name`, `sex`, `date_of_birth`, `mother_name`, `mother_maiden_name`, `place_of_birth_code`, `nationality_code`, `marital_status_code`, `occupation_code`, `self_employed`, `voluntary_contributor`, `status` [draft|active|...]); children in scope here: `reg_person_address`, `reg_person_tin`, `reg_person_employer`.
- Interface: `sys-ods POST /persons` / `PATCH /persons/{id}` / `GET /persons/{id}` (person master CRUD, draft->registered, AD-3, PII); `POST /duplicate-check` (surname+first_name+date_of_birth, optional previous_name/mother_name -> non-PII verdict only, FR-13/REG-EXP-062 — no candidate PII returned).
- Status-change (existing person, no new number): updates `reg_person.status` in place per REG-FND-08's one-number resolution rule — never a second `reg_identifier` row for the same person (AD-4's no-double-mint invariant applied at the person level).
- All PII stays on-prem in the ODS (NFR-11/AD-20); draft rows exist in `reg_person` from first capture, before submission.
*Coverage (traceability):* FR-12, FR-13; NFR-05 (data-quality-at-capture); NFR-11 (PII residency).
*Blockers:* SOFT-03 (exact field rules); ODS schema is a design deliverable (may improve on legacy).
```
