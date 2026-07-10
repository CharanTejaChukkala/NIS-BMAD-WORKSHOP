# STORY REG-ER-UX2 — UX | Employer bulk-CSV upload — screen & results-state design

**Summary:** `UX | REG-ER-UX2 | Employer bulk-CSV upload — screen & results/error-state design`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Design the employer bulk-CSV employee upload screens, including the per-row validation-results view and partial-accept/error states.
*Layer / Team:* UX / Design.
*Screens:* P-09 Employees, P-10 Bulk-CSV upload & results.

*To design:* template download link; file picker; column mapping; a results table with per-row status (accepted | error + reason); a summary (N accepted / M rejected); re-upload of a corrected file.

*States to design:* Load (processing), OK (all accepted), FErr (per-row errors listed), SysErr (banner), Off (queued). See Epic state model.

*Acceptance Criteria:*
- Employees step and the bulk-CSV flow (template -> upload -> map -> results) are designed.
- Per-row pass/fail results and the partial-accept report are designed, with error reasons shown as text.
- Results table is screen-reader navigable; WCAG 2.1 AA met.

*Technical Context:*
- Endpoints this flow designs around (§2.1): `POST /registrations/{id}/employees:bulk` (CSV upload -> `{jobId}`, async) and `GET /registrations/{id}/employees:bulk/{jobId}` (-> `{rows:[{row,status,error}], accepted, rejected}`) — design the results table directly off this response shape.
- Accepted rows create draft `reg_person` records (Person cluster, folding `IP_MASTER`/`IP_BASIC`, REG-DE-13/14) linked to the employer via `reg_person_employer` (folds `IP_EMPLOYER`, REG-DE-17: SSN, REGNO, DATE_PERIOD_END, CONTRIBUTION_YEAR, CONTRIBUTION_MONTH, SCHEDULE_NUMBER) — the per-row summary should surface enough identifying info (name, DOB) for the HR user to spot a bad row, while the API itself only guarantees non-PII-safe row/status/error per §2.1's "partial" PII flag on the results op.
- Exact bulk-CSV template columns are an open item (Interface_Data_Design.md §7) — coordinate the template/column-mapping design with whoever firms that up; don't hard-code a column set the API hasn't committed to.

*Coverage (traceability):* UX design for FR-14; employer touchpoint T-ER2.
*Blockers:* NIS brand.
```
