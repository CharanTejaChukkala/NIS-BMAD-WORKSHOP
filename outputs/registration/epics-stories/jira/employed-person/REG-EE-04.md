# STORY REG-EE-04 — React | Employer link

**Summary:** `React | REG-EE-04 | Employer link (validate employer registration number)`
**Issue Type:** Story · **Parent (Epic):** Employed-Person Registration (J-EE) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Link the employee to their employer by registration number.
*Layer / Team:* React (public portal).
*Screen:* P-15 employer link. (Maps to ODS reg_person_employer: person -> regno.)
*Depends on:* REG-EE-UX1; REG-EE-02; REG-EE-06 (Mule API).
*Acceptance Criteria:*
- Given P-15, when the employer registration number is entered/looked up, then it validates against reg_employer.
- Given an unknown number, then an inline error with guidance is shown.
*States:* Load, OK, FErr, Empty, SysErr.
*Technical Context:*
- Interface: `PATCH /registrations/{id}` (persist employer link) validated against `sys-ods` employer master CRUD (`GET /employers/{id}`, AD-3) — System API §2.2.
- Field mapping: `reg_person_employer` (person_id -> regno) is the ODS child table (REG-DE-17, legacy `IP_EMPLOYER`: `SSN*` CHAR X(9) + `REGNO*` NUM picture ^^^^^^ composite index per REG-BR-5, plus `DATE_PERIOD_END`/`CONTRIBUTION_YEAR`/`CONTRIBUTION_MONTH`/`SCHEDULE_NUMBER` — only the `regno` link is in scope here; the contribution/schedule fields are a Contributions-capability concern, out of scope).
- Validation target: `reg_employer` (`regno` PK, REG-DE-25) — an "unknown number" error means no matching `regno` row exists.
*Coverage (traceability):* FR-10; touchpoint T-EE2.
*Blockers:* none.
```
