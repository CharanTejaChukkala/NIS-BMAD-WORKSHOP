# Jira Work Items — Epic: Employer Registration (J-ER)

**Pattern (matched to `GNP1-531_Export_09-07-2026.xlsx`):** all detail lives in the **Description** field
(no separate Acceptance-Criteria field — ACs are a `*Acceptance Criteria:*` section inside the Description);
`Summary` is pipe-delimited and **leads with the technology/team** so it's clear where each item belongs;
label `NISPHASE-1`. Description uses Jira wiki markup (`*Bold:*`, `-`/numbered lists, `\n` line breaks) —
shown here with real line breaks; on import each `\n` is a newline.

> This is the **first sample** (one epic + its stories) for you to confirm the pattern before I generate
> the rest / an import-ready sheet.

---

## EPIC

**Summary:** `Epic | Employer Registration (J-ER) — register a business online and issue an Employer Number`
**Issue Type:** Epic · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Goal:* Enable an employer to register its business fully online and, after officer sign-off, receive an auto-generated Employer Registration Number — replacing the paper R400F1 process.

*Scope:* Account creation, employer registration form with real-time validation (incl. Trade Name and group/branch), entity-type document checklist with block-on-incomplete, business-name+owner duplicate check, bulk-CSV employee upload, state-allowance carve-out, and the Employer-Number issuance transaction (completed with the Officer epic).

*Personas:* Employer (self-service, React portal); Records/Inspector staff (Salesforce console, via the Officer epic).

*Out of scope:* Officer review/approval UI (Officer epic); number-minting service (Foundation epic); self-employed/VC.

*Coverage:* FR-04 | FR-05 | FR-06 | FR-06a | FR-07 | FR-08 | FR-09 | FR-14 | T-ER1 | T-ER2
```

---

## STORIES

### UX-1. UX | Employer registration wizard — screen & interaction design

**Summary:** `UX | REG-ER-UX1 | Employer registration wizard — screen, interaction & state design`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Produce the design & interaction spec for the employer registration wizard screens — layout, flow, field behaviour, and every state — so the React build has an unambiguous contract. Design work, not build.

*Layer / Team:* UX / Design.

*Screens:* P-07 business details, P-08 contact & address, P-11 documents, P-12 review & submit, P-17 confirmation.

*Depends on:* EXPERIENCE.md (IA, screen inventory, Screen x State coverage matrix, error/notification patterns); DESIGN.md tokens.

*Acceptance Criteria:*
- Given each screen, then a wireframe/layout and the field set are defined, referencing the EXPERIENCE.md screen ids.
- Given the coverage matrix, then every applicable state is designed — not just the happy path: Load, OK, FErr (inline marker + form-level error summary), SysErr (banner), Off (offline/queued), Block (block-on-incomplete), Modal (submit confirm).
- Given validation, then the error pattern follows the standard (inline markers + error summary; no popup for field validation).
- Given accessibility, then the design meets WCAG 2.1 AA (keyboard, focus order, labels, error-by-text-not-colour) and renders accented/Unicode names.
- Given branding, then the design uses DESIGN.md tokens (final visual pending NIS brand).

*States (designed):* Load, OK, FErr, SysErr, Off, Block, Modal.

*Coverage:* UX-DR1 | UX-DR4 | UX-DR5 | UX-DR7 | FR-05/07 | AD-20 | T-ER2
*Blockers:* SOFT-01 (final NIS brand for visual/contrast)
```

### UX-2. UX | Employer bulk-CSV upload — screen & results-state design

**Summary:** `UX | REG-ER-UX2 | Employer bulk-CSV upload — screen & results/error-state design`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Design the employer bulk-CSV employee upload screens, including the per-row validation-results view and partial-accept/error states.

*Layer / Team:* UX / Design.

*Screens:* P-09 employees, P-10 bulk CSV upload & results.

*Depends on:* EXPERIENCE.md; DESIGN.md.

*Acceptance Criteria:*
- Given the employees step, then the design covers template download, upload, column mapping, and a per-row pass/fail results table.
- Given the coverage matrix, then Load, OK, FErr(row), SysErr, and Off states are designed, including the partial-accept report.
- Given accessibility, then the results table is screen-reader navigable and errors are identified by text.

*States (designed):* Load, OK, FErr(row), SysErr, Off.

*Coverage:* UX-DR1 | UX-DR4 | UX-DR7 | FR-14 | T-ER2
*Blockers:* SOFT-01 (final NIS brand)
```

### 1. React | Employer account creation & sign-in

**Summary:** `React | REG-ER-01 | Employer account creation & sign-in via Keycloak`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The employer creates an account and signs in through the shared Keycloak SSO from the React public portal, so they can start and resume a registration.

*Layer / Team:* React (public portal) — integrates Keycloak-hosted auth pages.

*Screens:* P-01 landing, P-02 create account, P-03 sign in, P-04 password reset, P-05 dashboard.

*Depends on:* Foundation — Keycloak realm & clients (REG-FND Keycloak story); bot-mitigation control.

*Acceptance Criteria:*
- Given the portal, when the employer creates an account, then a Keycloak Authorization-Code + PKCE flow completes and a bot challenge must pass.
- Given valid credentials, when they sign in, then they land on the dashboard showing their registrations and status.
- Given an expired session, when it lapses, then re-authentication is prompted and any in-progress draft is preserved.
- Given invalid credentials, when sign-in fails, then the Keycloak error is shown (handled on the hosted page).

*States:* OK, FErr, SysErr, Modal(session-expiry).

*Coverage:* FR-01 | FR-02 | AD-18 | T-ER1
*Blockers:* none
```

### 2. React | Employer business details screen + real-time validation

**Summary:** `React | REG-ER-02 | Employer business details capture with real-time validation`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The employer enters business details on the first wizard step with inline validation, so errors are caught before submission and the draft is saved to the on-prem ODS.

*Layer / Team:* React (public portal) — calls the Mule Experience API.

*Screens:* P-07 employer business details.

*Depends on:* UX design REG-ER-UX1; Story REG-ER-01 (account); Mule Experience API (REG-ER-07); ODS reg_employer schema (REG-ER-11).

*Acceptance Criteria:*
- Given the business-details step, when the employer enters legal name, Trade Name, entity type, TIN, business-registration/incorporation number, and district/industry/sector, then TIN/email/date/region validate on blur with an inline marker plus a form-level error summary (no popup for validation).
- Given an entity type is selected, then it drives the later document checklist.
- Given a group / multi-branch employer, then registration supports the confirmed number-vs-sub-code rule.
- Given valid input, when the employer proceeds, then the draft autosaves to the ODS (PII path, on-prem).
- Given the device is offline, then the step is usable and the submission is queued (accept-and-acknowledge).

*States:* Load, OK, FErr, SysErr, Off, Block.

*Coverage:* FR-04 | FR-05 | FR-06 | FR-06a | AD-17 | AD-20 | T-ER2 | REG-DE-25/26 | REG-EXP-060
*Blockers:* SOFT-03 (exact per-field validation rules to confirm)
```

### 3. React | Employer contact & address screen

**Summary:** `React | REG-ER-03 | Employer contact & address capture`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* The employer provides contact and address details so NIS can reach them.

*Layer / Team:* React (public portal).

*Screens:* P-08 employer contact & address.

*Depends on:* UX design REG-ER-UX1; Story REG-ER-02.

*Acceptance Criteria:*
- Given the contact step, when the employer enters contact person, telephone, email, and business address(es), then fields validate inline.
- Given valid input, then the draft autosaves; when offline, the change is queued.

*States:* OK, FErr, SysErr, Off.

*Coverage:* FR-04 | T-ER2 | REG-DE-26 (ER_BASIC)
*Blockers:* none
```

### 4. React | Employer document checklist & upload (block-on-incomplete)

**Summary:** `React | REG-ER-04 | Employer document checklist, upload & block-on-incomplete`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The employer uploads required documents against an entity-type checklist; submission is blocked until mandatory documents are present.

*Layer / Team:* React (public portal) — calls Mule Experience API → Mayan.

*Screens:* P-11 employer documents.

*Depends on:* UX design REG-ER-UX1; Story REG-ER-02 (entity type); Mule Experience API (REG-ER-07); Mule sys-mayan (REG-ER-09).

*Acceptance Criteria:*
- Given the entity-type checklist (business registration/incorporation, TIN certificate, ID), when the employer uploads a document, then format/size are enforced (PDF/JPG/PNG, <=5MB) with a per-file inline error on failure.
- Given the checklist, then each item shows a status of missing / uploaded.
- Given a mandatory document is missing, then submit is disabled with the reasons listed.
- Given a state-allowance employer, then only the form + ID are required (no business registration) — see REG-ER-13.

*States:* OK, FErr(file), Block, Off, SysErr.

*Coverage:* FR-07 | REG-BR-2 | T-ER2
*Blockers:* SOFT-02 (exact size/retention limits TBD)
```

### 5. React | Employer bulk-CSV employee upload + results

**Summary:** `React | REG-ER-05 | Employer bulk-CSV employee upload with validation results`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* An employer HR user uploads existing employees by CSV instead of entering them one by one.

*Layer / Team:* React (public portal) — calls Mule Experience API (async job).

*Screens:* P-09 employees, P-10 bulk CSV upload & results.

*Depends on:* UX design REG-ER-UX2; Story REG-ER-02; Mule Experience API (REG-ER-07).

*Acceptance Criteria:*
- Given the employees step, when the user downloads the template and uploads a CSV, then columns are mapped and per-row pass/fail is reported.
- Given valid rows, then employee draft records are created (partial-accept); given malformed rows, then they are listed without failing the whole batch.

*States:* Load, OK, FErr(row), SysErr, Off.

*Coverage:* FR-14 | REG-EXP-065 | T-ER2
*Blockers:* none
```

### 6. React | Employer review, submit & confirmation

**Summary:** `React | REG-ER-06 | Employer review, consent, submit & confirmation`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The employer reviews a summary, accepts the Privacy Policy & Terms, and submits; a case is created and a confirmation with a reference is shown.

*Layer / Team:* React (public portal) — calls Mule Experience API (submit).

*Screens:* P-12 review & submit, P-17 confirmation.

*Depends on:* UX design REG-ER-UX1; Stories REG-ER-02..05; Mule Experience API (REG-ER-07); Salesforce case (REG-ER-10).

*Acceptance Criteria:*
- Given the review screen, when anything mandatory is incomplete, then an error summary blocks submit.
- Given a complete application, when the employer accepts Privacy/Terms and submits, then a Registration Case is created (Channel=portal, Type=employer) referencing the ODS draft and a confirmation with a case reference is shown.
- Given Salesforce is briefly unavailable, then the submission is durably accepted (queued) and not lost.
- A consequential submit uses a confirmation modal.

*States:* OK, Block, FErr, SysErr, Off(queued), Modal(confirm).

*Coverage:* FR-04 | NFR-03(consent) | AD-17 | T-ER2
*Blockers:* BLK-01 (Privacy Policy text — go-live)
```

### 7. Mule | Experience API — employer registration (draft / submit / documents)

**Summary:** `Mule | REG-ER-07 | Experience API: employer registration draft, submit & document endpoints`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The portal-facing Experience API operations that back the employer wizard, forwarding to the System APIs. Thin (no orchestration tier).

*Layer / Team:* MuleSoft (on-prem) — Experience API.

*Interfaces:* POST /registrations, GET/PATCH /registrations/{id}, POST /registrations/{id}/submit, POST /registrations/{id}/documents, POST /registrations/{id}/employees:bulk, GET /reference/{list}.

*Depends on:* Foundation — Mule scaffolding + token validation; sys-ods (REG-ER-08); sys-mayan (REG-ER-09).

*Acceptance Criteria:*
- Given a Keycloak bearer token, when an operation is called, then the token is validated and the caller is authorised deny-by-default.
- Given a draft create/update, then it forwards to sys-ods and returns the case reference; given a document upload, then it forwards to sys-mayan.
- Given a submit, then it creates/updates the Salesforce case and returns confirmation; a transient backend outage is accepted-and-acknowledged.
- All errors return the canonical error envelope.

*Coverage:* FR-04/05/07/14 | AD-1 | AD-19 | AD-13
*Blockers:* none
```

### 8. Mule | sys-ods — employer master CRUD + duplicate-check

**Summary:** `Mule | REG-ER-08 | sys-ods System API: employer master CRUD & business-name+owner duplicate-check`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The System API adapter to the ODS for employer master data and the duplicate check, returning a non-PII verdict to Salesforce.

*Layer / Team:* MuleSoft (on-prem) — sys-ods System API + ODS logic.

*Interfaces:* POST/PATCH/GET /employers, POST /duplicate-check.

*Depends on:* ODS reg_employer schema (REG-ER-11).

*Acceptance Criteria:*
- Given an employer draft/record, when created/updated, then it is persisted to the ODS (PII on-prem).
- Given a submitted employer, when duplicate-check runs on business-name + owner, then a non-PII verdict is returned (possible/none) for Salesforce to flag.
- No PII is returned to Salesforce — only the verdict.

*Coverage:* FR-08 | AD-20 | REG-EXP-062 | T-ER2
*Blockers:* none
```

### 9. Mule | sys-mayan — employer document store/retrieve

**Summary:** `Mule | REG-ER-09 | sys-mayan System API: document store & retrieve`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* The System API adapter to Mayan EDMS for storing and retrieving registration documents, referenced by opaque id.

*Layer / Team:* MuleSoft (on-prem) — sys-mayan System API.

*Interfaces:* POST /documents, GET /documents/{id}, PATCH /documents/{id} (verification flag).

*Depends on:* Foundation — Mayan integration.

*Acceptance Criteria:*
- Given an uploaded file, when stored, then Mayan returns an opaque reference and format/size rules are enforced.
- Given a document, when an officer verifies it, then the verification flag is set with who/when (audit).
- Documents (PII) never transit Salesforce.

*Coverage:* FR-31 | NFR-06 | AD-2 | AD-20
*Blockers:* SOFT-02 (retention/versioning policy TBD)
```

### 10. Salesforce | Employer Registration Case + approval process + queues

**Summary:** `Salesforce | REG-ER-10 | Registration_Case__c (employer) + approval process + queues/territory`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The non-PII Salesforce case and employer approval workflow that orchestrates the registration after submit.

*Layer / Team:* Salesforce (process/console).

*Objects:* Registration_Case__c (Channel, RegType=employer, Office, Status, ODS_Ref, Approver, timestamps — NO PII), Duplicate_Flag__c; employer approval process; office queues/territory.

*Depends on:* Foundation — Salesforce case-model scaffolding.

*Acceptance Criteria:*
- Given a submitted employer registration, then a Registration_Case__c is created with only non-PII fields + an opaque ODS reference (no name/TIN/address on any object).
- Given the case, then it routes by office/territory through the employer approval process to sign-off (Officer epic).
- Given a duplicate verdict, then a Duplicate_Flag__c is recorded and surfaced to the officer (reversible).
- Access is deny-by-default per role/territory.

*Coverage:* FR-04/08 | AD-17 | AD-20 | AD-7 | AD-13 | T-ER2
*Blockers:* none
```

### 11. ODS | reg_employer schema + capture-time validation

**Summary:** `ODS | REG-ER-11 | reg_employer schema (fold ER_* tables) + capture-time validation`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The canonical employer data model in the on-prem PostgreSQL ODS, folding the 6 legacy ER_* tables, with capture-time validation.

*Layer / Team:* ODS (PostgreSQL, on-prem) / data.

*Tables:* reg_employer (+ reg_employer_basic, _basic2, _owner, _tin, _note) folding REG-DE-25..30.

*Depends on:* Foundation — ODS provisioning; reference data.

*Acceptance Criteria:*
- Given the schema, then it holds the ER_* fields field-for-field (REG-DE-25..30) with UTF-8 and extended lengths and a Trade Name field.
- Given a write, then format/range validation runs at capture; draft records are allowed (status).
- All employer PII lives here, on-prem — never in Salesforce.

*Coverage:* FR-06 | FR-32/33 | NFR-05 | NFR-11 | AD-3 | AD-20 | REG-DE-25..30
*Blockers:* SOFT-03 (exact field rules)
```

### 12. Salesforce | State-allowance employer carve-out

**Summary:** `Salesforce | REG-ER-12 | State-allowance employer carve-out (form + ID only)`
**Issue Type:** Story · **Parent:** Epic — Employer Registration · **Labels:** NISPHASE-1 · **Priority:** Low

**Description:**
```
*Description:* Support employers who receive a state allowance (e.g. a judge employing domestic staff) who register with the form + ID only, no business registration.

*Layer / Team:* Salesforce (rule) + React (checklist variation).

*Depends on:* Stories REG-ER-04, REG-ER-10.

*Acceptance Criteria:*
- Given a state-allowance employer type, when the document checklist is built, then business-registration is not required (form + ID only).
- Given such a case, then it still routes through approval and issuance normally.

*Coverage:* FR-09 | REG-EXP-029/064 | T-ER2
*Blockers:* none
```
