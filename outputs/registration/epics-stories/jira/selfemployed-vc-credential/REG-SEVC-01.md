# STORY REG-SEVC-01 — React | Self-employed registration (compliance-first)

**Summary:** `React | REG-SEVC-01 | Self-employed registration capture (compliance-first)`
**Issue Type:** Story · **Parent (Epic):** SE/VC/Credential · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Self-employed registration via the insured-person account, adding contact fields; supports unregistered trades; routes to compliance before a number.
*Layer / Team:* React (+ Salesforce routing).
*Forms & documents (NIS):* Form R400F4A R0 (Self-Employed Persons Application for Registration); required docs incl. business registration + TIN certificate. On registration -> R400F2A R0 / R400F2A-1 R0.
*Acceptance Criteria:* SE contact fields (landline/cell/email) captured; digital-or-print submission; NO number until compliance passes (REG-SEVC-02).
*Technical Context:*
- Capture via Experience API: `GET /metadata/forms/{type}` (type=self-employed) for field defs/validation -> `POST /registrations` (creates ODS draft, returns case_id + ODS draft ref) -> `PATCH /registrations/{id}` (autosave SE contact fields) -> `POST /registrations/{id}/submit` (creates/updates the Salesforce Case, RegType__c=self_employed).
- `sys-ods POST /persons` sets the `self_employed` boolean-ish flag on `reg_person` and writes the child `reg_person_selfemployed` (folds legacy `IP_SELF_EMPLOYED`/`IP_SELF_EMPLOYED2`).
- Legacy field carry: REG-DE-19 `IP_SELF_EMPLOYED` (SSN*, PHONE, ADDRESS_1/2/3, INDUSTRIAL_CODE, OFFICE, DISTRICT_CODE) and REG-DE-20 `IP_SELF_EMPLOYED2` (SSN*, STARTUP_DATE, TRADE_NAME) — SE contact/trade fields map onto these.
- No `sys-ods POST /allocate` call happens in this story's flow: per AD-5 (ARCHITECTURE-SPINE), minting for self-employed is gated on the Compliance bona-fide determination (REG-SEVC-02, FR-17) — this story only creates the draft/submission, never a number.
*Coverage (traceability):* FR-17, FR-18, FR-19, FR-20; compliance-first (REG-EXP-029).
*Blockers:* none.
```
