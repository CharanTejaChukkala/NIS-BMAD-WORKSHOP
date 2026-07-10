# NIS Registration — Interface & Data Design (Phase 1)

**Author:** Winston — System Architect
**Date:** 2026-07-09
**Status:** Draft for review
**Companion to:** `ARCHITECTURE-SPINE.md` (AD-1…AD-20), `Solution_Design.md`
**Consumes:** `../ux/ux-registration-2026-07-09/EXPERIENCE.md` (38 screens), `../specs/spec-registration/SPEC.md`
**Grounded in:** knowledge-graph data nodes `REG-DE-13…30` (legacy `IP_*`/`ER_*`), `REG-DE-1…11` (reference), `REG-BR-4` (`CHK_FOR_UPDATE`), touchpoints `T-*`, processes `P_*`.

> Detailed interface & data substrate for the epics/stories. Obeys the spine: MuleSoft = one Experience API
> tier + one System API per backend, **no Process tier** (AD-19); Salesforce orchestrates over **non-PII**
> case state (AD-17/AD-20); **ODS is the sole minter** and holds all PII (AD-4/AD-20); everything crosses
> only through MuleSoft (AD-1). Where this differs from the spine, the spine wins.

---

## 0. Counts at a glance
- **Experience API:** ~20 operations (portal + officer PII panel, role-scoped — one tier per AD-19).
- **System APIs:** 6 (`sys-ods`, `sys-mayan`, `sys-nims`, `sys-rules`, `sys-notify`, `sys-interop`) ≈ **32 operations**.
- **Salesforce objects:** 5 custom + approval processes + queues + 1 platform event.
- **ODS tables:** ~20 (8 canonical entities folded from 18 legacy tables + counter + allocation ledger + refdata + audit).
- **Keycloak:** 1 realm, ~6 clients, ~12 roles.

---

## 1. Who calls what (recap, AD-1/17/19/20)
- **React portal** and **officer PII panel** (browser, in Guyana) → **Experience API** (bearer Keycloak token). The PII panel's calls are **client-side** (AD-20).
- **Salesforce** (orchestrator, AD-17) → **System APIs directly** (no Process tier). Carries only non-PII + the sign-off assertion.
- **Experience API** composes/forwards to **System APIs**. **System APIs** are the sole adapters to ODS / Mayan / NIMS / rules / notify / interop.
- **No** `sys-auth` / `sys-rbac` — identity & roles are **Keycloak** (AD-18).

---

## 2. API catalogue

### 2.1 Experience API (browser-facing; role-scoped; ~20 ops)
*Consumed by React portal (applicant/employer roles) and the officer PII panel (officer roles). RBAC per Keycloak claim (AD-13). PII responses served only to in-country officer/applicant sessions (AD-20).*

| Method & path | Purpose | Screen(s) | PII? |
|---|---|---|---|
| `GET /metadata/forms/{type}` | Field defs + validation rules for React to render (types: employer, employed, self-employed, vc) | P-07..P-16 | no |
| `GET /reference/{list}` | Reference lists (countries[ISO3166], regions, districts, wards, occupations, sectors, ILO-classes, marital-status, id-types, entity-types) | forms | no |
| `POST /registrations` | Create a draft registration (returns case_id + ODS draft ref) | P-06/07/13 | yes (to ODS) |
| `GET /registrations/{id}` | Load a draft/registration | P-05/dashboards | yes |
| `PATCH /registrations/{id}` | Update draft fields (autosave) | wizard steps | yes |
| `POST /registrations/{id}/submit` | Submit → creates/updates Salesforce Case | P-12/P-16 | no (triggers) |
| `POST /registrations/{id}/documents` | Upload a document → Mayan | P-11/P-14 | yes (doc) |
| `GET /documents/{docRef}` | Retrieve document (stream) | P-11/D-03 | yes |
| `DELETE /registrations/{id}/documents/{docRef}` | Remove a draft document | P-11/P-14 | yes |
| `POST /registrations/{id}/employees:bulk` | Employer bulk-CSV employee upload (async job) | P-10 | yes |
| `GET /registrations/{id}/employees:bulk/{jobId}` | Bulk validation results (per-row pass/fail) | P-10 | partial |
| `GET /me/registrations` | Applicant dashboard list + status | P-05 | minimal |
| `GET /cases/{caseId}/status` | Case status timeline (applicant view) | P-18 | no |
| `GET /me/notifications` | Notifications list | P-19 | no |
| `GET /persons/{ref}` · `PUT /persons/{ref}` | Officer PII view / edit (panel) | D-01/D-02 | yes |
| `GET /employers/{ref}` · `PUT /employers/{ref}` | Officer employer PII view / edit (panel) | D-01/D-02 | yes |
| `GET /cases/{caseId}/duplicates` | Duplicate candidate comparison (panel) | D-04 | yes |
| `POST /persons/{ref}/self-service` | Card replacement / change of address / name (R400F13/F23/F23A) | P-20/P-21 | yes |
| `GET /credentials/{ref}` | Issued credential / number view (panel) | D-05 | yes |

### 2.2 System APIs (~32 ops)

**`sys-ods`** (PostgreSQL MDM + minter + PII; the only adapter to the ODS):
| Op | Purpose | Rule |
|---|---|---|
| `POST /persons` / `PATCH /persons/{id}` / `GET /persons/{id}` | Person master CRUD (draft→registered) | AD-3, PII |
| `POST /employers` / `PATCH` / `GET` | Employer master CRUD | AD-3 |
| `POST /allocate` | **Mint** NIS/Employer number — **idempotent on `case_id`** (UNIQUE), `FOR NO KEY UPDATE` counter, check-digit + A/B prefix; writes ledger `PENDING_ACK` | AD-4/AD-14, REG-BR-4 |
| `POST /allocate/{case_id}:ack` | Advance ledger to `ISSUED` on Salesforce ack | AD-14 |
| `POST /duplicate-check` | name+DOB / business-name+owner match → **non-PII verdict** | FR-13, REG-EXP-062 |
| `GET/POST /reference/*` | Governed reference data (versioned; ISO 3166) | FR-32, REG-DE-1..11 |
| `GET /ledger/{case_id}` | Allocation ledger state (reconciliation) | AD-11 |

**`sys-mayan`** (documents): `POST /documents`, `GET /documents/{id}`, `PATCH /documents/{id}` (verification flag), `GET /documents/{id}/metadata`.
**`sys-nims`** (CSV batch, AD-8): `POST /import` (ingest NIMS CSV → ODS), `GET /export` (ODS→CSV for NIMS), `GET /reconcile` (parity feed vs ledger, AD-11).
**`sys-rules`** (BM-05): `POST /evaluate` (VC eligibility ≥100/1yr; thresholds).
**`sys-notify`** (BM-10): `POST /notify` (stage notifications, email fallback).
**`sys-interop`** (BM-02, once-only): `POST /verify/tin`, `POST /verify/business-registration`.

### 2.3 Orchestration note
Salesforce (Flows/Apex) calls `sys-*` **directly** for process steps — e.g. on sign-off it calls `sys-ods POST /allocate` with the sign-off assertion (validated at `sys-ods`, AD-5), then `:ack` on receipt (saga, AD-14); it calls `sys-notify`, `sys-mayan` (verify flag), `sys-rules`. **No Process API** mediates (AD-19). PII is never in these calls except via the panel's own client-side path.

---

## 3. Salesforce object model (NON-PII only, AD-20)

**`Registration_Case__c`** — the process record. Fields (all non-PII):
`Name` (case ref), `Channel__c` (portal|console), `RegType__c` (employer|employed|self_employed|vc),
`Office__c`/territory, `Status__c` (Draft|Submitted|InVerification|DuplicateFlagged|Approved|Registered|Rejected),
`ODS_Ref__c` (opaque pointer to ODS person/employer record — **not** PII), `Employer_Number__c`/`NIS_Number__c`
**NOT stored** (PII → ODS; Case only knows "Registered"), `SLA_Due__c`, `Submitted_At__c`, `Approver__c` (User),
`RejectionType__c` (automated|human), `RejectionReasonCode__c`.

- **`Verification_Item__c`** (child) — per required document: `DocType__c`, `Status__c` (missing|uploaded|verified), `MayanRef__c` (opaque), `VerifiedBy__c`, `VerifiedAt__c`. Content is in Mayan, not here.
- **`Duplicate_Flag__c`** (child) — `Verdict__c` (none|possible), `CandidateRef__c` (opaque), `Resolved__c`, `ResolvedBy__c`. Non-PII.
- **`Allocation_Request__e`** (Platform Event) / **`Allocation_State__c`** — the issuance saga outbox: `CaseId__c`, `State__c` (PENDING_ACK|ISSUED), idempotency key = case id (AD-14).
- **Approval processes** — persona-specific chains (employed/employer via Inspector→Senior(GT)→Chief/Records Supervisor; VC→GM), modelled as Salesforce Approval Processes / Flows (REG-PROC-7, REG-EXP-061). **Queues + Territory** per the 13 offices (AD-7); sharing rules role/territory-driven.
- **No PII fields anywhere** — no name/DOB/TIN/address on any Salesforce object.

---

## 4. ODS physical data model (PostgreSQL — on-prem, PII + minter)

*Folds the 18 legacy `IP_*`/`ER_*` tables (`REG-DE-13…30`) into the canonical entities (S-6). UTF-8, extended
lengths (no legacy 20/15 truncation, FR-33), alias field (FR-34). Full legacy field lists carried in
`REG-DE-13…30`; key columns below.*

**Person cluster** (`reg_person` folds IP_MASTER/IP_BASIC/IP_BASIC2 + sub-tables):
- `reg_person` (`person_id` PK, `nis_number` [null until issued], `surname`, `first_name`, `middle_name`, `previous_name`, `alias_name`, `sex`, `date_of_birth`, `mother_name`, `mother_maiden_name`, `place_of_birth_code`, `nationality_code`, `marital_status_code`, `occupation_code`, `self_employed`, `voluntary_contributor`, `status` [draft|active|…], audit cols) — REG-DE-13/14/15.
- children: `reg_person_address`, `reg_person_tin`, `reg_person_employer` (person↔regno), `reg_person_note`, `reg_person_selfemployed`, `reg_person_dependant`, `reg_person_change_name`, `reg_person_transfer` — REG-DE-16..24.

**Employer cluster** (`reg_employer` folds ER_MASTER/ER_BASIC/2 + sub-tables):
- `reg_employer` (`regno` PK [allocated], `name`, `trade_name`, `district_code`, `region_code`, `status`) — REG-DE-25.
- children: `reg_employer_basic` (activity, industrial_code, sector_code, addresses, arrears, dates…), `reg_employer_basic2` (ownership_code, previous_owner, acquisition/incorporation dates), `reg_employer_owner`, `reg_employer_tin`, `reg_employer_note` — REG-DE-26..30.

**Identity & minting** (AD-4/AD-14, REG-BR-4):
- `reg_identifier` (`identifier` PK, `type` [NIS|EMPLOYER], `person_id`/`employer_regno`, `prefix`, `base`, `check_digit`, `issued_at`) — the minted numbers (PII).
- `reg_counter` (single row: `next_base`) — locked `FOR NO KEY UPDATE` on allocation (**not** a SEQUENCE — gapless).
- `reg_allocation_ledger` (`case_id` **UNIQUE** [idempotency], `identifier`, `state` [PENDING_ACK|ISSUED|REPLICATED|RECONCILED], `requested_at`, `acked_at`) — AD-4/11/14; reconciliation source of truth.

**Reference & governance:** `reg_refdata` (`list_code`, `code`, `value`, `version`) — the 11 lookups (REG-DE-1..11), ISO 3166 for countries (FR-32). `reg_audit` (who/when/what — NFR-06).

**Mastering (S-6b):** person/employer/identifier/refdata/counter/ledger → **ODS (mdm)**; `reg_document` metadata + `reg_credential` → **core** (on-prem); `reg_case` → **Salesforce (casemgmt)**; `reg_accessmatrix` → **Keycloak (authgw)**. Draft records live in ODS from capture (AD-20).

---

## 5. Keycloak (AD-18)

- **Realm:** `nis`.
- **Clients:** `portal` (public, Auth Code + PKCE), `officer-pii-panel` (public, PKCE), `officer-console` (Salesforce SSO — OIDC/SAML), `mule` (confidential — token validation), `svc-sys-*` (confidential, client-credentials for service-to-service).
- **Roles (→ RBAC / `reg_accessmatrix`, AD-13):** `applicant`, `employer_admin`, `records_clerk`, `records_officer`, `records_supervisor`, `inspector`, `senior_inspector_gt`, `chief_inspector`, `office_manager`, `general_manager`, `compliance_inspector`, `sys_admin`.
- **Token claims:** roles + `office`/`territory` (drives Salesforce territory + ODS row access). Deny-by-default enforcement at each tier (AD-13).

---

## 6. Key interaction sequences

- **Issuance (saga, AD-14):** SF sign-off → `sys-ods POST /allocate` (assertion validated AD-5; counter locked; ledger PENDING_ACK) → number returned → SF persists status Registered + `POST /allocate/{case}:ack` → ledger ISSUED. Retry via ledger outbox; idempotent on case_id (no double-mint).
- **Duplicate check:** SF/portal → `sys-ods POST /duplicate-check` → **non-PII verdict** → Salesforce `Duplicate_Flag__c`; officer compares PII in panel (D-04).
- **Document verify:** panel upload → `sys-mayan`; officer verify → `Verification_Item__c.Status=verified` + `sys-mayan PATCH` flag (REG-07).
- **Once-only:** submit → `sys-interop /verify/tin` + `/verify/business-registration` (BM-02).
- **NIMS coexistence (AD-8/9/10/11):** nightly `sys-nims /export` (ODS→CSV, new records) and `/import` (NIMS→ODS, existing updates); `sys-ods GET /ledger` + `sys-nims /reconcile` prove parity (settlement clock).

---

## 7. Traceability & open items
- **Screens → APIs:** every Experience-API op cites its screen(s) (§2.1); the officer PII panel ops are the AD-20 client-side path.
- **Legacy → ODS:** every ODS table cites its `REG-DE-*` origin; field-for-field carry preserved.
- **Open (to firm during stories / with NIS):** exact field lengths & validation rules per field (from `REG-DE-13..30` + FR-05); RBAC grant cells (G-2, REG-EXP-043); `metadata/forms` source of truth (config vs rules engine); Salesforce↔ODS opaque-ref scheme; bulk-CSV template columns; digital-credential format (OD-9).
