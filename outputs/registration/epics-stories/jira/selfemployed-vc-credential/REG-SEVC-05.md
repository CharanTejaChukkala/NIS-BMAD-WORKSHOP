# STORY REG-SEVC-05 — React | Insured-person lifetime self-service

**Summary:** `React | REG-SEVC-05 | Lifetime self-service (replacement card, change of name/address)`
**Issue Type:** Story · **Parent (Epic):** SE/VC/Credential · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Low

**Description:**
```
*Description:* Post-registration self-service forms on the insured-person portal.
*Layer / Team:* React (+ Mule/ODS).
*Screens:* P-20 self-service hub, P-21 forms.
*Forms & documents (NIS):* R400F13 R0 (Application for Replacement of Social Security Card); R400F23 R0 (change of name); R400F23A R0 (Application for Change of Address on Records).
*Acceptance Criteria:* an insured person can request a replacement card and change name/address online without an office visit; changes update the existing record.
*Technical Context:*
- Single Experience API op backs all three forms: `POST /persons/{ref}/self-service` (Interface_Data_Design §2.1) — R400F13 (replacement card), R400F23 (change of name), R400F23A (change of address), screens P-20/P-21.
- Updates flow to `sys-ods PATCH /persons/{id}` against the existing `reg_person` record; name changes land in child `reg_person_change_name` (folds legacy `IP_CHANGE_NAME`, REG-DE-22: SURNAME/FIRST_NAME/MIDDLE_NAME + OLD_SURNAME/OLD_FIRST_NAME/OLD_MIDDLE_NAME + verify/audit columns); address changes in `reg_person_address`.
- No new identifier is minted — `sys-ods POST /allocate` is out of scope for this flow; per AD-2, this is an update-in-place against the existing ODS record, not a new registration.
*Coverage (traceability):* FR-16; REG-EXP-058.
*Blockers:* none.
```
