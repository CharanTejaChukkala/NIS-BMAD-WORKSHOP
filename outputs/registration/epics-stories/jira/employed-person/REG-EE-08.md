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
*Coverage (traceability):* FR-12, FR-13; NFR-05 (data-quality-at-capture); NFR-11 (PII residency).
*Blockers:* SOFT-03 (exact field rules); ODS schema is a design deliverable (may improve on legacy).
```
