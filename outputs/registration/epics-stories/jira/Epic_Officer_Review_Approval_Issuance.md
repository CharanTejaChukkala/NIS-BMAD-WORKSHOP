# Jira Work Items — Epic: Officer Review, Approval & Issuance (J-OFF)

**Pattern:** matches `GNP1-531` — all detail in Description, ACs folded in, Summary leads with tech, label `NISPHASE-1`.
Note: the **on-prem PII panel** is React served on-prem and embedded in the Salesforce console; its PII fetch is client-side (AD-20).

---

## EPIC

**Summary:** `Epic | Officer Review, Approval & Issuance (J-OFF) — adjudicate cases and issue numbers`
**Issue Type:** Epic · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Goal:* NIS staff work one consolidated Salesforce console — queue/route, review PII via the embedded on-prem panel, verify documents, review duplicates, and sign off (the sole trigger for the ODS to mint the number), with distinct automated vs human rejection.
*Coverage:* FR-08 | FR-13 | FR-24a | FR-25 | FR-27 | FR-28a | FR-29 | AD-5 | AD-14 | AD-20 | T-OFF1..4
```

---

## STORIES

### UX-1. UX | Officer console & on-prem PII panel — screen & state design
**Summary:** `UX | REG-OFF-UX1 | Officer console & on-prem PII panel — screen, interaction & state design`
**Issue Type:** Story · **Parent:** Officer Review · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Design the officer console screens (non-PII chrome) and the embedded on-prem PII panel views, incl. all states — the contract for the Salesforce + React build.
*Layer / Team:* UX / Design.
*Screens:* O-01..O-09 (console), D-01..D-05 (PII panel).
*Depends on:* EXPERIENCE.md (screens + coverage matrix); DESIGN.md.
*Acceptance Criteria:*
- Given the case screen, then the design clearly separates non-PII Salesforce chrome from the embedded on-prem PII panel (an "in-country / on-prem" affordance).
- Given each screen, then all applicable states are designed (Load, OK, SysErr incl. on-prem-fetch-failure, Dup, Modal(confirm), Block).
- Given sign-off, then a confirmation modal stating the effect ("issues a permanent number") is designed.
- WCAG 2.1 AA met.
*States (designed):* Load, OK, SysErr, Dup, Block, Modal.
*Coverage:* UX-DR2/3/4/5/7 | AD-20 | T-OFF1..4
*Blockers:* SOFT-01 (NIS brand)
```

### 1. Salesforce | Officer queue, routing & case-detail chrome
**Summary:** `Salesforce | REG-OFF-01 | Officer queue, routing & case-detail chrome (non-PII)`
**Issue Type:** Story · **Parent:** Officer Review · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* The officer home, queue and case-detail chrome that hosts the PII panel.
*Layer / Team:* Salesforce.
*Screens:* O-01, O-02, O-03.
*Depends on:* UX design REG-OFF-UX1; Foundation (case model, territory/queues).
*Acceptance Criteria:*
- Given the queue, then cases filter by territory/office/type/status with SLA-breach alerts; an empty queue shows an empty state.
- Given a case, then the detail shows non-PII status/timeline/approver and hosts the embedded PII panel.
*States:* Load, Empty, OK, FErr(filter), SysErr.
*Coverage:* FR-25 | AD-7 | AD-17 | T-OFF1
*Blockers:* none
```

### 2. React | On-prem PII panel — client-side PII view & edit
**Summary:** `React | REG-OFF-02 | On-prem PII panel — client-side PII view & edit (embedded in console)`
**Issue Type:** Story · **Parent:** Officer Review · **Labels:** NISPHASE-1 · **Priority:** Highest
**Description:**
```
*Description:* The embedded on-prem panel that fetches/writes PII client-side from the officer's in-country browser to the ODS via Mule — never through Salesforce servers.
*Layer / Team:* React (served on-prem) embedded in Salesforce.
*Screens:* D-01 PII view, D-02 PII edit.
*Depends on:* UX design REG-OFF-UX1; Foundation (Mule API, Keycloak, ODS).
*Acceptance Criteria:*
- Given a case, when the panel loads, then it fetches PII client-side (browser -> Mule -> ODS) using the officer's Keycloak token — no PII via Salesforce server-side/Apex/External Objects.
- Given an on-prem fetch failure, then the panel shows its own error while the Salesforce chrome stays usable.
- No PII is written to any Salesforce field, cache, or log.
*States:* Load, OK, SysErr(on-prem fetch).
*Coverage:* AD-20 | AR-PII-PANEL | T-OFF1
*Blockers:* none
```

### 3. React | On-prem PII panel — document viewer & duplicate compare
**Summary:** `React | REG-OFF-03 | On-prem PII panel — document viewer & duplicate compare`
**Issue Type:** Story · **Parent:** Officer Review · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Panel views for reviewing documents (Mayan) and comparing a duplicate candidate side-by-side — all client-side/on-prem.
*Layer / Team:* React (on-prem panel).
*Screens:* D-03 document viewer, D-04 duplicate compare.
*Depends on:* Story REG-OFF-02; Mule (Mayan + duplicate data).
*Acceptance Criteria:*
- Given a document, then it renders from Mayan via the on-prem path (never Salesforce).
- Given a duplicate verdict, then the candidate's PII is shown side-by-side to support disambiguation.
*States:* Load, OK, SysErr, Dup.
*Coverage:* FR-13 | AD-2 | AD-20 | T-OFF2
*Blockers:* none
```

### 4. Salesforce | Baseline manual document verification
**Summary:** `Salesforce | REG-OFF-04 | Baseline manual document verification (gate precondition)`
**Issue Type:** Story · **Parent:** Officer Review · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* The officer verifies each required document and records the outcome; sign-off is blocked until verification exists.
*Layer / Team:* Salesforce (+ Mayan flag via Mule).
*Screens:* O-04 (+ D-03).
*Acceptance Criteria:*
- Given the required-docs checklist, when the officer marks each verified/failed, then Verification_Item__c records the outcome + Mayan flag with who/when (audit).
- Given a case, then it cannot reach sign-off without a recorded verification outcome.
*States:* OK, FErr, Block.
*Coverage:* FR-28a | NFR-06 | REG-07 | T-OFF2
*Blockers:* none
```

### 5. Salesforce | Duplicate-verdict review & false-positive disambiguation
**Summary:** `Salesforce | REG-OFF-05 | Duplicate-verdict review & false-positive disambiguation`
**Issue Type:** Story · **Parent:** Officer Review · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Review a duplicate verdict and, for a genuine false positive (same name+DOB, different person), disambiguate so both get their own number.
*Layer / Team:* Salesforce (+ panel compare).
*Screens:* O-05 (+ D-04).
*Acceptance Criteria:*
- Given a verdict, then the officer can dismiss/confirm it; a confirmed duplicate blocks a new number and routes to status-change.
- Given a false positive, when the officer disambiguates using alias/mother's-maiden/place-of-birth/documents, then on a confirmed override both distinct persons proceed to their own numbers (no merge); the override + reason is audited.
*States:* Dup, OK, Modal(override confirm).
*Coverage:* FR-08 | FR-13 | FR-34 | FR-12 | NFR-06 | T-OFF4
*Blockers:* none
```

### 6. Salesforce | Persona sign-off → mint trigger (officer-gated)
**Summary:** `Salesforce | REG-OFF-06 | Persona-appropriate sign-off → ODS mint (officer-gated)`
**Issue Type:** Story · **Parent:** Officer Review · **Labels:** NISPHASE-1 · **Priority:** Highest
**Description:**
```
*Description:* The persona-appropriate sign-off is the sole trigger for minting; the assertion is verified before the ODS mints.
*Layer / Team:* Salesforce (+ Mule/ODS).
*Screens:* O-06.
*Acceptance Criteria:*
- Given verification complete and duplicates resolved, when the authorised role signs off, then a confirmation modal states the effect and, on confirm, a verifiable sign-off assertion is emitted; the minting call is rejected without it.
- Given no sign-off, then no number is minted.
- Given the persona, then the correct chain applies (Records Supervisor / Inspector→Senior(GT)→Chief / GM-for-VC).
*States:* OK, Block(preconditions), Modal(confirm), SysErr.
*Coverage:* FR-24a | AD-5 | REG-PROC-7 | T-OFF4
*Blockers:* none
```

### 7. Salesforce | Issuance confirmation & saga completion
**Summary:** `Salesforce | REG-OFF-07 | Issuance confirmation, saga ack & mint-failure handling`
**Issue Type:** Story · **Parent:** Officer Review · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Confirm issuance reliably via the durable saga; handle mint-failure without duplicates.
*Layer / Team:* Salesforce (+ Mule/ODS ledger).
*Screens:* O-07.
*Acceptance Criteria:*
- Given sign-off triggered allocation, when the ODS returns the number, then the case flips to Registered and acks (ledger -> ISSUED).
- Given the ack leg fails, then the saga re-drives; the officer sees a pending/retry state, never a duplicate number.
- Credential/certificate dispatch is initiated (subject to BLK-02).
*States:* OK, SysErr(mint-failed -> retry).
*Coverage:* AD-14 | T-OFF4 · *Completes:* employer/employee issuance (Epics 2/3); E2E-tested in Quality epic.
*Blockers:* BLK-02 (GM signature for certificate)
```

### 8. Salesforce | Reject / request more information
**Summary:** `Salesforce | REG-OFF-08 | Reject / request-more-info (automated vs human)`
**Issue Type:** Story · **Parent:** Officer Review · **Labels:** NISPHASE-1 · **Priority:** Medium
**Description:**
```
*Description:* Reject or request more info with a reason, distinguishing automated from human rejection.
*Layer / Team:* Salesforce (+ notify).
*Screens:* O-08.
*Acceptance Criteria:*
- Given a case, when rejected, then an automated non-permanent rejection (system duplicate) is distinct from a human rejection (incomplete/failed) with a reason; a confirmation modal precedes commit.
- Given a rejection, then the applicant is notified with the reason.
*States:* OK, FErr(reason), Modal.
*Coverage:* FR-27 | REG-EXP-062/063 | T-OFF4
*Blockers:* none
```

### 9. Salesforce | Reassign / escalate (Georgetown-only step)
**Summary:** `Salesforce | REG-OFF-09 | Reassign / escalate (Senior/Chief Inspector, Georgetown-only)`
**Issue Type:** Story · **Parent:** Officer Review · **Labels:** NISPHASE-1 · **Priority:** Low
**Description:**
```
*Description:* Route a case to the Senior/Chief Inspector, respecting the Georgetown-only Senior step.
*Layer / Team:* Salesforce.
*Screens:* O-09.
*Acceptance Criteria:*
- Given a case needing the Senior Inspector step, then it routes to the correct role/office (Georgetown-only) and the escalation is recorded with a confirmation.
*States:* OK, Modal, SysErr.
*Coverage:* REG-PROC-7 | T-OFF1
*Blockers:* none
```
