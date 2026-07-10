# STORY REG-OFF-05 — Salesforce | Duplicate-verdict review & false-positive disambiguation

**Summary:** `Salesforce | REG-OFF-05 | Duplicate-verdict review & false-positive disambiguation`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Review a duplicate verdict and, for a genuine false positive (same name+DOB, different person), disambiguate so both get their own number.
*Layer / Team:* Salesforce (+ panel compare D-04).
*Screens:* O-05.
*Acceptance Criteria:*
- Given a verdict, then the officer can dismiss/confirm it; a confirmed duplicate blocks a new number and routes to status-change.
- Given a false positive (same name+DOB, different person — common in sugar-belt/mining areas), when the officer disambiguates using alias/mother's-maiden/place-of-birth/documents, then on a confirmed override both distinct persons proceed to their own numbers (no merge); the override + reason is audited.
*States:* Dup, OK, Modal(override confirm).
*Technical Context:*
- Verdict + override state live on Salesforce `Duplicate_Flag__c`: `Verdict__c` (none|possible), `CandidateRef__c` (opaque), `Resolved__c`, `ResolvedBy__c` — all non-PII; the override reason/audit is recorded here plus `reg_audit` (who/when/what, NFR-06).
- The verdict itself originates from `sys-ods POST /duplicate-check` (name+DOB / business-name+owner match → non-PII verdict, FR-13, REG-EXP-062); Salesforce never receives the matched person's data, only `CandidateRef__c`.
- Disambiguation is performed in the on-prem PII panel (D-04, REG-OFF-03) against ODS `reg_person` fields — `alias_name`, `mother_name`/`mother_maiden_name`, `place_of_birth_code` (legacy `IP_MASTER`/`IP_BASIC`, REG-DE-13/14) — fetched client-side per AD-20; Salesforce only records the confirm/override outcome via `CandidateRef__c`, never the disambiguating PII itself.
- A confirmed override lets both distinct persons proceed to independent `sys-ods POST /allocate` calls (own numbers, no merge) — consistent with AD-4's idempotent-per-case-id minting.
*Coverage (traceability):* FR-08, FR-13, FR-34 (alias as disambiguator), FR-12, NFR-06; touchpoint T-OFF4.
*Blockers:* none.
```
