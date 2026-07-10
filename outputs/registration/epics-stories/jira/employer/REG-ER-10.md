# STORY REG-ER-10 — Salesforce | State-allowance employer carve-out

**Summary:** `Salesforce | REG-ER-10 | State-allowance employer carve-out (form + ID only)`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Low

**Description:**
```
*Description:* Support employers who receive a state allowance (e.g. a judge employing domestic staff) who register with the form + ID only, no business registration.
*Layer / Team:* Salesforce (rule) + React (checklist variation on P-11).

*Depends on:* REG-ER-04 (document checklist); REG-ER-08 (case).

*Acceptance Criteria:*
- Given a state-allowance employer type, when the document checklist (REG-ER-04) is built, then business-registration is not required (form + ID only).
- Given such a case, then it still routes through approval and issuance normally.

*Coverage (traceability):* FR-09; state-allowance carve-out; touchpoint T-ER2.
*Blockers:* none.
```
