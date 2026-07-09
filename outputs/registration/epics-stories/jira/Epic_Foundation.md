# Jira Work Items — Epic: Foundation (Identity, Data Core & Number Issuance)

**Pattern:** matches `GNP1-531` — all detail in Description, ACs folded in (`*Acceptance Criteria:*`),
Summary leads with the technology/team, label `NISPHASE-1`. Foundation is mostly platform work
(Security/ODS/Mule/Salesforce) with little UI, so few UX stories.

---

## EPIC

**Summary:** `Epic | Foundation — Identity, Data Core & Number Issuance`
**Issue Type:** Epic · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Goal:* Stand up the shared substrate every journey calls — Keycloak SSO + core RBAC, the ODS canonical data model, the CHK_FOR_UPDATE number-minting service with an idempotent saga, Mule + Salesforce scaffolding, and Phase-0 NIMS profiling.
*Outcome:* a person/employer can be authenticated, represented, and issued a valid, collision-free number.
*Coverage:* FR-01 | FR-02 | FR-11 | FR-12 | FR-32 | FR-33 | FR-34 | FR-38a | NFR-02/05/06/08/11 | AD-1/3/4/13/14/17/18/19/20 | GATE-P0
```

---

## STORIES

### 1. Security | Keycloak realm, clients, roles & SSO
**Summary:** `Security | REG-FND-01 | Keycloak realm, clients, roles & SSO`
**Issue Type:** Story · **Parent:** Foundation · **Labels:** NISPHASE-1 · **Priority:** Highest
**Description:**
```
*Description:* Provision the single Keycloak identity provider for all surfaces and services.
*Layer / Team:* Security / Platform.
*Scope:* realm `nis`; clients (portal, officer-pii-panel, officer-console SSO, mule, svc-sys-*); roles (~12: applicant, employer_admin, records_clerk/officer/supervisor, inspector tiers, office_manager, general_manager, compliance_inspector, sys_admin); token role+office claims.
*Acceptance Criteria:*
- Given the portal, when a user signs up/in, then an OIDC Authorization-Code + PKCE flow issues a short-lived token with role + office claims.
- Given the officer console, then it obtains SSO via OIDC/SAML federation.
- Given service-to-service calls, then they use the client-credentials grant.
- No NIS component stores a password of record.
*Coverage:* FR-02 | AD-18
*Blockers:* none
```

### 2. Security | Deny-by-default RBAC enforcement across tiers
**Summary:** `Security | REG-FND-02 | Deny-by-default RBAC enforcement across all tiers`
**Issue Type:** Story · **Parent:** Foundation · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Enforce the shared RBAC model independently at each tier, defaulting closed.
*Layer / Team:* Security / Platform (React, Mule, Salesforce, ODS).
*Acceptance Criteria:*
- Given a token, when a request hits any tier, then it authorises from the token independently and denies any field/action lacking an explicit grant.
- Given the full grant matrix is deferred (BLK-04), then Phase-1 core role-gating fails closed.
- Unauthorised access is audited.
*Coverage:* FR-38a | AD-13 | NFR-02
*Blockers:* BLK-04 (full grant matrix later)
```

### 3. React | Bot/abuse mitigation on account creation
**Summary:** `React | REG-FND-03 | Bot/abuse mitigation on account-creation forms`
**Issue Type:** Story · **Parent:** Foundation · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Add a bot challenge and rate control to both create-account forms.
*Layer / Team:* React + Security.
*Screens:* P-02.
*Acceptance Criteria:*
- Given account creation, then a bot challenge (CAPTCHA/risk) must pass on both employer and insured-person forms.
- Given excessive attempts, then submissions beyond a configured rate are challenged/blocked.
*States:* FErr, SysErr.
*Coverage:* FR-01 | REG-01
*Blockers:* SOFT (thresholds TBD)
```

### 4. ODS | Canonical person & employer data model
**Summary:** `ODS | REG-FND-04 | Canonical person & employer data model (fold 18 legacy schemas)`
**Issue Type:** Story · **Parent:** Foundation · **Labels:** NISPHASE-1 · **Priority:** Highest
**Description:**
```
*Description:* Create the ODS PostgreSQL canonical model, folding the 18 legacy IP_*/ER_* schemas, with modern names and capture-time validation. All PII lives here (on-prem, Guyana).
*Layer / Team:* ODS / Data.
*Tables:* reg_person(+children), reg_employer(+children), reg_identifier — folding REG-DE-13..30.
*Acceptance Criteria:*
- Given the schema, then it holds every legacy field field-for-field (REG-DE-13..30) as UTF-8, extended-length, with a searchable alias.
- Given a write, then format/range validation runs at capture; draft records are allowed.
- No PII leaves the ODS to Salesforce.
*Coverage:* FR-33 | FR-34 | NFR-05 | NFR-11 | AD-3 | AD-20 | REG-DE-13..30
*Blockers:* SOFT-03 (exact field rules)
```

### 5. ODS | Governed reference data
**Summary:** `ODS | REG-FND-05 | Governed reference data (ISO 3166 + 11 lookups)`
**Issue Type:** Story · **Parent:** Foundation · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Move the 11 legacy lookups to governed, versioned reference data; adopt ISO 3166 for countries.
*Layer / Team:* ODS / Data.
*Acceptance Criteria:*
- Given a list request, then a versioned list is returned; countries conform to ISO 3166.
- Given the 11 lookups (REG-DE-1..11), then each is loaded, owned and versioned.
- Office/occupation/sector lists are incorporated from NIS client docs.
*Coverage:* FR-32 | REG-DE-1..11
*Blockers:* none
```

### 6. ODS | NIS/Employer number minting service (CHK_FOR_UPDATE port)
**Summary:** `ODS | REG-FND-06 | Number minting service — CHK_FOR_UPDATE port (gapless, check-digit)`
**Issue Type:** Story · **Parent:** Foundation · **Labels:** NISPHASE-1 · **Priority:** Highest
**Description:**
```
*Description:* Port the legacy number algorithm exactly into the ODS as the sole minter.
*Layer / Team:* ODS / Data.
*Acceptance Criteria:*
- Given `reg_counter`, when a number is allocated, then it is taken under SELECT ... FOR NO KEY UPDATE (not a SEQUENCE), with the Luhn-style check digit and A/B prefix computed exactly per REG-BR-4.
- Given a legacy reference number-set, then generated numbers match byte-for-byte.
- No other component may compute or assign a number.
*Coverage:* FR-11 | AD-4 | REG-BR-4
*Blockers:* Depends GATE-P0 (reference set from Phase-0 profiling)
```

### 7. ODS | Idempotent allocation & durable issuance saga
**Summary:** `ODS | REG-FND-07 | Idempotent allocation & durable issuance saga (ledger)`
**Issue Type:** Story · **Parent:** Foundation · **Labels:** NISPHASE-1 · **Priority:** Highest
**Description:**
```
*Description:* Make allocation idempotent per case and survive partial failure across the cloud/on-prem hop.
*Layer / Team:* ODS / Data.
*Acceptance Criteria:*
- Given `reg_allocation_ledger` with UNIQUE case_id, when allocate is called, then a first call mints (PENDING_ACK) and a retry with the same case_id returns the same number (no second mint).
- Given Salesforce ack, then the ledger advances to ISSUED; when the ack leg fails, then the outbox re-drives to completion.
- No committed case lacks an ISSUED ledger entry.
*Coverage:* AD-4 | AD-14
*Blockers:* none
```

### 8. ODS | One-number-per-person resolution
**Summary:** `ODS | REG-FND-08 | One-number-per-person resolution (status-change branch)`
**Issue Type:** Story · **Parent:** Foundation · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Detect an existing person before minting so a status change reuses the number.
*Layer / Team:* ODS / Data.
*Acceptance Criteria:*
- Given a registration for an existing NIS-number holder, then the system detects it and branches to status-change (updates the record), never minting a new number.
- Given a genuinely new person, then allocation proceeds.
*Coverage:* FR-12 | REG-EXP-039
*Blockers:* none
```

### 9. Mule | Registration integration API scaffolding
**Summary:** `Mule | REG-FND-09 | Registration integration API — experience + backend adapters (no orchestration tier)`
**Issue Type:** Story · **Parent:** Foundation · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Scaffold the single registration Mule application: the portal-facing experience operations plus adapters to ODS, Mayan, NIMS, and the shared services — with no orchestration tier (Salesforce orchestrates).
*Layer / Team:* MuleSoft (on-prem).
*Acceptance Criteria:*
- Given a Keycloak bearer/client token, when any operation is called, then it is validated and authorised deny-by-default.
- Given the API, then it exposes the portal experience operations and backend integration operations (ODS/Mayan/NIMS/rules/notify/interop), returning a canonical error envelope.
- No process/orchestration logic accretes in Mule.
*Coverage:* AD-1 | AD-19 | AD-13
*Blockers:* none
```

### 10. Salesforce | Registration case-model scaffolding + territory/queues
**Summary:** `Salesforce | REG-FND-10 | Registration_Case__c scaffolding (non-PII) + territory/queues`
**Issue Type:** Story · **Parent:** Foundation · **Labels:** NISPHASE-1 · **Priority:** High
**Description:**
```
*Description:* Create the non-PII Salesforce process objects and the 13-office territory/queue model.
*Layer / Team:* Salesforce.
*Objects:* Registration_Case__c (+ Verification_Item__c, Duplicate_Flag__c, allocation saga event) — non-PII only; territory + queues + sharing rules.
*Acceptance Criteria:*
- Given the org, then the objects exist with only non-PII fields (case_id, type, office, status, opaque ODS ref, approver, timestamps) — no name/DOB/TIN/address on any object.
- Given 13 offices, then they are modelled as territories + queues with role/territory sharing.
*Coverage:* AD-17 | AD-20 | AD-7 | NFR-08
*Blockers:* none
```

### 11. Data | Phase-0 NIMS profiling & minting-model decision
**Summary:** `Data | REG-FND-11 | Phase-0 NIMS profiling & minting-model decision (GATE-P0)`
**Issue Type:** Story · **Parent:** Foundation · **Labels:** NISPHASE-1 · **Priority:** Highest
**Description:**
```
*Description:* Profile NIMS before committing the coexistence design and to source the minter reference set.
*Layer / Team:* Data / Programme.
*Acceptance Criteria:*
- Given access to NIMS (or extracts), then current TB_NEXT_NEWNO, allocated-number distribution, and duplicate/suspense/invalid counts are reported.
- Given the profile, then the coexistence minting model is chosen (NIMS-stops-minting target, else disjoint-bands fallback) and migration is sized.
- This gate (GATE-P0) unblocks Epic 6 and Story REG-FND-06.
*Coverage:* GATE-P0 | NFR-10 | OD-8
*Blockers:* requires NIMS access
```
