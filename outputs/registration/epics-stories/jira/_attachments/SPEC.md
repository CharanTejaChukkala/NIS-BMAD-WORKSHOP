---
id: SPEC-registration
companions:
  - glossary.md
  - ../../architecture/architecture-NIS-BMAD-WORKSHOP-2026-07-09/ARCHITECTURE-SPINE.md
  - ../../architecture/architecture-NIS-BMAD-WORKSHOP-2026-07-09/Solution_Design.md
sources:
  - ../../prds/prd-NIS-BMAD-WORKSHOP-2026-07-09/prd.md
  - ../../Registration_BRD.md
  - ../../Registration_AsIs_ToBe_Analysis.md
---

> **Canonical contract.** This SPEC and the files in `companions:` are the complete, preservation-validated
> contract for what to build, test, and validate. The architecture spine (adopted companion) holds the
> binding technical invariants as `AD-1…AD-16`; constraints below cite them. Source documents in
> frontmatter are for traceability only.

# NIS Registration Modernization

## Why

A **mandate**, a **pain**, and an **opportunity** at once. NIS registration is the front door to Guyana's
entire social-insurance scheme — no contribution, benefit, or entitlement exists without it — yet today it
runs on paper forms, a 40-year-old back-office system (NIMS), and an online portal that only creates login
accounts and registers no one. This forces office visits, hides case progress, and has accumulated a
system-of-record with duplicate, suspense, and invalid identity numbers. This work replaces NIMS and that
portal with a new distributed platform that completes registration online and end-to-end for all four
contributor types, issues numbers under one governed authority, and gives NIS a single, secure, auditable
system of record — while never issuing a permanent number with weaker controls than the paper process it
replaces. It matters now because registration unblocks every downstream NIS capability and because the
legacy data risk compounds with every number minted the old way.

## Capabilities

- **CAP-1 — Account & access**
  - **intent:** An applicant (React portal) or an officer (Salesforce console) can create an account and authenticate via the shared **Keycloak** single sign-on, with bot/abuse mitigation on account creation.
  - **success:** A new user authenticates through the Keycloak IdP on both surfaces (OIDC); automated bulk account-creation is challenged/blocked; the Voluntary-Contributor option appears only to existing NIS-number holders.

- **CAP-2 — Employer registration**
  - **intent:** An employer registers its business online and receives an Employer Registration Number, with real-time field validation and an entity-type document checklist.
  - **success:** An employer completes registration online (incl. Trade Name, group/branch, and the state-allowance carve-out) and, on approval, receives a valid Employer Number without a paper form; submission is blocked while mandatory documents are missing.

- **CAP-3 — Employed-person registration & NIS number**
  - **intent:** An employed person is registered (self- or employer-initiated, incl. bulk CSV) and receives their lifetime NIS number.
  - **success:** On sign-off a valid, check-digit-correct NIS number is issued; a status change reuses the existing number (never a new one); name+DOB duplicates are flagged before human review; late registration (>1yr) routes to Compliance; lifetime forms (card replacement, name/address change) are self-service.

- **CAP-4 — Self-employed registration (compliance-first)**
  - **intent:** A self-employed person is assessed for bona-fide status before any number is issued.
  - **success:** No NIS number exists for a self-employed applicant until Compliance records a bona-fide determination; applicants without a registered business can still proceed.

- **CAP-5 — Voluntary Contributor registration**
  - **intent:** An existing NIS-number holder registers to continue contributing voluntarily.
  - **success:** Eligibility (≥100 paid contributions, within 1 year of ceasing employment) is checked; the application routes directly to the General Manager (bypassing the Inspector chain); approval issues a Notice of Issue, rejection a Notice of Disallowance.

- **CAP-6 — Officer-gated approval & case tracking**
  - **intent:** Registration applications flow through a digital, persona-specific approval workflow that applicants and staff can track.
  - **success:** Each persona's case follows its defined chain (steps cannot be skipped); live status/queue position is visible; SLA breaches escalate; system-detected duplicate rejections are a distinct, reversible state from formal officer rejections.

- **CAP-7 — Number issuance**
  - **intent:** A NIS or Employer number is minted exactly once per case, only by the enterprise data store, faithful to the legacy algorithm.
  - **success:** Numbers match the legacy `CHK_FOR_UPDATE` output for the same sequence; no number is ever minted twice for one case or minted without a valid sign-off; an interrupted issuance is re-driven to completion, never orphaned or duplicated.

- **CAP-8 — Document capture & verification**
  - **intent:** Registration documents are uploaded, stored, and verified digitally, replacing manual paper sighting.
  - **success:** A verified document carries a verification flag with the evidence recorded and a retained audit trail; the birth certificate is treated as name proof and photo ID as identity only; no online-path registration requires manual paper sighting.

- **CAP-9 — Governed master & reference data**
  - **intent:** Person, employer, and reference data live in one governed canonical store consumed across the scheme.
  - **success:** One canonical person/employer record exists scheme-wide (no per-capability forks); names support full Unicode and a searchable alias field with no legacy length truncation; reference lists are governed, versioned, and standards-aligned (ISO 3166 for countries).

- **CAP-10 — Credential issuance**
  - **intent:** A registered person/employer receives a credential.
  - **success:** A physical Social Security Card and a digital credential/verifiable certificate are issued and deliverable via email/portal. *(Digital-credential legal weight is an open question.)*

- **CAP-11 — Stage notifications**
  - **intent:** Applicants are notified automatically as their registration progresses.
  - **success:** Each stage transition (received, verified, approved, number issued) triggers a notification via the shared service, with a defined fallback when email is invalid.

- **CAP-12 — Role-based access control**
  - **intent:** Every registration action and PII field is governed by role-based access, enforced deny-by-default.
  - **success:** An unauthorised role is blocked from a restricted action, and a field/action with no explicit grant is denied (never exposed) at every tier — React, MuleSoft, Salesforce, ODS.

- **CAP-13 — Coexistence & cutover**
  - **intent:** The new platform and NIMS run in parallel and reconcile until NIMS is safely retired.
  - **success:** Every number/record traces to the enterprise store's ledger and appears in both systems (a CSV-lag is distinguished from an orphan by a settlement clock); the cutover is reversible; NIMS is not decommissioned until number/record parity is proven.

## Constraints

- **API-led integration only, minimal footprint.** All inter-system traffic passes through the on-premise MuleSoft layer; no point-to-point or DB-to-DB coupling. MuleSoft is kept thin — **one Experience API + one System API per backend, no Process/orchestration tier** (Salesforce owns orchestration). System-of-record is separated: React holds none, Salesforce owns process/case, the ODS owns canonical master data + number minting, Mayan owns documents. `[AD-1, AD-2, AD-3, AD-19]`
- **One minter, faithful and idempotent.** Only the ODS mints NIS/Employer numbers, porting `CHK_FOR_UPDATE` exactly with zero collisions; allocation is idempotent keyed on `case_id`; issuance runs as a durable saga across the cloud↔on-prem hop (never orphaned, never double-minted). `[AD-4, AD-14]`
- **Officer-gated, verified at the boundary.** A number is minted only on the persona-appropriate sign-off (Records Supervisor / Compliance bona-fide / GM), and the MuleSoft Process tier verifies that sign-off assertion before minting — no tier trusts an upstream tier. `[AD-5]`
- **Consume shared services; build shared auth; one org.** Shared services `rulesengine`, `notify`, `interop` are consumed via their System APIs, never re-implemented. **Authentication is the exception — built as a shared Keycloak IdP** (OIDC/OAuth2; single sign-on for React, Salesforce, and services; roles as token claims), realizing `BM-01A`. A single centralised Salesforce org serves all 13 offices as territories/queues. `[AD-7, AD-12, AD-18]`
- **PII stays in Guyana (data sovereignty).** Personal data and documents are mastered on-prem in the ODS/Mayan and **never stored in, transit, or render through** Salesforce's foreign cloud; the Salesforce Case holds only references + non-PII process attributes (non-PII operational data in the cloud is permitted). The officer PII view is served from an on-prem panel; data-dependent checks (duplicate/eligibility) run in the ODS. `[AD-20]`
- **Coexistence discipline.** NIMS integrates by manual CSV only; target = NIMS stops minting at cutover (fallback = disjoint number bands, gated on Phase 0 profiling); each record has one authoritative writer until migrated; cutover is reversible; NIMS is not retired before proven parity + settlement. `[AD-8, AD-9, AD-10, AD-11]`
- **Deny-by-default access, phased safely.** RBAC is enforced deny-by-default at every tier; within each control the Phase-1 baseline precedes its later automation; no production go-live before the legal gate — approved Privacy Policy (NFR-03) and GM digital-signature legal standing (NFR-04). `[AD-13, AD-16]`
- **No ungoverned front door.** Assisted-digital and offline capture converge on the same case pipeline, gate, and minter; they never mint, write master data directly, or bypass the gate. `[AD-15]`

## Non-goals

- **Not** contributions, benefits, or claims processing (separate capabilities; registration hands off to them). The C100F1A/F200F1 contribution forms are out of scope.
- **Not** a bespoke NIS identity provider — the shared government auth layer is consumed, not replaced.
- **Not** national biometric / national-ID de-duplication (a deferred national initiative outside this authority).
- **Not** a replacement of the statutory approval roles or the Inspector hierarchy — they are instrumented digitally, not removed.
- Does **not** resolve pending NIS policy questions (e.g. foreign-national handling); it accommodates them behind configuration where possible and flags them otherwise.

## Success signal

An employer and an employed person each complete registration through the new platform and receive a
valid, check-digit-correct number **without an office visit** — captured on either surface, verified,
signed off by the right authority, and minted exactly once by the enterprise store with **zero duplicate
or collided numbers** — while NIMS still runs in parallel and every issued number reconciles to parity.

## Assumptions

- Shared platform services (auth, interop, rules, MDM, notify, RBAC) are delivered by the cross-cutting programme and available on Registration's phase timeline.
- Exact platform versions are pinned at Phase 0 (PostgreSQL 16/17/18 — not 14; MuleSoft Mule 4.x LTS; Mayan EDMS 4.11.x; React current LTS).

## Open Questions

- **OD-1 — Foreign-national / illegal-entrant registration handling** is PENDING FROM CLIENT; it partially blocks Phase 1 employed-person registration for that sub-scenario.
- **Phase 0 data profiling** (NIMS `TB_NEXT_NEWNO` value, allocated-number distribution, duplicate/suspense counts, and office readiness) decides the coexistence minting model (NIMS-stops-minting vs disjoint bands).
- **Config/policy values TBC with NIS:** SLA durations, document storage limits/retention, and the legal weight of the digital credential (OD-9).
