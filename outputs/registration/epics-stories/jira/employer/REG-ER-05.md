# STORY REG-ER-05 — React | Employer bulk-CSV employee upload with validation results

**Summary:** `React | REG-ER-05 | Employer bulk-CSV employee upload with validation results`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* An employer HR user uploads existing employees by CSV instead of entering them one by one.
*Layer / Team:* React (public portal); async job via Mule.
*Screens:* P-09 Employees, P-10 Bulk-CSV upload & results.

*Interface (this story):*
- POST /registrations/{id}/employees:bulk (CSV) -> {jobId}
- GET /registrations/{id}/employees:bulk/{jobId} -> {rows:[{row,status,error}], accepted, rejected}
- Valid rows create employee draft records in the ODS (reg_person, draft status). Partial-accept.

*Depends on:* REG-ER-UX2 (design); REG-ER-02; REG-ER-07 (Mule API).

*Acceptance Criteria:*
- Given the employees step, when the user downloads the template and uploads a CSV, then columns are mapped and per-row pass/fail is reported.
- Given valid rows, then employee draft records are created; given malformed rows, then they are listed with reasons without failing the whole batch.

*States:* Load, OK, FErr(row), SysErr, Off.
*Coverage (traceability):* FR-14; touchpoint T-ER2.
*Blockers:* none.
```
