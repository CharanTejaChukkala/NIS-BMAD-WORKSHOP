# Jira Work Items — Epic: Employed-Person Registration (J-EE)

**Pattern:** matches `GNP1-531` — all detail in Description, ACs folded in, Summary leads with tech, label `NISPHASE-1`.

---

## EPIC

**Summary:** `Epic | Employed-Person Registration (J-EE) — register online and issue a lifetime NIS number`
**Issue Type:** Epic · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Goal:* An employed person registers online (self- or employer-initiated) and, after officer sign-off, receives a lifetime NIS number — with Unicode names + alias, duplicate detection, one-number-per-person, and late-registration routing.
*Out of scope:* officer review/issuance UI (Officer epic); minting service (Foundation); self-service lifetime forms (Phase 3).
*Coverage:* FR-10 | FR-12 | FR-13 | FR-29 | T-EE1 | T-EE2
```

---

## STORIES

### UX-1. UX | Employed-person registration wizard — screen & state design
**Summary:** `UX | REG-EE-UX1 | Employed-person registration wizard — screen, interaction & state design`
**Issue Type:** Story · **Parent:** Employed-Person Registration · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Design the employed-person wizard screens, all states, and interaction — the contract the React build implements.
*Layer / Team:* UX / Design.
*Screens:* P-13 personal details, P-14 identity & documents, P-15 employer link, P-16 review & submit, P-17 confirmation.
*Depends on:* EXPERIENCE.md (screens + Screen x State matrix + error/notification patterns); DESIGN.md.
*Acceptance Criteria:*
- Given each screen, then layout, fields, and every applicable state are designed (Load, OK, FErr, SysErr, Off, Block, Dup, Modal) — not just the happy path.
- Given names, then accented/hyphenated rendering and the alias field are designed (FR-33/34).
- Given validation, then the inline-marker + error-summary pattern is used (no popup for validation).
- Given accessibility, then WCAG 2.1 AA is met.
*States (designed):* Load, OK, FErr, SysErr, Off, Block, Dup, Modal.
*Coverage:* UX-DR1/4/5/7 | FR-33/34 | AD-20 | T-EE2
*Blockers:* SOFT-01 (NIS brand)
```

### 1. React | Employee account creation & sign-in
**Summary:** `React | REG-EE-01 | Employee account creation & sign-in via Keycloak`
**Issue Type:** Story · **Parent:** Employed-Person Registration · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* The employed person creates an account and signs in via Keycloak from the portal.
*Layer / Team:* React (public portal).
*Screens:* P-02/03/04/05.
*Depends on:* Foundation (Keycloak, bot mitigation).
*Acceptance Criteria:*
- Given the portal, when they sign up, then Keycloak PKCE + a bot challenge complete.
- Given sign-in, then they reach the dashboard; session expiry preserves the draft.
*States:* OK, FErr, SysErr, Modal(session).
*Coverage:* FR-01 | FR-02 | AD-18 | T-EE1
*Blockers:* none
```

### 2. React | Employee personal details (Unicode + alias) + validation
**Summary:** `React | REG-EE-02 | Employee personal details capture (Unicode + alias) with validation`
**Issue Type:** Story · **Parent:** Employed-Person Registration · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Capture personal details with correct name rendering and inline validation; autosave to the ODS.
*Layer / Team:* React (public portal).
*Screens:* P-13.
*Depends on:* UX design REG-EE-UX1; Story REG-EE-01; Mule API (REG-EE-06); ODS (REG-EE-08).
*Acceptance Criteria:*
- Given P-13, when full name (accents/hyphens), alias/call-name, DOB, sex, mother's & maiden name, place/country of birth, marital status, occupation are entered, then fields validate inline.
- Given a >20-char accented surname, then it is stored and displayed without truncation.
- Given valid input, then the draft autosaves to the ODS; offline is queued.
*States:* Load, OK, FErr, SysErr, Off, Block.
*Coverage:* FR-33 | FR-34 | FR-05 | REG-05 | AD-20 | REG-DE-13/14 | T-EE2
*Blockers:* SOFT-03 (field rules)
```

### 3. React | Employee identity & documents
**Summary:** `React | REG-EE-03 | Employee identity & document capture (birth-cert = name proof)`
**Issue Type:** Story · **Parent:** Employed-Person Registration · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Capture ID type and upload birth certificate + photo ID against the checklist.
*Layer / Team:* React (public portal).
*Screens:* P-14.
*Depends on:* UX design REG-EE-UX1; Story REG-EE-02; Mule API (REG-EE-06).
*Acceptance Criteria:*
- Given P-14, when an ID type is selected and birth certificate + photo ID uploaded, then the birth certificate is treated as name proof and photo ID as identity-only.
- Given uploads, then format/size validate; submit blocks until the checklist is complete.
*States:* OK, FErr(file), Block, Off.
*Coverage:* FR-29 | REG-BR-2 | REG-EXP-038 | T-EE2
*Blockers:* none
```

### 4. React | Employer link
**Summary:** `React | REG-EE-04 | Employer link (validate employer registration number)`
**Issue Type:** Story · **Parent:** Employed-Person Registration · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Link the employee to their employer by registration number.
*Layer / Team:* React (public portal).
*Screens:* P-15.
*Depends on:* UX design REG-EE-UX1; Story REG-EE-02; Mule API (REG-EE-06).
*Acceptance Criteria:*
- Given P-15, when the employer registration number is entered/looked up, then it validates against reg_employer.
- Given an unknown number, then an inline error with guidance is shown.
*States:* Load, OK, FErr, Empty, SysErr.
*Coverage:* FR-10 | REG-DE-17 | T-EE2
*Blockers:* none
```

### 5. React | Employee review, submit & NIS number
**Summary:** `React | REG-EE-05 | Employee review, submit & NIS-number confirmation`
**Issue Type:** Story · **Parent:** Employed-Person Registration · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Review, submit, create the case; show the NIS number after sign-off.
*Layer / Team:* React (public portal).
*Screens:* P-16, P-17.
*Depends on:* UX design REG-EE-UX1; Stories REG-EE-02..04; Mule API (REG-EE-06); Salesforce case (REG-EE-07).
*Acceptance Criteria:*
- Given P-16, when the employee submits, then a case is created; if they are an existing person it branches to status-change (not a new number).
- Given officer sign-off (Officer epic), then the lifetime NIS number is issued and the employee + employer are notified.
- Incomplete submit is blocked via an error summary; offline submission is queued.
*States:* OK, Block, FErr, SysErr, Off, Dup, Modal.
*Coverage:* FR-10 | FR-12 | T-EE2/T-EE4 · *Spans:* Officer epic (sign-off→mint), E2E-tested in Quality epic.
*Blockers:* none
```

### 6. Mule | Registration integration API (employee)
**Summary:** `Mule | REG-EE-06 | Registration integration API — employee submit, duplicate-check & allocate`
**Issue Type:** Story · **Parent:** Employed-Person Registration · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* The consolidated Mule operations backing employed-person registration — draft/submit, document handling, duplicate-check, and allocation trigger — forwarding to the ODS/Mayan.
*Layer / Team:* MuleSoft (on-prem) — one registration integration API.
*Acceptance Criteria:*
- Given a token, when an operation is called, then it validates and authorises deny-by-default.
- Given a submitted employee, when duplicate-check runs on name+DOB (+former name, +mother's name), then a non-PII verdict is returned for Salesforce to flag.
- Given sign-off, then the allocation call is made to the ODS (idempotent on case_id); no PII is returned to Salesforce.
*Coverage:* FR-13 | AD-1 | AD-13 | AD-20 | REG-EXP-065
*Blockers:* none
```

### 7. Salesforce | Employee Registration Case + approval + late-reg routing
**Summary:** `Salesforce | REG-EE-07 | Registration_Case__c (employee) + approval + late-registration routing`
**Issue Type:** Story · **Parent:** Employed-Person Registration · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* The non-PII case + employee approval flow, incl. late-registration routing and duplicate flagging.
*Layer / Team:* Salesforce.
*Acceptance Criteria:*
- Given a submitted employee registration, then a Registration_Case__c (Type=employed) is created with only non-PII fields + opaque ODS ref.
- Given employment start > 1 year prior, then the case auto-routes to a Compliance Inspector queue (not straight to issuance).
- Given a duplicate verdict, then a Duplicate_Flag__c is recorded and surfaced to the officer (reversible).
*Coverage:* FR-10 | FR-13 | FR-15 | AD-17 | AD-20 | REG-EXP-065
*Blockers:* none
```

### 8. ODS | Employee record, duplicate-check & status-change branch
**Summary:** `ODS | REG-EE-08 | reg_person capture, duplicate-check & status-change branch`
**Issue Type:** Story · **Parent:** Employed-Person Registration · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Persist the employee master record, run the duplicate match, and branch existing persons to status-change.
*Layer / Team:* ODS / Data.
*Acceptance Criteria:*
- Given an employee draft, when saved, then it persists to reg_person (PII on-prem) with capture validation.
- Given duplicate-check on name+DOB(+former,+mother), then a non-PII verdict is produced.
- Given an existing person, then status-change is applied (no new number) per REG-FND-08.
*Coverage:* FR-12 | FR-13 | NFR-05 | NFR-11 | AD-20 | REG-DE-13/14
*Blockers:* SOFT-03 (field rules)
```
