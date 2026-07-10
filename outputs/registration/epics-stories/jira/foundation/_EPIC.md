# EPIC — Foundation (Identity, Data Core & Number Issuance)

**Summary:** `Epic | Foundation — Identity, Data Core & Number Issuance`
**Issue Type:** Epic · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

> Self-contained context for the child stories — devs/testers need nothing outside Jira. Mostly platform
> work (Security / ODS / Mule / Salesforce); little UI.

**Description:**
```
*Goal:* Stand up the shared substrate every journey calls — Keycloak SSO + core RBAC, the ODS canonical data model, the number-minting service, Mule + Salesforce scaffolding, and Phase-0 NIMS profiling. Outcome: a person/employer can be authenticated, represented, and issued a valid, collision-free number.

*Platform:* React portal + on-prem MuleSoft + PostgreSQL ODS (master data + minting, ALL PII) + Mayan (docs) + Salesforce (process/case, NON-PII) + Keycloak (IdP). PII must never be stored in, transit, or render through Salesforce (Guyana data-sovereignty).

===================== NUMBERS & FORMS (NIS, from records) =====================
- NIS number format: A/B prefix + 7-digit base + check digit (prefix = A if rightmost base digit odd, B if even; Luhn-style check digit). Minted by the legacy procedure CHK_FOR_UPDATE over the counter table TB_NEXT_NEWNO.
- Employer Registration Number: 6-digit, same minting authority (ODS).
- Reference lookups to govern (the 11 legacy .TXT tables): COUNTRIES, DOCUMENTS_USED_FOR_VERIFICATION, INCOMING_DOCUMENTS_TO_NIS, INTERNAL_NIS_DEPARTMENTS, MARITAL_STATUS, NIS_LOCAL_OFFICES, OCCUPATION_CLASSIFICATIONS, REGIONS_OF_GUYANA, SECTOR_CODES, WARDS_DISTRICTS_IN_GUYANA, ILO_INDUSTRIAL_CLASSES.

===================== INTERFACES =====================
- Keycloak realm `nis`; clients: portal (PKCE), officer-pii-panel (PKCE), officer-console (SSO), mule (confidential), svc-sys-* (client-credentials); ~12 roles; token carries role + office claims.
- MuleSoft: one registration integration API (thin) — portal experience operations + backend adapters to ODS/Mayan/NIMS/shared-services; NO orchestration tier.
- ODS allocation: ODS POST /allocate {caseId} (idempotent on caseId) -> {number}; ODS POST /allocate/{caseId}:ack -> ledger ISSUED.

===================== DATA =====================
*Data-model note:* the ODS tables below reflect the LEGACY NIMS schema (the fold of the IP_*/ER_* tables). This is the MIGRATION SOURCE and the set of data that must be PRESERVED — NOT a prescribed ODS target. The ODS canonical schema is a design deliverable that MAY normalize/improve names, types, and structure, provided it preserves the data and the invariants (number format, one-number-per-person, PII residency). Treat legacy field lists as "must-carry", not "must-copy".
ODS (PostgreSQL, on-prem, PII):
- reg_person cluster (folds 12 legacy IP_* tables): reg_person, reg_person_address/_tin/_employer/_note/_selfemployed/_dependant/_change_name/_transfer.
- reg_employer cluster (folds 6 legacy ER_* tables): reg_employer(+basic/_basic2/_owner/_tin/_note).
- reg_identifier(identifier, type[NIS|EMPLOYER], person/employer ref, prefix, base, check_digit, issued_at).
- reg_counter(next_base) — locked FOR NO KEY UPDATE (NOT a SEQUENCE).
- reg_allocation_ledger(case_id UNIQUE, identifier, state[PENDING_ACK|ISSUED|REPLICATED|RECONCILED], requested_at, acked_at).
- reg_refdata(list_code, code, value, version); reg_audit.
Salesforce (NON-PII): Registration_Case__c (+ Verification_Item__c, Duplicate_Flag__c, allocation saga event) — opaque ODS refs only; 13 offices as territories/queues.

===================== BLOCKERS =====================
- GATE-P0: Phase-0 NIMS profiling gates the minter reference set + the coexistence minting model.
- BLK-04: RBAC full grant cells (needed for the full matrix — Phase 2). Phase-1 core role-gating is deny-by-default.
```
