# STORY REG-ER-05 — React | Employer bulk-CSV employee upload with validation results

**Summary:** `React | REG-ER-05 | Employer bulk-CSV employee upload with validation results`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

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

*Forms & documents (NIS):* the bulk employee list is the digital equivalent of Form **R400F5 R0** — "List of Employed Persons for Registration" (with **R400F5A R0** continuation sheets); each employee row corresponds to a Form **R400F4 R0** (employee registration).

*Acceptance Criteria:*
- Given the employees step, when the user downloads the template and uploads a CSV, then columns are mapped and per-row pass/fail is reported.
- Given valid rows, then employee draft records are created; given malformed rows, then they are listed with reasons without failing the whole batch.
- Given an employer-initiated employee registration, then a DECLARATION/CONSENT step exists per employee — the digital equivalent of the legacy requirement that each employee SIGNS their own R400F4 (or makes a witnessed mark if unable to write, REG-PROC-8). Each listed employee is notified to confirm/complete their record (or, where the employee cannot act digitally, an attested paper declaration is captured at verification) BEFORE their number is issued.
- The exact consent mechanism (employee e-confirmation vs attested declaration at card collection) is a policy value to confirm with NIS (SOFT-02); the system supports both, and no employee record reaches sign-off without a recorded declaration.

*States:* Load, OK, FErr(row), SysErr, Off.

*Technical Context:*
- Experience API: `POST /registrations/{id}/employees:bulk` (async job, §2.1, PII "yes") -> `{jobId}`; `GET /registrations/{id}/employees:bulk/{jobId}` (§2.1, PII "partial") -> per-row pass/fail.
- Valid rows land in the Person cluster, not the employer cluster: `reg_person` (draft `status`) folds `IP_MASTER`/`IP_BASIC`/`IP_BASIC2` (REG-DE-13/14/15); the employer linkage is `reg_person_employer` (person<->regno), folding `IP_EMPLOYER` (REG-DE-17: `SSN*` CHAR X(9), `REGNO*` NUM picture ^^^^^^, `DATE_PERIOD_END`, `CONTRIBUTION_YEAR`, `CONTRIBUTION_MONTH`, `SCHEDULE_NUMBER`).
- The API catalogue (§2.2) does not list a dedicated bulk `sys-ods` op — Mule fans the accepted rows out to the standard `POST /persons` per row (or an equivalent bulk variant); the exact bulk-CSV template columns and row->`POST /persons` field mapping are an open item (§7 "bulk-CSV template columns").
- The per-employee declaration/consent step has no dedicated Salesforce or ODS field defined in the architecture docs yet — treat it as an open item alongside the bulk-CSV template (§7); don't assume a `Verification_Item__c` row per employee without confirming the data model with the Salesforce object owner (REG-ER-08).

*Coverage (traceability):* FR-14; touchpoint T-ER2.
*Blockers:* none.
```
