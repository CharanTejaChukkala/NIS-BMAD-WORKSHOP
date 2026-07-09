# Jira Work Items — Epic: Self-Employed, Voluntary Contributor & Digital Credential (Phase 3, outline)

**Pattern:** matches `GNP1-531`. Phase-3 outline stories. Summary leads with tech, label `NISPHASE-1`.

---

## EPIC
**Summary:** `Epic | Self-Employed, Voluntary Contributor & Digital Credential (Phase 3)`
**Issue Type:** Epic · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Goal:* The remaining personas + credential — self-employed compliance-first registration, voluntary contributor (existing-holder + GM), the digital NIS card/verifiable credential, insured-person lifetime self-service, and the foreign-national path.
*Coverage:* FR-03 | FR-16 | FR-17 | FR-18 | FR-19 | FR-20 | FR-21 | FR-22 | FR-23 | FR-35
```

---

## STORIES (outline)

### UX-1. UX | Self-employed & VC screens — design
**Summary:** `UX | REG-SEVC-UX1 | Self-employed & Voluntary-Contributor screens — design & states`
**Issue Type:** Story · **Parent:** SE/VC/Credential · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Design the self-employed and VC journey screens and states (light until scheduled).
*Layer / Team:* UX / Design.
*Acceptance Criteria:* SE uses the insured-person account with Self-Employed=Yes; VC entry is behind existing-holder sign-in only; states designed per the coverage matrix.
*Coverage:* UX-DR | FR-03 | REG-EXP-040 · *Blockers:* SOFT-01
```

### 1. React | Self-employed registration (Self-Employed = Yes)
**Summary:** `React | REG-SEVC-01 | Self-employed registration capture (compliance-first)`
**Issue Type:** Story · **Parent:** SE/VC/Credential · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Self-employed registration via the insured-person account, adding contact fields; supports unregistered trades; routes to compliance before a number.
*Layer / Team:* React (+ Salesforce routing).
*Acceptance Criteria:* SE contact fields (landline/cell/email) captured; digital-or-print submission; no number until compliance passes.
*Coverage:* FR-17 | FR-18 | FR-19 | FR-20 | REG-EXP-029
```

### 2. Salesforce | Self-employed compliance bona-fide assessment
**Summary:** `Salesforce | REG-SEVC-02 | Compliance bona-fide assessment BEFORE any number`
**Issue Type:** Story · **Parent:** SE/VC/Credential · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Compliance Division records a bona-fide determination before any number is minted (O-10).
*Layer / Team:* Salesforce.
*Acceptance Criteria:* no NIS number exists for a self-employed applicant until Compliance records bona-fide; unregistered trades can proceed.
*Coverage:* FR-17 | REG-EXP-029 | T-OFF3
```

### 3. React/Salesforce | Voluntary Contributor registration
**Summary:** `Salesforce | REG-SEVC-03 | Voluntary Contributor — eligibility + direct-to-GM approval`
**Issue Type:** Story · **Parent:** SE/VC/Credential · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* VC registration for existing holders only, with eligibility check and GM-sole approval.
*Layer / Team:* React (portal) + Salesforce (approval) + Mule (rules).
*Acceptance Criteria:* VC option appears only to existing NIS-number holders; eligibility (>=100 contributions, within 1 year) checked; routes directly to the GM; Notice of Issue/Disallowance issued.
*Coverage:* FR-03 | FR-21 | FR-22 | FR-23 | REG-EXP-040
```

### 4. Salesforce/ODS | Digital NIS card / verifiable credential
**Summary:** `Salesforce | REG-SEVC-04 | Digital NIS card / verifiable credential`
**Issue Type:** Story · **Parent:** SE/VC/Credential · **Labels:** NISPHASE-1 · **Priority:** Low
**Description:**
```
*Description:* Issue a digital NIS card / verifiable credential via portal/email.
*Layer / Team:* Salesforce + ODS/core.
*Acceptance Criteria:* on registration a digital credential is generated and delivered; format/legal weight per decision.
*Coverage:* FR-35 · *Blockers:* BLK-05 (credential format/legal weight)
```

### 5. React | Insured-person lifetime self-service
**Summary:** `React | REG-SEVC-05 | Lifetime self-service (replacement card, change of name/address)`
**Issue Type:** Story · **Parent:** SE/VC/Credential · **Labels:** NISPHASE-1 · **Priority:** Low
**Description:**
```
*Description:* Post-registration self-service forms (R400F13 replacement card, R400F23/F23A change of name/address).
*Layer / Team:* React (+ Mule/ODS).
*Screens:* P-20 hub, P-21 forms.
*Acceptance Criteria:* an insured person can request a replacement card and change name/address online without an office visit.
*Coverage:* FR-16 | REG-EXP-058 | REG-FRM-1/2
```

### 6. Programme | Foreign-national / illegal-entrant registration path
**Summary:** `Programme | REG-SEVC-06 | Foreign-national / illegal-entrant registration path`
**Issue Type:** Story · **Parent:** SE/VC/Credential · **Labels:** NISPHASE-1 · **Priority:** Low
**Description:**
```
*Description:* Define and implement the registration path for foreign nationals / illegal entrants who gained employment.
*Layer / Team:* Programme/Policy first, then build.
*Acceptance Criteria:* to be defined once the client provides the policy ruling.
*Coverage:* REG-EXP-055 · *Blockers:* BLK-03 (PENDING FROM CLIENT)
```
