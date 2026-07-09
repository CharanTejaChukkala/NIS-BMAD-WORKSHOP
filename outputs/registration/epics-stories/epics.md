---
stepsCompleted: [step-01, step-02, step-03, step-04]
inputDocuments:
  - outputs/registration/specs/spec-registration/SPEC.md
  - outputs/registration/specs/spec-registration/glossary.md
  - outputs/registration/prds/prd-NIS-BMAD-WORKSHOP-2026-07-09/prd.md
  - outputs/registration/architecture/architecture-NIS-BMAD-WORKSHOP-2026-07-09/ARCHITECTURE-SPINE.md
  - outputs/registration/architecture/architecture-NIS-BMAD-WORKSHOP-2026-07-09/Solution_Design.md
  - outputs/registration/architecture/architecture-NIS-BMAD-WORKSHOP-2026-07-09/Interface_Data_Design.md
  - outputs/registration/ux/ux-registration-2026-07-09/EXPERIENCE.md
  - outputs/registration/ux/ux-registration-2026-07-09/DESIGN.md
---

# NIS Registration Modernization - Epic Breakdown

## Overview

Complete epic and story breakdown for the NIS Registration capability, decomposing the PRD, UX design
contract, and architecture (spine + interface/data design) into implementable, vertically-sliced stories.
Phase 1 (MVP "close the transaction") is deep; J-SE / J-VC are light (Phase 3); enabling/Phase-0 work is
included because Phase 1 depends on it.

## Requirements Inventory

### Functional Requirements

**Accounts & access**
- FR-01: Bot/abuse mitigation on both account-creation forms.
- FR-02: Authentication via the shared Keycloak SSO (no bespoke login).
- FR-03: VC option surfaced only to existing NIS-number holders.

**Employer registration**
- FR-04: Complete employer registration online → auto-generated Employer Registration Number.
- FR-05: Real-time employer field validation (TIN, email, date, region/district).
- FR-06: New employer fields incl. Trade Name.
- FR-06a: Group / multi-branch employer registration (separate number vs sub-code).
- FR-07: Entity-type document checklist + block-on-incomplete submission.
- FR-08: Business-name + owner duplicate check before Records intake.
- FR-09: State-allowance employer carve-out (form + ID only).

**Employed-person registration & NIS number**
- FR-10: Online employed-person registration → auto-generated NIS number on sign-off.
- FR-11: NIS-number generation replicates legacy CHK_FOR_UPDATE exactly.
- FR-12: One NIS number per person for life (status change, never a new number).
- FR-13: Duplicate detection (name+DOB, +former name, +mother's name) before human review.
- FR-14: Bulk/CSV employee registration channel for employer HR.
- FR-15: Late-registration (>1yr) auto-routes to Compliance.
- FR-16: Lifetime self-service forms (replacement card, change of name/address).

**Self-employed registration (Phase 3 light)**
- FR-17: Compliance-first — bona-fide assessment before any number.
- FR-18: Accommodate unregistered trades & individual employers.
- FR-19: Self-employed contact fields (landline, cell, email).
- FR-20: Digital-or-print submission.

**Voluntary Contributor (Phase 3 light)**
- FR-21: VC eligibility verification (≥100 contributions, within 1 year).
- FR-22: VC routes directly to the General Manager.
- FR-23: VC outcome notices (Issue / Disallowance).

**Approval, case-tracking & document verification**
- FR-24: Digital persona-specific approval workflow. (Phase 2)
- FR-24a: Baseline approval queue & Records-Supervisor sign-off. (Phase 1)
- FR-25: Live case status/queue visibility.
- FR-26: SLA targets + escalation. (Phase 2)
- FR-27: Distinct automated vs human rejection types.
- FR-28: Digital document verification (evidence-scored). (Phase 2)
- FR-28a: Baseline manual verification at intake. (Phase 1)
- FR-29: Photo ID = identity-only; birth certificate = name proof.
- FR-30: Electronic cross-registry (once-only) TIN/business verification. (Phase 2)
- FR-31: Document storage rules (formats, size, retention).

**Reference data, credential & notifications**
- FR-32: Governed, versioned reference data (ISO 3166 for countries).
- FR-33: Unicode/UTF-8 + longer name fields (no legacy truncation).
- FR-34: Distinct, searchable alias / call-name field.
- FR-35: Digital NIS card / verifiable credential. (Phase 3)
- FR-36: Stage-based notifications with email fallback. (Phase 2)
- FR-37: Employer-notified-on-employee-number decision. (Phase 2)

**Access control**
- FR-38: Fully populated & enforced RBAC matrix. (Phase 2, needs G-2 grants)
- FR-38a: Core role-gating, deny-by-default. (Phase 1)

### NonFunctional Requirements

- NFR-01: Inclusion / assisted-digital & offline parity for every online-only journey.
- NFR-02: Security — OWASP authentication/automated-threat guidance; PII access-controlled per RBAC.
- NFR-03: **GO-LIVE BLOCKER** — legally reviewed Privacy Policy & Terms in force before go-live.
- NFR-04: **GO-LIVE BLOCKER** — GM digital-signature legal standing.
- NFR-05: Data-quality validation at point of capture (format, range, check-digit).
- NFR-06: Auditability — who/when/outcome on verification & approval.
- NFR-07: Interoperability via the shared once-only/API layer.
- NFR-08: All 13 offices have role-gated access under the chosen data architecture.
- NFR-09: Printed forms carry ISO document-control numbers + revision dates.
- NFR-10: Migration integrity — duplicate/suspense/invalid-number resolution + enrichment.
- NFR-11: **Data residency / sovereignty** — PII stays in Guyana; never stored in, transiting, or rendered by any system hosted abroad; non-PII may reside abroad. (NIS number is PII.)

### Additional Requirements

*(from ARCHITECTURE-SPINE.md AD-1..AD-20 + Interface_Data_Design.md — technical enablers Phase 1 depends on)*

- **AR-KEYCLOAK:** Keycloak realm `nis` — clients (portal, officer-pii-panel, officer-console SSO, mule, service clients), ~12 roles, token role/office claims (AD-18).
- **AR-ODS-MODEL:** PostgreSQL ODS schema — ~20 tables folding the 18 legacy `IP_*`/`ER_*` schemas (REG-DE-13..30) into `reg_person`/`reg_employer` clusters + `reg_identifier` + `reg_refdata`; UTF-8, extended lengths, alias (AD-3, FR-33/34).
- **AR-MINTER:** ODS minting service — `CHK_FOR_UPDATE` port (`reg_counter` `FOR NO KEY UPDATE`, check-digit, A/B prefix), `reg_allocation_ledger` (UNIQUE on case_id), idempotent allocation + durable issuance saga (AD-4/AD-14, REG-BR-4).
- **AR-MULE:** MuleSoft — one Experience API (~20 ops) + 6 System APIs (`sys-ods`/`mayan`/`nims`/`rules`/`notify`/`interop`, ~32 ops); **no Process tier** (AD-1/AD-19).
- **AR-SF-MODEL:** Salesforce non-PII object model (`Registration_Case__c` + `Verification_Item__c` + `Duplicate_Flag__c` + allocation saga event) + persona approval processes + queues/territory for 13 offices (AD-7/AD-17/AD-20).
- **AR-PII-PANEL:** Embedded on-prem PII panel — client-side fetch/write to ODS via MuleSoft, never Salesforce server-side (AD-20).
- **AR-NIMS:** NIMS coexistence — batch CSV import/export via `sys-nims`, origin-owns-until-migrated, ODS-ledger reconciliation with settlement clock, reversible cutover, no sunset before parity (AD-8/9/10/11).
- **AR-MAYAN:** Mayan EDMS document store integration (`sys-mayan`), verification flag (AD-2).
- **AR-DEPLOY:** Deployment trust zones — on-prem {MuleSoft, ODS, Mayan, NIMS}; cloud Salesforce; public React; cross-zone only via MuleSoft (AD-6).
- **AR-PHASE0:** Phase-0 data profiling (NIMS `TB_NEXT_NEWNO`, allocated-number distribution, duplicate/suspense counts) — decides the coexistence minting model (NIMS-stops-minting vs disjoint-bands fallback).

### UX Design Requirements

*(from EXPERIENCE.md + DESIGN.md — 38 screens, states, patterns, components)*

- UX-DR1: **React public portal — 22 screens** (P-01..P-22): shell/account, employer wizard (P-07..P-12), employee wizard (P-13..P-16), confirmation/tracking/notifications (P-17..P-19), insured-person self-service (P-20/21), help/legal/error (P-22).
- UX-DR2: **Salesforce officer console — 11 screens** (O-01..O-11): home, queue, case detail (chrome), doc-verify, duplicate-review, sign-off, issuance, reject, reassign, SE-compliance (light), reports.
- UX-DR3: **Embedded on-prem PII panel — 5 views** (D-01..D-05): PII view, PII edit, document viewer, duplicate compare, credential/number view.
- UX-DR4: **Screen × State coverage matrix** — every screen must implement its applicable states (Load/Empty/OK/FErr/SysErr/Off/Block/Dup/Modal); stories deliver testable ACs per applicable state (success AND failure).
- UX-DR5: **Error/validation/notification patterns** — inline field markers + form-level error summary (validation); toast (transient success); inline banner (persistent system/status/offline/duplicate); modal (consequential confirmations only). Never a popup for field validation.
- UX-DR6: **Reusable components** — multi-step wizard/stepper, document-upload+checklist, bulk-CSV results table, case-status timeline, status chip, embedded PII panel, duplicate-review compare, sign-off confirmation modal, error-summary, toast, banner, empty-state.
- UX-DR7: **Accessibility floor — WCAG 2.1 AA** — full keyboard, screen-reader labelling, focus management, `aria-live`/`aria-invalid`/`aria-describedby`, error-by-text-not-colour, full Unicode name rendering, low-bandwidth/assisted-digital mode.
- UX-DR8: **Visual identity** — DESIGN.md baseline tokens are placeholders **deferred to NIS brand / a Guyana government design system**; theme via tokens (rebrand = token swap). `[BLOCKED on NIS brand]`

### Blockers & Dependencies

*Stable IDs so any story can cite its blocker (e.g. "BLOCKED: BLK-05"). Hard blockers cannot be closed by
building; the story may be built but not accepted/launched until cleared.*

**Hard blockers**
- **BLK-01** (NFR-03) — legally reviewed Privacy Policy & Terms not in force. Owner: NIS legal. Blocks: **go-live** (all portal journeys).
- **BLK-02** (NFR-04) — GM digital-signature legal standing undecided. Owner: GM office / legal. Blocks: certificate-signature build + go-live.
- **BLK-03** (OD-1) — foreign-national / illegal-entrant handling **PENDING FROM CLIENT**. Owner: NIS mgmt/legal. Blocks: foreign-national sub-path of J-EE (Guyanese-national reg proceeds).
- **BLK-04** (G-2) — RBAC grant cells (role×action×type) not delivered. Owner: NIS. Blocks: FR-38 full RBAC (FR-38a core deny-by-default proceeds).
- **BLK-05** (OD-9) — digital-credential format & legal weight undecided. Owner: NIS/legal/architect. Blocks: FR-35 digital credential.

**Phase-0 gate**
- **GATE-P0** (AR-PHASE0) — profile NIMS `TB_NEXT_NEWNO` + allocated-number distribution + duplicate/suspense counts. Blocks: coexistence minting model (NIMS-stops-minting vs disjoint-bands fallback) + migration sizing (NFR-10) + AR-NIMS story finalization + **Story 1.6** (legacy reference number-set for minter validation).

**Go-live readiness gate (milestone, not a build story)**
- **GATE-GOLIVE** — owns the go-live blockers BLK-01 (Privacy Policy), BLK-02 (GM digital signature) and NFR-03/NFR-04. Feature stories may be built and demoed, but **no production launch** until GATE-GOLIVE clears. Owner: PM + NIS legal.

**Soft blockers (build behind config/flag; ACs finalized later)**
- **SOFT-01** (UX-DR8) — visual identity deferred to NIS brand / Guyana gov design system. Blocks: final theming (build on tokens; rebrand = token swap).
- **SOFT-02** — SLA durations (FR-26), document size/retention limits (FR-31), employer-notify rule (FR-37): config/policy values TBC with NIS.
- **SOFT-03** (FR-05/NFR-05) — exact per-field validation rules & lengths (from `REG-DE-13..30`) to confirm for precise validation ACs.

**Dependency (sequencing risk, not a blocker)**
- **DEP-01** — shared cross-cutting services (auth/interop/rules/MDM/notify/RBAC) delivered by the cross-cutting programme; if late, integration stories stall.

**Cleared / available (recorded so they're not re-raised)**
- 13-office list, occupation/sector code lists, card layout, reference-list content — available in NIS client docs (incorporate).
- OD-7 (VC eligibility window) — resolved: 1 year.

### FR Coverage Map

- FR-01 → Epic 1 (bot mitigation on account creation)
- FR-02 → Epic 1 (Keycloak SSO)
- FR-03 → Epic 8 (VC gated to existing holders)
- FR-04, FR-05, FR-06, FR-06a, FR-09 → Epic 2 (employer registration + fields + carve-out)
- FR-07 → Epic 2 / Epic 5 (entity-type checklist at capture; document capability)
- FR-08 → Epic 2 / Epic 4 (business+owner duplicate check / officer review)
- FR-14 → Epic 2 (employer bulk-CSV)
- FR-10, FR-15 → Epic 3 (employed-person registration; late-reg routing)
- FR-11 → Epic 1 (CHK_FOR_UPDATE minter)
- FR-12 → Epic 1 / Epic 3 (one-number-per-person logic + status-change branch)
- FR-13 → Epic 3 / Epic 4 (duplicate detection / officer review)
- FR-29 → Epic 3 / Epic 4 (birth-cert=name, photo-ID=identity)
- FR-24a, FR-25, FR-27, FR-28a → Epic 4 (baseline officer workflow + tracking + rejection types + manual verify)
- FR-25, FR-31, FR-36 → Epic 5 (case tracking, document storage, stage notifications)
- FR-32, FR-33, FR-34, FR-38a → Epic 1 (reference data, Unicode names, alias, core RBAC)
- FR-16 → Epic 8 (lifetime self-service — P3)
- FR-17, FR-18, FR-19, FR-20 → Epic 8 (self-employed — P3)
- FR-21, FR-22, FR-23 → Epic 8 (voluntary contributor — P3)
- FR-35 → Epic 8 (digital credential — P3)
- FR-24, FR-26, FR-28, FR-30, FR-37, FR-38 → Epic 7 (verify & instrument — P2)
- **NFRs:** NFR-02/05/06/11 → Epic 1 (security, data-quality, audit, PII residency, cross-cutting) · NFR-01 → Epics 2–5 (assisted/offline per journey) · NFR-08 → Epic 1/4 (RBAC/territory) · NFR-10 → Epic 6 (migration) · NFR-07 → Epic 7 (once-only) · NFR-03/04 → Epics 2–4 (go-live blockers) · NFR-09 → Epic 5 (doc control)
- **AR-*:** AR-KEYCLOAK/ODS-MODEL/MINTER/MULE/SF-MODEL/PHASE0 → Epic 1 · AR-PII-PANEL → Epic 4 · AR-NIMS → Epic 6 · AR-MAYAN → Epic 5 · AR-DEPLOY → Epic 1
- **UX-DR1..8** → across Epics 2–5 (screens/states/patterns/components/a11y); UX-DR8 brand tokens → Epic 1 (theming foundation)
- **NFR verification** (data-residency negative test, WCAG AA, low-bandwidth performance, saga/idempotency E2E) → Epic 9 (gates Phase-1 acceptance)

## Epic List

### Epic 1: Foundation — Identity, Data Core & Number Issuance *(Phase 0/1 enabler; standalone)*
Stand up the shared substrate every journey needs: Keycloak SSO (deny-by-default core RBAC), the ODS
canonical data model (person/employer folding the 18 legacy schemas, Unicode + alias, governed reference
data incl. ISO 3166), the CHK_FOR_UPDATE minting service (gapless counter + idempotent allocation ledger +
durable saga), the MuleSoft Experience/System API + Salesforce case-model scaffolding, and Phase-0 NIMS
profiling (GATE-P0). *Outcome:* a person/employer can be authenticated, represented, and issued a valid,
collision-free number — the capability all journeys call.
**FRs covered:** FR-01, FR-02, FR-11, FR-12, FR-32, FR-33, FR-34, FR-38a · **NFR:** 02, 05, 06, 08, 11 · **AR:** KEYCLOAK, ODS-MODEL, MINTER, MULE, SF-MODEL, DEPLOY, PHASE0 · **Gate:** GATE-P0

### Epic 2: Employer Registration (J-ER) *(Phase 1)*
An employer registers its business online — real-time validation, Trade Name & group/branch, entity-type
document checklist with block-on-incomplete, business-name+owner duplicate check, bulk-CSV employee upload,
and the state-allowance carve-out — and, after officer sign-off (Epic 4), receives an Employer Number.
Screens P-01..P-12. *Outcome:* an employer completes registration online without an office visit.
**FRs covered:** FR-04, FR-05, FR-06, FR-06a, FR-07, FR-08, FR-09, FR-14

### Epic 3: Employed-Person Registration (J-EE) *(Phase 1)*
An employed person registers online (self- or employer-initiated), with Unicode name + alias, duplicate
detection, one-number-per-person (status-change branch, not a new number), birth-cert-as-name-proof, and
late-registration routing to Compliance; on sign-off (Epic 4) receives a lifetime NIS number. Screens
P-13..P-16. *Outcome:* an employed person gets their NIS number online.
**FRs covered:** FR-10, FR-12, FR-13, FR-15, FR-29

### Epic 4: Officer Review, Approval & Issuance (J-OFF) *(Phase 1)*
An officer works one consolidated Salesforce console: queue/route, the embedded on-prem PII panel (AD-20),
baseline manual document verification, duplicate-verdict review, and the persona-appropriate **sign-off
that is the sole trigger** for the ODS to mint the number (officer-gated), with distinct automated vs human
rejection. Screens O-01..O-09, D-01..D-05. *Outcome:* cases are adjudicated and numbers issued safely.
**FRs covered:** FR-24a, FR-25, FR-27, FR-28a (+ consumes FR-08/13/29)

### Epic 5: Documents, Case Tracking & Notifications *(Phase 1; cross-journey)*
The shared applicant-experience capability: document upload against the checklist into Mayan with storage
rules, the applicant case-status timeline, and automated stage notifications (received/verified/approved/
issued) with email fallback. *Outcome:* applicants can supply documents, see progress, and be kept informed.
**FRs covered:** FR-25, FR-31, FR-36 (+ FR-07 capability) · **NFR:** 09 · **AR:** MAYAN

### Epic 6: NIMS Coexistence & Migration *(Phase 0→1)*
Run NIMS and the ODS in parallel safely: CSV import/export via `sys-nims`, origin-owns-until-migrated sync,
ODS-ledger reconciliation with a settlement clock, reversible cutover, migration with duplicate/suspense/
invalid-number resolution — no NIMS sunset before proven parity. *Outcome:* the legacy system is retired
without corrupting the system of record. **Depends on GATE-P0** (minting model).
**FRs covered:** — (enabler) · **NFR:** 10 · **AR:** NIMS

### Epic 7: Verify & Instrument *(Phase 2 — light/outline)*
Automate and instrument the Phase-1 baselines: digital document verification (evidence-scored), once-only
cross-registry TIN/business verification, the full digital persona-specific approval workflow, SLA targets +
escalation, full notifications, and the full enforced RBAC matrix (needs BLK-04/G-2).
**FRs covered:** FR-24, FR-26, FR-28, FR-30, FR-37, FR-38 · **NFR:** 07

### Epic 8: Self-Employed, Voluntary Contributor & Digital Credential *(Phase 3 — light/outline)*
The remaining personas and the credential: self-employed compliance-first registration, voluntary-
contributor (existing-holder + GM approval), the digital NIS card/verifiable credential, and insured-person
lifetime self-service forms. Several items blocked (BLK-03 foreign-national, BLK-05 credential format).
**FRs covered:** FR-03, FR-16, FR-17, FR-18, FR-19, FR-20, FR-21, FR-22, FR-23, FR-35

### Epic 9: Quality & NFR Verification *(cross-cutting; gates Phase-1 acceptance)*
Executable verification of the NFR invariants feature ACs assert — data-residency negative test, WCAG 2.1 AA, low-bandwidth performance, and the end-to-end issuance-saga/idempotency harness. A feature story is "done" only when the relevant Epic-9 checks pass.
**FRs covered:** — (verifies NFR-01/02/11 and AD-4/5/14/20)

---

<!-- Story metadata: each story ends with **Refs:** Screens · APIs · SF objects · ODS tables · States (from the Screen×State matrix) · Traces (FR/AD/touchpoint) · Blockers. States list is the completeness contract — dev writes a test per state. -->
> **Party-review amendments (2026-07-09):** 5 findings folded in — (1) GATE-P0 dependency on Story 1.6; (2) cross-epic saga *spans* marked on Stories 2.8/3.6 ↔ 4.5/4.6; (3) **Epic 9 Quality & NFR Verification** added; (4) **GATE-GOLIVE** milestone added to the Blockers register; (5) Story 3.8 duplicate false-positive disambiguation added.

## Epic 1: Foundation — Identity, Data Core & Number Issuance

Stand up the shared substrate (identity, data, minting) all journeys call.

### Story 1.1: Keycloak realm, clients & SSO

As an NIS platform,
I want a single Keycloak identity provider with clients for every surface,
So that applicants and officers authenticate once and every service trusts one token.

**Acceptance Criteria:**
**Given** the `nis` realm with clients (portal, officer-pii-panel, officer-console, mule, svc-sys-*)
**When** an applicant signs in from the portal **Then** an OIDC Authorization-Code+PKCE flow issues a short-lived access token carrying role + office claims
**And** the officer console obtains SSO via OIDC/SAML federation
**And** service-to-service calls use the client-credentials grant
**And** no NIS component stores a password of record.

**Refs:** APIs: (Keycloak endpoints) · Traces: FR-02, AR-KEYCLOAK, AD-18 · States: n/a (platform)

### Story 1.2: Deny-by-default RBAC enforcement across tiers

As NIS,
I want role checks enforced independently at every tier, defaulting closed,
So that a permission gap never exposes PII or an unauthorised action.

**Acceptance Criteria:**
**Given** a Keycloak token with roles/office
**When** a request hits React, MuleSoft, Salesforce, or the ODS **Then** each tier authorises from the token independently and **denies any action/field lacking an explicit grant**
**And** because the full grant matrix is deferred (BLK-04), Phase-1 core role-gating fails closed
**And** unauthorised access is logged (audit).

**Refs:** Traces: FR-38a, AD-13, NFR-02 · Blockers: BLK-04 (full matrix later) · States: SysErr(403)

### Story 1.3: Bot/abuse mitigation on account creation

As NIS,
I want automated abuse controls on the create-account forms,
So that bulk fraudulent accounts can't be scripted.

**Acceptance Criteria:**
**Given** the employer and insured-person create-account forms (P-02)
**When** account creation is attempted **Then** a bot challenge (CAPTCHA/risk) must pass on **both** forms
**And** submissions beyond a configured rate are challenged/blocked
**And** the control is applied consistently (no form without it).

**Refs:** Screens: P-02 · Traces: FR-01, REG-01 · States: FErr, SysErr · Blockers: SOFT (thresholds TBD)

### Story 1.4: ODS canonical person & employer data model

As NIS,
I want the canonical person/employer model in the ODS,
So that all PII lives in one governed in-country store with modern names.

**Acceptance Criteria:**
**Given** the ODS PostgreSQL schema
**When** it is provisioned **Then** `reg_person`/`reg_employer` clusters exist, folding the 18 legacy `IP_*`/`ER_*` schemas (REG-DE-13..30) field-for-field
**And** name fields are UTF-8 and extended-length (no legacy 20/15 truncation) with a searchable `alias`
**And** capture-time validation (format/range) is enforced (draft records allowed).

**Refs:** ODS: reg_person(+children), reg_employer(+children) · Traces: FR-33, FR-34, NFR-05, AR-ODS-MODEL, AD-3, REG-DE-13..30 · Blockers: SOFT-03 (exact field rules)

### Story 1.5: Governed reference data

As NIS,
I want governed, versioned reference lists,
So that pick-lists are standards-aligned and drift-free.

**Acceptance Criteria:**
**Given** `reg_refdata`
**When** a form requests a list **Then** `GET /reference/{list}` returns a versioned list; countries conform to **ISO 3166**
**And** the 11 legacy lookups (REG-DE-1..11) are loaded and owned/versioned
**And** office/occupation/sector lists are incorporated from NIS client docs.

**Refs:** APIs: `GET /reference/{list}`, sys-ods · ODS: reg_refdata · Traces: FR-32, REG-DE-1..11

### Story 1.6: NIS/Employer number minting service (CHK_FOR_UPDATE port)

As NIS,
I want the legacy number algorithm ported exactly into the ODS,
So that new numbers are valid, gapless, and collision-free.

**Acceptance Criteria:**
**Given** `reg_counter` (single row) and the allocation service
**When** a number is allocated **Then** the counter is taken under `SELECT … FOR NO KEY UPDATE`, the check digit (Luhn-style) and A/B prefix are computed exactly per REG-BR-4, and the number matches the legacy output for the same sequence
**And** a reference test-set of legacy numbers validates byte-for-byte
**And** no other component can compute or assign a number.

**Refs:** ODS: reg_counter, reg_identifier · APIs: sys-ods `POST /allocate` · Traces: FR-11, AR-MINTER, AD-4, REG-BR-4 · **Depends: GATE-P0** (legacy reference number-set comes from Phase-0 profiling — cannot validate byte-for-byte without it)

### Story 1.7: Idempotent allocation & durable issuance saga

As NIS,
I want allocation to be idempotent and survive partial failure,
So that a number is never minted twice or orphaned across the cloud↔on-prem hop.

**Acceptance Criteria:**
**Given** `reg_allocation_ledger` with UNIQUE `case_id`
**When** `POST /allocate` is called with a `case_id` **Then** a first call mints and records `PENDING_ACK`; a retry with the same `case_id` returns the **same** number (no second mint)
**When** Salesforce acknowledges **Then** `POST /allocate/{case}:ack` advances the ledger to `ISSUED`
**When** the ack leg fails **Then** the ledger outbox re-drives to completion; no committed case lacks an `ISSUED` entry.

**Refs:** ODS: reg_allocation_ledger · APIs: sys-ods `POST /allocate`, `:ack` · Traces: AD-4, AD-14 · States: SysErr(retry/saga)

### Story 1.8: One-number-per-person resolution

As NIS,
I want existing persons detected before minting,
So that a status change reuses the number instead of issuing a new one.

**Acceptance Criteria:**
**Given** a registration for a person who already holds a NIS number
**When** the record is resolved **Then** the system detects the existing person and **branches to status-change** (updates the existing record), never mints a new number
**And** a genuinely new person proceeds to allocation.

**Refs:** ODS: reg_person, reg_identifier · Traces: FR-12, REG-EXP-039 · States: Dup(existing→status-change)

### Story 1.9: MuleSoft Experience + System API scaffolding

As the platform,
I want the MuleSoft API tiers scaffolded with no orchestration tier,
So that every cross-system call has one governed path.

**Acceptance Criteria:**
**Given** MuleSoft on-prem
**When** APIs are deployed **Then** one Experience API (portal/panel) + one System API per backend (sys-ods/mayan/nims/rules/notify/interop) exist, each validating the Keycloak token
**And** **no Process/orchestration tier** exists (Salesforce orchestrates)
**And** a canonical error envelope is returned to all callers.

**Refs:** APIs: Experience + 6 System APIs · Traces: AR-MULE, AD-1, AD-19

### Story 1.10: Salesforce case-model scaffolding (non-PII)

As NIS,
I want the Salesforce process objects that hold no PII,
So that the officer console can orchestrate cases while PII stays in Guyana.

**Acceptance Criteria:**
**Given** the Salesforce org
**When** objects are created **Then** `Registration_Case__c` (+ `Verification_Item__c`, `Duplicate_Flag__c`, allocation saga event) exist with **only non-PII fields** (case_id, type, office, status, opaque ODS ref, approver, timestamps)
**And** no name/DOB/TIN/address field exists on any object
**And** 13 offices are modelled as territories + queues with sharing rules.

**Refs:** SF: Registration_Case__c + children · Traces: AR-SF-MODEL, AD-17, AD-20, AD-7, NFR-08

### Story 1.11: Phase-0 NIMS profiling & minting-model decision

As the programme,
I want NIMS profiled before we commit the coexistence design,
So that the minting model is chosen on data, not assumption.

**Acceptance Criteria:**
**Given** access to NIMS (or extracts)
**When** profiling runs **Then** the current `TB_NEXT_NEWNO`, the allocated-number distribution, and duplicate/suspense/invalid counts are reported
**And** the coexistence minting model is decided (NIMS-stops-minting target, else disjoint-bands fallback)
**And** the migration is sized. **This gate (GATE-P0) unblocks Epic 6.**

**Refs:** Traces: AR-PHASE0, GATE-P0, NFR-10, OD-8

## Epic 2: Employer Registration (J-ER)

### Story 2.1: Employer account & sign-in
As an employer, I want to create an account and sign in, So that I can register my business online.
**Acceptance Criteria:** **Given** the portal **When** I create an account **Then** Keycloak sign-up completes with a bot challenge (Story 1.3) **And** I can sign in/reset via Keycloak **And** invalid credentials show the Keycloak error; session expiry re-auths preserving my draft.
**Refs:** Screens: P-01/02/03/04 · Traces: FR-01, FR-02, T-ER1, AD-18 · States: OK, FErr, SysErr, Modal(session)

### Story 2.2: Employer business details capture + real-time validation
As an employer, I want to enter my business details with instant validation, So that errors are caught before submission.
**Acceptance Criteria:** **Given** P-07 **When** I enter legal name, **Trade Name**, entity type, TIN, business-reg/incorporation no., district/industry/sector **Then** TIN/email/date/region validate on blur with inline markers + error summary **And** entity type drives the later document checklist **And** group/multi-branch is supported per the confirmed rule (BLK-none; from client docs) **And** the draft autosaves to the ODS (PII path).
**Refs:** Screens: P-07 · APIs: `PATCH /registrations/{id}`, sys-ods · ODS: reg_employer · Traces: FR-04/05/06/06a, T-ER2 · States: Load, OK, FErr, SysErr, Off, Block

### Story 2.3: Employer contact & address
As an employer, I want to provide contact and address details, So that NIS can reach me.
**Acceptance Criteria:** **Given** P-08 **When** I enter contact person, telephone, email, address(es) **Then** fields validate inline **And** the draft autosaves **And** offline submission is queued.
**Refs:** Screens: P-08 · ODS: reg_employer_basic · Traces: FR-04, T-ER2 · States: OK, FErr, SysErr, Off

### Story 2.4: Employer document checklist, upload & block-on-incomplete
As an employer, I want a document checklist that blocks submission until complete, So that my application isn't rejected for missing papers.
**Acceptance Criteria:** **Given** P-11 with the entity-type checklist (REG-BR-2) **When** I upload a document **Then** accepted formats/size (PDF/JPG/PNG ≤5MB) are enforced with per-file inline errors **And** each item shows missing/uploaded **And** submit stays disabled with reasons until mandatory docs are present **And** the state-allowance carve-out requires form+ID only.
**Refs:** Screens: P-11 · APIs: `POST /registrations/{id}/documents`, sys-mayan · Traces: FR-07, FR-09, REG-BR-2, T-ER2 · States: OK, FErr(file), Block, Off, SysErr

### Story 2.5: Employer bulk-CSV employee upload
As an employer HR user, I want to upload my employees by CSV, So that I don't enter them one by one.
**Acceptance Criteria:** **Given** P-09/P-10 **When** I upload a CSV **Then** a template is available, columns are mapped, and per-row pass/fail is reported **And** valid rows create employee draft records (partial-accept) **And** malformed rows are listed without failing the batch.
**Refs:** Screens: P-09/P-10 · APIs: `POST /registrations/{id}/employees:bulk`, job status · ODS: reg_person(draft) · Traces: FR-14, REG-EXP-065, T-ER2 · States: Load, OK, FErr(row), SysErr, Off

### Story 2.6: Employer review, submit & Case creation
As an employer, I want to review and submit, So that my registration enters processing.
**Acceptance Criteria:** **Given** P-12 **When** I review the summary, accept Privacy/Terms, and submit **Then** an error summary blocks submit if anything is incomplete **And** on submit a `Registration_Case__c` (Channel=portal, Type=employer) is created referencing the ODS draft **And** I get a confirmation with a case reference **And** submission is durably accepted if Salesforce is briefly unavailable (queued).
**Refs:** Screens: P-12/P-17 · APIs: `POST /registrations/{id}/submit` · SF: Registration_Case__c · Traces: FR-04, NFR-03(consent), T-ER2 · States: OK, Block, FErr, SysErr, Off(queued), Modal(confirm)

### Story 2.7: Business-name + owner duplicate check
As NIS, I want employer duplicates flagged before intake, So that duplicate employer records aren't created.
**Acceptance Criteria:** **Given** a submitted employer case **When** intake runs **Then** `sys-ods POST /duplicate-check` matches business-name+owner and returns a **non-PII verdict** to Salesforce as a `Duplicate_Flag__c` **And** a possible match is surfaced to the officer (Epic 4), reversible.
**Refs:** APIs: sys-ods `/duplicate-check` · SF: Duplicate_Flag__c · Traces: FR-08, REG-EXP-062, T-ER2 · States: Dup

### Story 2.8: Employer Number issuance & notification (on approval)
As an employer, I want my Employer Number after approval, So that I'm officially registered.
**Acceptance Criteria:** **Given** officer sign-off (Epic 4) **When** the ODS mints the Employer Number **Then** the Case flips to Registered (number stored in ODS, not Salesforce) **And** I'm notified and can view the number via the portal/credential view **And** a GM-signed certificate is generated (subject to BLK-02).
**Refs:** Screens: P-18/D-05 · Traces: FR-04, AD-20, T-ER4 · Blockers: BLK-02 (GM signature) · States: OK, SysErr · **Spans: Epic 4 (4.5/4.6)** — the employer-number issuance is one cross-epic transaction (the saga); tested **end-to-end** via Story 9.4, not in isolation

## Epic 3: Employed-Person Registration (J-EE)

### Story 3.1: Employee account & sign-in
As an employed person, I want an account, So that I can register for my NIS number.
**Acceptance Criteria:** **Given** the portal **When** I sign up **Then** Keycloak + bot challenge complete **And** sign-in/reset work **And** session expiry preserves my draft.
**Refs:** Screens: P-02/03/04 · Traces: FR-01/02, T-EE1, AD-18 · States: OK, FErr, SysErr, Modal(session)

### Story 3.2: Employee personal details (Unicode + alias) + validation
As an employed person, I want to enter my details with my name spelled correctly, So that my record is accurate.
**Acceptance Criteria:** **Given** P-13 **When** I enter full name (accents/hyphens render correctly), alias/call-name, DOB, sex, mother's & maiden name, place/country of birth, marital status, occupation **Then** fields validate inline **And** a >20-char accented surname is stored and displayed without truncation **And** the draft autosaves to the ODS.
**Refs:** Screens: P-13 · ODS: reg_person · Traces: FR-33, FR-34, FR-05, REG-05, T-EE2 · States: Load, OK, FErr, SysErr, Off, Block

### Story 3.3: Employee identity & documents
As an employed person, I want to submit my ID and birth certificate, So that my identity and name are verified.
**Acceptance Criteria:** **Given** P-14 **When** I select an ID type and upload birth certificate + photo ID **Then** the birth certificate is treated as name proof and photo ID as identity-only **And** file format/size validate **And** the checklist blocks submit until complete.
**Refs:** Screens: P-14 · APIs: documents/sys-mayan · Traces: FR-29, REG-BR-2, REG-EXP-038, T-EE2 · States: OK, FErr(file), Block, Off

### Story 3.4: Employer link
As an employed person, I want to link my employer, So that my contributions attach correctly.
**Acceptance Criteria:** **Given** P-15 **When** I enter/look up my employer registration number **Then** it validates against `reg_employer` **And** an unknown number shows an inline error with guidance.
**Refs:** Screens: P-15 · ODS: reg_person_employer · Traces: FR-10, T-EE2 · States: Load, OK, FErr, Empty, SysErr

### Story 3.5: Duplicate detection at submit
As NIS, I want person duplicates flagged, So that one person doesn't get two numbers.
**Acceptance Criteria:** **Given** a submitted employee case **When** `sys-ods /duplicate-check` runs on name+DOB (+former name, +mother's name) **Then** a possible match returns a non-PII verdict before Records-Clerk review **And** it is surfaced to the officer, reversible.
**Refs:** APIs: sys-ods `/duplicate-check` · SF: Duplicate_Flag__c · Traces: FR-13, REG-EXP-065, T-EE2 · States: Dup

### Story 3.6: Review, submit & NIS number issuance
As an employed person, I want to submit and receive my NIS number, So that I'm registered for life.
**Acceptance Criteria:** **Given** P-16 **When** I submit **Then** a Case is created; if I'm an existing person it branches to status-change (Story 1.8) not a new number **And** on officer sign-off the ODS mints my lifetime NIS number **And** I and my employer are notified.
**Refs:** Screens: P-16/P-17 · Traces: FR-10, FR-12, T-EE2/T-EE4 · States: OK, Block, FErr, SysErr, Off, Dup, Modal · **Spans: Epic 4 (4.5/4.6)** — NIS-number issuance is one cross-epic transaction (the saga); tested **end-to-end** via Story 9.4

### Story 3.7: Late-registration routing to Compliance
As NIS, I want late registrations routed to Compliance, So that they're properly assessed.
**Acceptance Criteria:** **Given** an employee whose employment start is >1 year prior **When** the case is created **Then** it auto-routes to a Compliance Inspector queue (not straight to issuance) **And** backdated-liability calculation is a Contributions concern (flagged, out of scope here).
**Refs:** SF: Registration_Case__c(routing) · Traces: FR-15, REG-EXP-065, T-OFF1

### Story 3.8: Duplicate false-positive disambiguation
As an officer, I want to distinguish two genuinely different people who share name + DOB, So that neither is wrongly merged nor denied their own number.
**Acceptance Criteria:** **Given** a duplicate verdict where the applicant is NOT the existing person (same name+DOB — common in sugar-belt/mining areas, per the knowledge graph) **When** I review in the panel (D-04) **Then** I can disambiguate using additional data (alias/call-name, mother's maiden name, place of birth, documents) **And** on a confirmed override both distinct persons proceed to their own numbers (no merge, no false status-change) **And** the override + reason is audited.
**Refs:** Screens: O-05/D-04 · ODS: reg_person(alias) · Traces: FR-13, FR-34 (alias as disambiguator), FR-12, NFR-06 · States: Dup, OK, Modal(override confirm)

## Epic 4: Officer Review, Approval & Issuance (J-OFF)

### Story 4.1: Officer queue & routing
As an officer, I want a work queue filtered to my office, So that I process the right cases in order.
**Acceptance Criteria:** **Given** O-01/O-02 **When** I open my queue **Then** cases are filtered by territory/office/type/status with SLA-breach alerts **And** an empty queue shows an empty state **And** I can open/assign a case.
**Refs:** Screens: O-01/O-02 · SF: Registration_Case__c, queues/territory · Traces: FR-25, AD-7, T-OFF1 · States: Load, Empty, OK, FErr(filter), SysErr

### Story 4.2: Case detail with embedded on-prem PII panel
As an officer, I want to see the applicant's details inside my console without PII leaving Guyana, So that I can review compliantly.
**Acceptance Criteria:** **Given** O-03 (non-PII chrome) **When** I open a case **Then** the embedded on-prem panel (D-01) fetches PII **client-side** from the ODS via MuleSoft using my Keycloak token — never through Salesforce servers **And** if the on-prem fetch fails the panel shows its own error (chrome stays usable) **And** no PII is written to any Salesforce field/log.
**Refs:** Screens: O-03/D-01 · APIs: `GET /persons/{ref}` (client-side) · Traces: AD-20, AR-PII-PANEL, T-OFF1 · States: Load, OK, SysErr(on-prem fetch)

### Story 4.3: Baseline manual document verification
As an officer, I want to verify documents and record the outcome, So that identity/name are confirmed before issuance.
**Acceptance Criteria:** **Given** O-04 + the document viewer (D-03) **When** I review each required document **Then** I mark it verified/failed and the outcome is recorded (`Verification_Item__c` + Mayan flag) with who/when **And** a case cannot reach sign-off without a recorded verification outcome.
**Refs:** Screens: O-04/D-03 · SF: Verification_Item__c · APIs: sys-mayan · Traces: FR-28a, NFR-06, REG-07, T-OFF2 · States: OK, FErr, Block

### Story 4.4: Duplicate-verdict review
As an officer, I want to review a flagged duplicate, So that I don't create a duplicate record.
**Acceptance Criteria:** **Given** O-05 with a duplicate verdict **When** I choose compare **Then** the panel (D-04) shows the candidate's PII side-by-side (client-side) **And** I resolve the flag (dismiss/confirm) — a confirmed duplicate blocks new-number issuance and routes to status-change.
**Refs:** Screens: O-05/D-04 · SF: Duplicate_Flag__c · Traces: FR-08, FR-13, T-OFF4 · States: Dup, OK, SysErr

### Story 4.5: Persona-appropriate sign-off → mint (officer-gated)
As a Records Supervisor (or the persona's authority), I want my sign-off to be the sole trigger for issuing a number, So that no number is minted without authority.
**Acceptance Criteria:** **Given** O-06 with verification complete and duplicates resolved **When** I sign off **Then** a confirmation modal states the effect ("issues a permanent number") **And** on confirm the gate emits a verifiable sign-off assertion; MuleSoft `sys-ods` validates it before minting (rejects any request lacking it) **And** no sign-off → no mint **And** the persona chain is respected (Records Supervisor / Inspector→Senior(GT)→Chief / GM-for-VC).
**Refs:** Screens: O-06 · APIs: sys-ods `/allocate` · Traces: FR-24a, AD-5, REG-PROC-7, T-OFF4 · States: OK, Block(preconditions), Modal(confirm), SysErr

### Story 4.6: Issuance confirmation & saga completion
As an officer, I want confirmation the number issued reliably, So that I trust the record.
**Acceptance Criteria:** **Given** sign-off triggered allocation **When** the ODS returns the number **Then** the Case flips to Registered and acknowledges (ledger→ISSUED) **And** if the leg fails the saga re-drives (Story 1.7) and the officer sees a pending/retry state, never a duplicate number **And** the credential/certificate dispatch is initiated.
**Refs:** Screens: O-07 · Traces: AD-14, T-OFF4 · States: OK, SysErr(mint-failed→retry) · **Completes: Stories 2.8 / 3.6** (issuance transaction end-to-end); E2E + idempotency test in Story 9.4

### Story 4.7: Reject / request more information
As an officer, I want to reject or ask for more info with a reason, So that applicants can correct issues.
**Acceptance Criteria:** **Given** O-08 **When** I reject **Then** the workflow distinguishes an **automated** non-permanent rejection (system duplicate) from a **human** rejection (incomplete/failed) with a reason **And** a confirmation modal precedes commit **And** the applicant is notified with the reason.
**Refs:** Screens: O-08 · SF: Registration_Case__c(RejectionType/Reason) · Traces: FR-27, REG-EXP-062/063, T-OFF4 · States: OK, FErr(reason), Modal

### Story 4.8: Reassign / escalate (Georgetown-only step)
As an officer, I want to escalate to Senior/Chief Inspector, So that the statutory chain is followed.
**Acceptance Criteria:** **Given** O-09 **When** a case needs the Senior Inspector step (Georgetown-only) **Then** it routes to the correct role/office **And** an escalation is recorded with a confirmation.
**Refs:** Screens: O-09 · Traces: REG-PROC-7, T-OFF1 · States: OK, Modal, SysErr

## Epic 5: Documents, Case Tracking & Notifications

### Story 5.1: Document capability (upload → Mayan) & checklist status
As an applicant, I want my uploaded documents stored and tracked against a checklist, So that I know what's outstanding.
**Acceptance Criteria:** **Given** the document component **When** I upload **Then** the file goes to Mayan via `sys-mayan`, referenced by opaque id in Salesforce, and the checklist item updates **And** verification flag round-trips Mayan↔Salesforce with audit (who/when).
**Refs:** APIs: documents, sys-mayan · SF: Verification_Item__c · Traces: FR-07, NFR-06, AR-MAYAN · States: OK, FErr, SysErr, Off

### Story 5.2: Document storage rules
As NIS, I want enforced storage rules, So that uploads are safe and bounded.
**Acceptance Criteria:** **Given** an upload **When** format/size are checked **Then** unsupported format or oversize is rejected inline **And** retention/versioning is applied per policy.
**Refs:** APIs: sys-mayan · Traces: FR-31 · Blockers: SOFT-02 (exact limits TBC) · States: FErr, OK

### Story 5.3: Applicant case-status timeline
As an applicant, I want to see where my registration stands, So that I'm not left guessing.
**Acceptance Criteria:** **Given** P-18 **When** I open my case **Then** a timeline shows received → documents verified → approved → number issued **And** "more info needed" is surfaced **And** an empty/loading/error state is handled.
**Refs:** Screens: P-18 · APIs: `GET /cases/{id}/status` · Traces: FR-25, T-ER3, T-EE… · States: Load, Empty, OK, SysErr

### Story 5.4: Stage notifications with fallback
As an applicant, I want to be notified at each stage, So that I know what's happening.
**Acceptance Criteria:** **Given** a stage transition **When** it occurs **Then** `sys-notify` sends a notification (received/verified/approved/issued) **And** an invalid email triggers a defined fallback **And** notifications appear in the portal log (P-19).
**Refs:** Screens: P-19 · APIs: sys-notify · Traces: FR-36, BM-10, T-ER4/T-EE4 · States: Load, Empty, OK

### Story 5.5: Employer-notified-of-employee-number *(config)*
As NIS, I want the confirmed employer-notification behaviour, So that employers learn of a new employee's number per policy.
**Acceptance Criteria:** **Given** an employee number issued **When** the policy flag is set **Then** the employer is (or isn't) notified per the confirmed decision.
**Refs:** Traces: FR-37 · Blockers: SOFT-02 (decision TBC — build behind flag)

## Epic 6: NIMS Coexistence & Migration

*(All stories depend on GATE-P0 for the minting model.)*

### Story 6.1: NIMS → ODS CSV import
As the platform, I want to ingest NIMS CSV extracts into the ODS, So that legacy updates reflect in the new store.
**Acceptance Criteria:** **Given** a NIMS CSV drop **When** `sys-nims /import` runs **Then** rows are schema-validated and upserted into the ODS as NIMS-owned records **And** malformed rows are quarantined and reported.
**Refs:** APIs: sys-nims `/import` · Traces: AD-8, AD-10, NFR-10 · States: OK, FErr(row), SysErr

### Story 6.2: ODS → NIMS CSV export
As the platform, I want to export new-system records to NIMS, So that legacy downstream still sees ODS-minted numbers.
**Acceptance Criteria:** **Given** new records created in the new system **When** `sys-nims /export` runs **Then** a CSV of new records (with ODS-minted numbers) is produced for NIMS import **And** exports are idempotent/traceable.
**Refs:** APIs: sys-nims `/export` · Traces: AD-10 · States: OK, SysErr

### Story 6.3: Origin-owns sync & ownership flip
As NIS, I want each record owned by one system until migrated, So that edits never conflict.
**Acceptance Criteria:** **Given** coexistence **When** a record exists **Then** the creating system is its sole authoritative writer; the other holds a read-only replica **And** batch migration flips ownership NIMS→ODS.
**Refs:** Traces: AD-10 · States: n/a (data process)

### Story 6.4: Ledger reconciliation with settlement clock
As NIS, I want reconciliation that distinguishes lag from loss, So that parity isn't falsely breached nightly.
**Acceptance Criteria:** **Given** the ODS allocation ledger **When** reconciliation runs **Then** a record/number is "lagged" within the settlement window and only "orphaned" if it misses ack past the window **And** every number traces to an ODS (or pre-cutover NIMS) issue.
**Refs:** APIs: sys-ods `/ledger`, sys-nims `/reconcile` · ODS: reg_allocation_ledger · Traces: AD-11 · States: SysErr(orphan alert)

### Story 6.5: Legacy migration & integrity
As NIS, I want legacy records migrated with quality resolution, So that the new store is trustworthy.
**Acceptance Criteria:** **Given** the profiled legacy data (GATE-P0) **When** migration runs **Then** records migrate with duplicate/suspense/invalid-number resolution and enrichment of incomplete records, flagged not silently altered **And** a reconciliation report proves counts.
**Refs:** Traces: NFR-10, OD-8, GATE-P0 · States: report

### Story 6.6: Reversible cutover control
As NIS, I want cutover to be reversible until parity, So that we never strand the system of record.
**Acceptance Criteria:** **Given** dual-run **When** cutover proceeds **Then** a rollback path is retained and NIMS is not decommissioned until number/record parity is proven and the settlement window closed.
**Refs:** Traces: AD-11 · Blockers: depends GATE-P0

## Epic 7: Verify & Instrument *(Phase 2 — outline; stories detailed when scheduled)*

- **Story 7.1** Digital document verification (evidence-scored, replaces manual) — FR-28 (evidence standard TBD, GPG45-style).
- **Story 7.2** Once-only cross-registry TIN/business verification — FR-30, sys-interop, BM-02, NFR-07.
- **Story 7.3** Full digital persona-specific approval workflow (instruments the baseline) — FR-24.
- **Story 7.4** SLA targets + escalation on breach — FR-26 (durations TBD, SOFT-02).
- **Story 7.5** Full enforced RBAC grant matrix — FR-38 — **BLOCKED: BLK-04 (grant cells)**.
- **Story 7.6** Full notification design + employer-notify finalization — FR-36/37.

## Epic 8: Self-Employed, Voluntary Contributor & Digital Credential *(Phase 3 — outline)*

- **Story 8.1** Self-employed registration (insured-person account, Self-Employed=Yes) — FR-17/18/19/20; compliance-first (Story 8.2).
- **Story 8.2** Compliance bona-fide assessment BEFORE any number (O-10) — FR-17, REG-EXP-029.
- **Story 8.3** Voluntary Contributor — existing-holder sign-in + eligibility (≥100/1yr) + GM approval + notices — FR-03/21/22/23.
- **Story 8.4** Digital NIS card / verifiable credential — FR-35 — **BLOCKED: BLK-05 (format/legal weight)**.
- **Story 8.5** Insured-person lifetime self-service (replacement card / change of name/address) — FR-16 (P-20/21).
- **Story 8.6** Foreign-national / illegal-entrant registration path — **BLOCKED: BLK-03 (PENDING FROM CLIENT)**.

## Epic 9: Quality & NFR Verification *(cross-cutting; gates Phase-1 acceptance)*

Executable verification of the non-functional invariants that feature ACs assert but don't themselves test.
A Phase-1 feature story is "done" only when the relevant Epic-9 checks pass.

### Story 9.1: Data-residency negative test (PII never transits Salesforce)
As NIS, I want an automated test that fails if any PII reaches Salesforce, So that the sovereignty law is **provably** enforced, not merely asserted.
**Acceptance Criteria:** **Given** the officer console + on-prem PII panel **When** a case is worked end-to-end **Then** a CI/network assertion confirms **no PII** appears in any Salesforce-bound payload, field, or log **And** the panel's PII fetch originates client-side from the on-prem gateway (never a Salesforce server-side/Apex/External-Object path) **And** introducing a server-side PII path fails the build.
**Refs:** Traces: NFR-11, AD-20 · Verifies: Story 4.2 · Type: negative/network test

### Story 9.2: Accessibility conformance (WCAG 2.1 AA)
As NIS, I want a11y verification across all screens and their states, So that the government accessibility floor is met on failure paths too.
**Acceptance Criteria:** **Given** the 38 screens and their state variants (UX coverage matrix) **When** a11y checks run **Then** keyboard operability, screen-reader labelling, focus management, aria-live/aria-invalid, and non-colour error identification pass **And** accented/Unicode names render correctly **And** error/empty/loading states are covered, not only happy paths.
**Refs:** Traces: NFR-01, UX-DR4/5/7 · Verifies: Epics 2–5 · Blockers: SOFT-01 (final brand for contrast)

### Story 9.3: Performance of client-side PII fetch & portal (low-bandwidth)
As an officer/applicant on Guyana connectivity, I want acceptable performance, So that the console and portal are usable in the field.
**Acceptance Criteria:** **Given** representative bandwidth/latency **When** an officer opens a case (chrome + on-prem panel fetch) and an applicant loads the portal **Then** load/interaction times meet targets (TBD with NIS) **And** the panel fetch degrades gracefully (loading/timeout states) **And** low-bandwidth/assisted mode is exercised.
**Refs:** Traces: NFR-01, AD-20 · Verifies: Story 4.2 · Blockers: SOFT-02 (targets TBD)

### Story 9.4: End-to-end issuance saga & idempotency harness
As NIS, I want an automated harness for the cross-epic issuance transaction, So that officer-gated minting is proven safe under failure.
**Acceptance Criteria:** **Given** the full path submit→verify→sign-off→mint→ack **When** the harness runs **Then** it proves: no number without a valid sign-off (AD-5); exactly one number per case under retry/duplicate-request (idempotency, AD-4); no orphaned number when the ack leg fails (saga re-drive, AD-14); and a mint-failure surfaces a retry state, never a duplicate.
**Refs:** Traces: AD-4, AD-5, AD-14 · Verifies: Stories 1.6/1.7, 2.8, 3.6, 4.5/4.6 · Type: E2E
