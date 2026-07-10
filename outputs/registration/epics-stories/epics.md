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

### Epic 10: Platform & Operations *(kickoff-readiness; enables all)*
The operational substrate discovered too late if unowned: explicit logout & session policy on every surface (Keycloak session termination — critical on shared office machines), environments & CI/CD with the on-prem↔cloud connectivity prerequisites (firewall/CORS for the PII panel), monitoring/alerting for the async machinery (stuck saga, failed CSV, orphaned reconciliation), an on-prem audit-log viewer (the read side of NFR-06), user/role administration for the 13 offices, and ODS/Mayan backup + tested restore + DR — in-country (sovereignty applies to backups).
**FRs covered:** — (operationalizes NFR-02/06/08/11; enables all integration stories)

### Epic 11: BMAD Sprint 1 *(tracked separately at requester's preference)*
The Salesforce case-model configuration layer every persona epic depends on — `Registration_Case__c`/`Verification_Item__c`/`Duplicate_Flag__c` fields, Record Types & validation rules; the two-profile + stacked-permission-set RBAC model; the Role Hierarchy for reporting/escalation visibility; Custom Metadata Types for SLA/status-transition/rejection-reason config; Global picklist value sets; the PostgreSQL on-premises infrastructure story (provisioning/HA/connection-pooling/hardening) that the ODS instance itself needs and that nothing else owns; and a UX design story for the NIS officer "backend" admin console that surfaces all of the above (config-value editing + RBAC assignment) as an actual screen instead of raw Salesforce Setup. Depends on REG-FND-01/02/10 (Foundation) but is tracked as its own epic rather than folded into Foundation, so it can be pulled into sprint planning as a standalone unit.
**FRs covered:** FR-38a (core role-gating, Salesforce tier) · **NFR:** 02, 06, 11 · **AR:** SF-MODEL (config layer)

---

## Stories — authoritative manifest (see `jira/` folder)

> The individual, **self-contained, Jira-ready** story files live in `jira/<epic>/` — one file per story plus an
> `_EPIC.md` context file per epic. **Export from there.** Each summary leads with the technology/team; all
> detail (interfaces, screens, states, the real NIS form codes, and acceptance criteria) lives in each file's
> Description (no separate AC field, matching the `GNP1-531` Jira export). **Target Jira project: `GNP1`**
> (Guyana-NIS Phase 1). Label `NISPHASE-1`.
>
> **Amendments applied (2026-07-09):** party-review (GATE-P0 dep on the minter; cross-epic saga spans; Epic 9
> added; GATE-GOLIVE milestone; false-positive-duplicate story) and coverage gap-fill (portal shell P-06;
> help/legal/error P-22; assisted-digital/offline channel; GATE-GOLIVE go-live-readiness item; token
> normalization). **ODS data-model caveat:** legacy NIMS `IP_*`/`ER_*` fields are the *migration source /
> data to preserve*, **not** the prescribed ODS target — the ODS canonical schema may normalize/improve,
> preserving data + invariants.
>
> Coverage (re-verified): FR-01…38 + FR-06a/24a/28a/38a · NFR-01…11 · screens P-01…22, O-01…10, D-01…05 ·
> blockers BLK-01…05, GATE-P0, GATE-GOLIVE, SOFT-01…03 — all traceable to a story.

### Epic 1 — Foundation *(jira/foundation/ — 12 stories)*
| Story | Summary |
|---|---|
| REG-FND-01 | Security \| Keycloak realm, clients, roles & SSO |
| REG-FND-02 | Security \| Deny-by-default RBAC enforcement across all tiers |
| REG-FND-03 | React \| Bot/abuse mitigation on account-creation forms |
| REG-FND-04 | ODS \| Canonical person & employer data model (fold 18 legacy schemas) |
| REG-FND-05 | ODS \| Governed reference data (ISO 3166 + 11 legacy lookups) |
| REG-FND-06 | ODS \| Number minting service — CHK_FOR_UPDATE port (gapless, check-digit) |
| REG-FND-07 | ODS \| Idempotent allocation & durable issuance saga (ledger) |
| REG-FND-08 | ODS \| One-number-per-person resolution (status-change branch) |
| REG-FND-09 | Mule \| Registration integration API scaffolding (no orchestration tier) |
| REG-FND-10 | Salesforce \| Registration_Case__c scaffolding (non-PII) + territory/queues |
| REG-FND-11 | Data \| Phase-0 NIMS profiling & minting-model decision (GATE-P0) |
| REG-FND-UX1 | UX \| Account-creation (P-02) & bot-challenge screen — design & states |

### Epic 2 — Employer Registration (J-ER) *(jira/employer/ — 12 stories)*
| Story | Summary |
|---|---|
| REG-ER-UX1 | UX \| Employer registration wizard — screen, interaction & state design |
| REG-ER-UX2 | UX \| Employer bulk-CSV upload — screen & results/error-state design |
| REG-ER-01 | React \| Employer account creation & sign-in via Keycloak |
| REG-ER-02 | React \| Employer business details capture with real-time validation |
| REG-ER-03 | React \| Employer contact & address capture |
| REG-ER-04 | React \| Employer document checklist, upload & block-on-incomplete |
| REG-ER-05 | React \| Employer bulk-CSV employee upload with validation results |
| REG-ER-06 | React \| Employer review, consent, submit & confirmation |
| REG-ER-07 | Mule \| Registration integration API (employer) |
| REG-ER-08 | Salesforce \| Registration_Case__c (employer) + approval + queues + duplicate flag |
| REG-ER-09 | ODS \| reg_employer schema (fold ER_* tables) + capture-time validation |
| REG-ER-10 | Salesforce \| State-allowance employer carve-out (form + ID only) |

### Epic 3 — Employed-Person Registration (J-EE) *(jira/employed-person/ — 9 stories)*
| Story | Summary |
|---|---|
| REG-EE-UX1 | UX \| Employed-person registration wizard — screen, interaction & state design |
| REG-EE-01 | React \| Employee account creation & sign-in via Keycloak |
| REG-EE-02 | React \| Employee personal details capture (Unicode + alias) with validation |
| REG-EE-03 | React \| Employee identity & document capture (birth-cert = name proof) |
| REG-EE-04 | React \| Employer link (validate employer registration number) |
| REG-EE-05 | React \| Employee review, submit & NIS-number confirmation |
| REG-EE-06 | Mule \| Registration integration API (employee) — submit, duplicate-check & allocate |
| REG-EE-07 | Salesforce \| Registration_Case__c (employee) + approval + late-reg routing + duplicate flag |
| REG-EE-08 | ODS \| reg_person capture, duplicate-check & status-change branch |

### Epic 4 — Officer Review, Approval & Issuance (J-OFF) *(jira/officer/ — 13 stories)*
| Story | Summary |
|---|---|
| REG-OFF-UX1 | UX \| Officer console & on-prem PII panel — screen, interaction & state design |
| REG-OFF-01 | Salesforce \| Officer queue, routing & case-detail chrome (non-PII) |
| REG-OFF-02 | React \| On-prem PII panel — client-side PII view & edit (embedded in console) |
| REG-OFF-03 | React \| On-prem PII panel — document viewer & duplicate compare |
| REG-OFF-04 | Salesforce \| Baseline manual document verification (gate precondition) |
| REG-OFF-05 | Salesforce \| Duplicate-verdict review & false-positive disambiguation |
| REG-OFF-06 | Salesforce \| Persona-appropriate sign-off → ODS mint (officer-gated) |
| REG-OFF-07 | Salesforce \| Issuance confirmation, saga ack & mint-failure handling |
| REG-OFF-08 | Salesforce \| Reject / request-more-info (automated vs human) |
| REG-OFF-09 | Salesforce \| Reassign / escalate (Senior/Chief Inspector, Georgetown-only) |
| REG-OFF-10 | Salesforce \| Physical Social Security Card (R400F6) production & dispatch tracking |
| REG-OFF-11 | Mule \| On-premises PII-panel data adapter (sys-ods/sys-mayan facing) |
| REG-OFF-12 | DevOps \| On-premises network & runtime topology (ENet MuleSoft/ODS, officer-panel connectivity) |

### Epic 5 — Documents, Case Tracking & Notifications *(jira/documents-tracking-notifications/ — 10 stories)*
| Story | Summary |
|---|---|
| REG-DOC-UX1 | UX \| Tracking, notifications & document-upload — screen & state design |
| REG-DOC-UX2 | UX \| Portal shell, help & assisted-digital screens — design & states |
| REG-DOC-01 | React \| Shared document-upload component + checklist |
| REG-DOC-02 | React \| Applicant case-status timeline |
| REG-DOC-03 | React \| Applicant notifications view |
| REG-DOC-04 | Mule \| Documents (Mayan) & notifications (notify) integration |
| REG-DOC-05 | Salesforce \| Verification items, notification triggers & case-status data |
| REG-DOC-06 | React \| Portal shell — landing, registration-type select & dashboard |
| REG-DOC-07 | React \| Portal help, assisted-digital info & legal/error pages |
| REG-DOC-08 | Programme \| Assisted-digital & offline-parity channel (no user excluded) |
| REG-DOC-09 | Mule \| Notification & certificate generation (R400F2/R400F2A/VC notices) — on-prem, PII-safe |

### Epic 6 — NIMS Coexistence & Migration *(jira/nims-coexistence/ — 4 stories)*
| Story | Summary |
|---|---|
| REG-NIMS-01 | Mule \| sys-nims CSV import/export & reconciliation feed |
| REG-NIMS-02 | ODS \| Origin-owns sync + ledger reconciliation with settlement clock |
| REG-NIMS-03 | Data \| Legacy migration & number-quality integrity resolution |
| REG-NIMS-04 | Programme \| Reversible cutover control (no sunset before parity) |

### Epic 7 — Verify & Instrument *(Phase 2; jira/verify-instrument/ — 6 stories)*
| Story | Summary |
|---|---|
| REG-VI-01 | Salesforce \| Digital document verification (evidence-scored) |
| REG-VI-02 | Mule \| Once-only cross-registry TIN & business-registration verification |
| REG-VI-03 | Salesforce \| Full digital persona-specific approval workflow |
| REG-VI-04 | Salesforce \| SLA targets & escalation on breach |
| REG-VI-05 | Security \| Full enforced RBAC grant matrix |
| REG-VI-06 | Salesforce \| Full notification design & employer-notify finalization |

### Epic 8 — Self-Employed, Voluntary Contributor & Digital Credential *(Phase 3; jira/selfemployed-vc-credential/ — 7 stories)*
| Story | Summary |
|---|---|
| REG-SEVC-UX1 | UX \| Self-employed & Voluntary-Contributor screens — design & states |
| REG-SEVC-01 | React \| Self-employed registration capture (compliance-first) |
| REG-SEVC-02 | Salesforce \| Compliance bona-fide assessment BEFORE any number |
| REG-SEVC-03 | Salesforce \| Voluntary Contributor — eligibility + direct-to-GM approval |
| REG-SEVC-04 | Salesforce \| Digital NIS card / verifiable credential |
| REG-SEVC-05 | React \| Lifetime self-service (replacement card, change of name/address) |
| REG-SEVC-06 | Programme \| Foreign-national / illegal-entrant registration path |

### Epic 9 — Quality & NFR Verification *(jira/quality-nfr/ — 5 stories)*
| Story | Summary |
|---|---|
| REG-QA-01 | QA \| Data-residency negative test — PII never transits Salesforce |
| REG-QA-02 | QA \| Accessibility conformance (WCAG 2.1 AA) across screens & states |
| REG-QA-03 | QA \| Performance — client-side PII fetch & portal under low bandwidth |
| REG-QA-04 | QA \| End-to-end issuance-saga & idempotency test harness |
| REG-QA-05 | Programme \| Go-live readiness gate (GATE-GOLIVE) — legal & compliance sign-off |

### Epic 10 — Platform & Operations *(jira/platform-ops/ — 6 stories; kickoff-readiness)*
| Story | Summary |
|---|---|
| REG-OPS-01 | Security \| Explicit logout & session policy (portal, officer console, PII panel) |
| REG-OPS-02 | DevOps \| Environments (DEV→TEST→UAT→PROD), CI/CD & on-prem↔cloud connectivity |
| REG-OPS-03 | DevOps \| Monitoring & alerting — saga, NIMS sync, reconciliation, auth |
| REG-OPS-04 | React \| Audit-log viewer — search who/when/what (on-prem, admin-gated) |
| REG-OPS-05 | Security \| User & role administration — onboard/offboard officers, roles & office |
| REG-OPS-06 | Data \| ODS & Mayan backup, tested restore & DR — in-country |

### Epic 11 — BMAD Sprint 1 *(jira/bmad-sprint-1/ — 7 stories; tracked separately)*
| Story | Summary |
|---|---|
| REG-CFG-01 | Salesforce \| Registration object model — fields, record types & validation rules |
| REG-CFG-02 | Salesforce \| Profiles & permission sets — org-wide role access model |
| REG-CFG-03 | Salesforce \| Role hierarchy — reporting & escalation visibility |
| REG-CFG-04 | Salesforce \| Custom Metadata Types — registration workflow configuration tables |
| REG-CFG-05 | Salesforce \| Global picklist value sets — shared enumerations across the case model |
| REG-CFG-06 | Data \| PostgreSQL on-premises infrastructure — provisioning, HA & hardening |
| REG-CFG-UX1 | UX \| NIS officer backend admin console — screen, interaction & state design |

> **Kickoff-readiness amendments (2026-07-09):** Epic 10 added after the readiness sweep (logout/session,
> environments/CI-CD + PII-panel connectivity, monitoring, audit viewer, user admin, backup/DR); Sign-out
> affordance + draft-expiry folded into REG-DOC-06/UX2; browser-support matrix added to REG-DOC-UX2.
> Remaining kickoff conditions (external): NIMS access for GATE-P0; legal chase for GATE-GOLIVE
> (BLK-01/02); NIS inputs (RBAC grants BLK-04, brand SOFT-01, client-doc lists).

> **Flow-audit amendments (2026-07-09, pre-kickoff):** traced the employer/employee flow from the knowledge
> graph end-to-end. Fixed: (1) **classification correction** — Compliance District / Industry / Sector codes
> are OFFICER-assigned per the legacy "FOR OFFICIAL USE ONLY" flow (REG-PROC-6), not applicant inputs;
> applicant supplies a business-activity description (REG-ER-02/UX1, REG-OFF-04, EXPERIENCE.md updated).
> (2) **REG-DOC-09** added — notification/certificate generation service (R400F2 etc.), on-prem, PII-safe
> (was asserted in ACs, built by nobody). (3) **REG-OFF-10** added — physical card (R400F6) production &
> dispatch tracking (Dispatch Clerk flow, REG-PROC-8/REG-ACT-12). (4) React app scaffold folded into
> REG-DOC-06; entityTypes/ID-types lists into REG-FND-05; employer duplicate-match ownership pinned to
> REG-ER-09.

**Totals:** 11 epics · 92 stories · 103 files in `jira/`.

> **Config-layer amendment (2026-07-10, step 1):** added REG-OFF-11..17 to Epic 4 (Salesforce object model/
> validation rules, profiles & permission sets, role hierarchy, Custom Metadata Types, Global picklist
> value sets, and 2 MuleSoft/DevOps on-premises stories) — cross-checked against the client's confirmed TDD
> Part 2/7. All RBAC content is [PROVISIONAL] pending NIS's Role & Access Matrix (gap G-2/GAP-REG-002).
>
> **Re-scope + Postgres-infra amendment (2026-07-10, step 2):** the object model, profiles/permission sets,
> role hierarchy, CMT and Global-picklist stories (previously REG-OFF-11..15) moved to Epic 1 as
> **REG-FND-12..16**, plus a new **REG-FND-17** (PostgreSQL on-premises instance-provisioning/HA/pooling/
> hardening — nothing previously owned this, distinct from REG-FND-04's logical schema and REG-OFF-12's
> network path). The Mule PII-panel adapter and on-prem network topology stayed in Epic 4 and were
> renumbered **REG-OFF-11/12** (were REG-OFF-16/17) to close the gap.
>
> **Dedicated epic amendment (2026-07-10, step 3):** at the requester's preference, the 6 stories from step 2
> moved OUT of Epic 1 into a new, separately-tracked **Epic 11 — BMAD Sprint 1** (`jira/bmad-sprint-1/`,
> **REG-CFG-01..06**) so they can be pulled into sprint planning as their own unit, distinct from Foundation's
> identity/data-core substrate even though the dependency (REG-FND-01/02/10) still points into Foundation.
> Net effect across steps 1-3: epic count 10→11 (+1 new epic file); story count unchanged at 91 (the 6
> stories only moved and were renumbered, not duplicated).
>
> **Epic rename + UX addition (2026-07-10, step 4):** the epic was renamed from "Platform Configuration:
> Case-Model Security & Data Infrastructure" to **BMAD Sprint 1** (folder `jira/platform-config/` →
> `jira/bmad-sprint-1/`) at the requester's preference. **REG-CFG-UX1** (new) was then added — a UX design
> story for a NIS officer "backend" admin console (config-value + RBAC administration screens, `ADM-*`,
> net-new relative to the 38-screen `EXPERIENCE.md` inventory). Design-only: no companion build story exists
> yet for it. Net effect: epic count unchanged at 11; story count 91→92; file count 102→103.
