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
*Coverage (traceability):* FR-10; touchpoint T-EE2.
*Blockers:* none.
```
