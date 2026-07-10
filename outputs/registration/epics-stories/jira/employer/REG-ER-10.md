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

*Technical Context:*
- No new Experience/System API op is needed for this carve-out — it's a rule variation read by REG-ER-04's existing `POST /registrations/{id}/documents` checklist logic and by the Salesforce approval routing (REG-ER-08), not a new endpoint.
- `Registration_Case__c.RegType__c` (§3) only distinguishes employer|employed|self_employed|vc — there is no dedicated sub-type/flag field for "state-allowance employer" in the catalogued Salesforce object model. The entity-type/state-allowance indicator must therefore live on the ODS `reg_employer` record (an ODS-canonical field beyond the legacy `ER_*` columns, per REG-ER-09's note that the ODS schema may extend the legacy set) and be read by both the React checklist (REG-ER-04) and the Salesforce routing rule — confirm the exact field name/values with the REG-ER-09 schema owner before building.
- Approval/issuance path is otherwise unchanged: routes through the same employer approval process and the same `sys-ods POST /allocate` minting call (§2.2/§6) as any other employer case.

*Coverage (traceability):* FR-09; state-allowance carve-out; touchpoint T-ER2.
*Blockers:* none.
```
