---
title: NIS Registration Modernization
status: final
created: 2026-07-09
updated: 2026-07-09
---

# PRD: NIS Registration Modernization
*Working title — confirm.*

## 0. Document Purpose

This PRD is for the delivery team (architect, UX, engineering), NIS programme stakeholders (Records,
Compliance, ICT, GM's office), and the downstream BMad workflow owners who will produce the architecture,
UX spec, and epics/stories. It is scoped to the **Registration capability only** and covers the **full
capability across four delivery phases** — each Functional Requirement carries a **phase tag** (P0–P3)
and a MoSCoW priority. It builds directly on two upstream artifacts and does not duplicate them:
`outputs/registration/Registration_BRD.md` (v1.0, the requirements source) and
`outputs/registration/Registration_AsIs_ToBe_Analysis.md` (the evidence base). FR identifiers are kept
consistent with the BRD (`FR-01…FR-38`, `NFR-01…NFR-10`) so traceability survives across documents.
Vocabulary is Glossary-anchored; assumptions are tagged inline and indexed in §9.

## 1. Vision

NIS registration is the front door to Guyana's entire social-insurance scheme — no contributions,
benefits, or entitlements exist without it. Today that front door is paper: the four contributor types
register on R400-series forms, documents are verified by physical sighting, a multi-tier officer chain
adjudicates on paper, and records are re-keyed into a 40-year-old legacy database (NIMS). The online
"portal" that exists only creates login accounts for people who *already* hold a number — it registers
no one.

This product **replaces NIMS and the account-only portal with a new Salesforce-based platform that
completes the registration transaction end-to-end and online**: an applicant (or an employer acting for
its staff) can request registration, have their documents and identity verified digitally, be routed
through a tracked approval workflow, and receive a valid NIS Number or Employer Registration Number and a
digital credential — without a mandatory office visit, while preserving an assisted/offline path for
those who need it.

It matters because the paper process quietly absorbs through human discretion the very things a modern
scheme must make explicit, auditable, and fast: eligibility checks, document verification, duplicate
prevention, turnaround times, and one-number-per-person integrity. Getting registration right unblocks
every downstream capability and gives NIS a governed, inclusive, and defensible system of record for the
population it insures.

## 2. Target User

### 2.1 Jobs To Be Done

- **As an employer**, register my business once and enrol my employees (individually or in bulk) without
  resubmitting paper, and get an Employer Registration Number I can rely on.
- **As a newly employed person**, get my NIS number quickly and correctly, and keep my details current
  over my working life without visiting an office.
- **As a self-employed person**, be recognised as a genuine (bona-fide) contributor and get registered
  even if I have no registered business.
- **As a former contributor**, continue my coverage voluntarily without losing my identity in the scheme.
- **As a registration officer / inspector**, adjudicate applications with the evidence in front of me,
  see my queue, and act within a defensible, audited workflow.
- **As NIS**, hold one accurate, governed, secure record per person and per employer, and prove how every
  registration decision was made.

### 2.2 Non-Users (v1)

- **Contributions, benefits, and claims processing** — separate capabilities; registration hands off to
  them but does not perform them (the C100F1A / F200F1 contribution forms are explicitly out of scope).
- **Existing pensioners' benefit administration** — not a registration function.
- **National biometric / national-ID de-duplication** — a national-level initiative outside this
  project's authority.

### 2.3 Key User Journeys

*Five journeys, mirroring the To-Be graph (J-ER, J-EE, J-SE, J-VC, J-OFF). FRs reference these by ID.*

- **UJ-1. Anita registers her construction firm and its crew online.**
  Anita, HR officer at a Georgetown construction company, needs the firm and its 40 workers on NIS.
  She creates an employer account (passing a bot check), completes the online employer registration form
  with real-time validation, uploads the incorporation and TIN documents (verified electronically against
  the source registry), and submits a CSV of her existing employees. The system creates a tracked case,
  runs a business-name+owner duplicate check, routes it through the approval chain, and on approval issues
  a **6-digit Employer Registration Number** plus a GM-signed notification — emailed to her, visible in her
  portal. **Edge case:** a state-allowance employer (a judge employing domestic staff) registers with ID
  only, no business registration. *Realizes J-ER.*

- **UJ-2. Marcus gets his NIS number without a day off work.**
  Marcus just started his first job. His employer submits his details (or he self-registers online). The
  system checks for duplicates (name + DOB + mother's name), and on Records Supervisor sign-off
  auto-generates his lifetime **NIS number** (A/B prefix + digits + check digit, via the legacy
  `CHK_FOR_UPDATE` logic). He and his employer are notified; his physical card follows, and he can later
  replace the card or change his address from the portal. **Edge case:** registered >1 year after his
  start date, his case auto-routes to a Compliance Inspector for late-registration handling. *Realizes
  J-EE.*

- **UJ-3. Rajesh the plumber is recognised as bona-fide before he gets a number.**
  Rajesh has no registered business. He begins registration online, but the pathway routes him to
  **Compliance assessment first** — an Inspector confirms he is a genuine self-employed person *before* any
  NIS number is generated. Only after the bona-fide gate does he receive his number and notification.
  *Realizes J-SE.*

- **UJ-4. Yvonne keeps contributing after leaving her job.**
  Yvonne left insurable employment and wants to continue voluntarily. Because she already holds a NIS
  number, the portal surfaces the **Voluntary Contributor** option (it never appears for first-time users).
  The system checks her eligibility (≥100 paid contributions, within 1 year of ceasing employment), and her
  application routes **directly to the General Manager** as sole authority — bypassing the Inspector chain.
  She receives a Notice of Issue on approval, or a Notice of Disallowance if the window has passed.
  *Realizes J-VC.*

- **UJ-5. Inspector Grant reviews a queue, not a filing cabinet.**
  Inspector Grant opens his work queue and sees every application awaiting him, its stage, and how long it
  has waited. He reviews uploaded documents with their verification flags, approves or rejects with a
  reason, and the case advances automatically — with a full audit trail of who did what and when.
  **Edge case:** a system-detected duplicate is flagged to him as a non-permanent rejection distinct from a
  formal human rejection. *Realizes J-OFF.*

## 3. Glossary

- **NIS Number** — the permanent, lifetime social-security identifier issued to an Insured Person; format
  `A/B prefix + 7-digit base + check digit`, generated by the `CHK_FOR_UPDATE` algorithm. One per person
  for life.
- **Employer Registration Number** — the 6-digit identifier issued to a registered Employer.
- **Insured Person** — any person registered in the scheme (employed, self-employed, or voluntary).
- **Employer** — an entity (or individual acting as one) that employs Insured Persons and registers them.
- **Self-Employed Person** — an Insured Person who works for themselves; must pass Compliance assessment.
- **Voluntary Contributor (VC)** — a prior Insured Person continuing contributions after leaving
  employment; must be an existing NIS Number holder.
- **Registration Officer** — NIS staff who process/data-enter and sign off registrations (incl. Records
  Officer, Records Supervisor, Records Clerk).
- **Inspector** — statutory officer (s.31 Cap. 36:01) who certifies self-employed bona-fide status; tiers:
  Inspector, Senior Inspector (Georgetown), Chief Inspector.
- **Compliance Assessment** — the bona-fide determination performed for self-employed registration, which
  must complete **before** an NIS Number is issued.
- **Registration Case** — the tracked unit of work representing one registration application through the
  approval workflow.
- **Approval Chain** — the persona-specific sequence of review/sign-off steps a Registration Case follows.
- **Digital Credential** — a verifiable digital NIS card/certificate (e.g. QR-PDF or W3C Verifiable
  Credential) issued alongside or ahead of the physical Social Security Card.
- **Document Verification Flag** — the digital successor to the manual "Y-flag" paper-sighting practice;
  records that a document was verified, by what evidence standard.
- **Reference Data** — governed, versioned code lists (countries, marital status, occupation/sector codes,
  regions, wards/districts, ILO classes) replacing the legacy flat `.TXT` files.
- **Access Matrix (RBAC)** — the role × action × registration-type permission model governing who can do
  what.
- **NIMS** — the legacy back-office system being replaced.
- **Portal** — the new self-service web front door (Salesforce-based) replacing the account-only portal.
- **CHK_FOR_UPDATE** — the legacy 4GL procedure defining NIS-number generation; must be replicated exactly.
  Confirmed algorithm and seeding approach: TDD Part 6 (PostgreSQL ODS Specification), `generate_nis_number()`.
- **SLA** — a maximum turnaround-time commitment for a Registration Case stage, with escalation on breach.

## 4. Features

*FRs are grouped by feature, keep their BRD IDs, and carry a **[Phase]** tag and MoSCoW priority. Testable
consequences are the acceptance basis for downstream stories.*

### 4.1 Accounts & Access

**Description:** Self-service account creation, login, and password reset for employers and insured
persons, on the new Portal, integrated with the shared government authentication layer. Bot/abuse controls
apply to both create-account forms (closing the As-Is gap where the employer form had none). The VC option
is surfaced only to existing NIS Number holders. Realizes UJ-1, UJ-4.

**Functional Requirements:**

#### FR-01: Bot/abuse mitigation on account creation *(P1 · Must)*
Both employer and insured-person "create account" flows apply bot/abuse mitigation (CAPTCHA, rate-limiting,
or risk-based challenge).
**Consequences (testable):**
- Automated submission beyond a defined rate is challenged or blocked on both forms.
- No create-account form lacks a bot control (parity across employer and insured-person forms).
- **[ASSUMPTION: specific rate limits / challenge thresholds are set at design time.]**

#### FR-02: Shared authentication *(P1 · Must)*
Account authentication integrates with the shared government auth layer; no bespoke NIS login/SSO is built.
**Consequences (testable):**
- A user authenticates via the shared auth layer; NIS stores no separate password of record.

#### FR-03: VC option gated to existing holders *(P3 · Must)*
The Voluntary Contributor registration option is surfaced only to authenticated existing NIS Number holders
and never appears in the first-time/new-user flow. Realizes UJ-4.
**Consequences (testable):**
- A first-time user is never offered the VC path.
- A user with a valid NIS Number is offered the VC path.

### 4.2 Employer Registration

**Description:** End-to-end online employer registration issuing a real Employer Registration Number,
with real-time validation, entity-type-specific document checklists, electronic document verification,
duplicate checking, and support for groups/branches and state-allowance carve-outs. Realizes UJ-1.

**Functional Requirements:**

#### FR-04: Online employer registration & number issuance *(P1 · Must)*
An Employer completes the full registration transaction online and receives an auto-generated Employer
Registration Number — not merely an account. Realizes UJ-1.
**Consequences (testable):**
- On approval, a unique 6-digit Employer Registration Number is generated and persisted.
- No paper form is required to obtain the number via the online path.

#### FR-05: Real-time employer field validation *(P1 · Must)*
The employer form enforces real-time validation (TIN format, email, date, region/district lookup).
**Consequences (testable):**
- Invalid TIN/email/date formats are rejected at entry with a field-level message.

#### FR-06: New employer fields incl. Trade Name *(P1 · Should)*
The system captures fields not on the legacy form, including a **Trade Name** field distinct from legal
business name.
**Consequences (testable):**
- Trade Name is captured, stored, and printable on generated documents.

#### FR-06a: Group / multi-branch employer registration *(P1 · Should)*
The system supports registration of a group of institutions / an employer operating multiple branches,
applying the confirmed NIS rules on whether branches receive separate numbers or sub-codes.
**Consequences (testable):**
- A multi-branch employer can be registered under the confirmed number/sub-code rule.
- **[DEPENDENCY: the separate-number-vs-sub-code rule must be incorporated from NIS client docs (OD-3)
  before FR-06a is built; if unavailable at build time, group/branch registration defers to a later phase
  rather than shipping on a guessed rule.]**

#### FR-07: Entity-type document checklist & block-on-incomplete *(P1 · Should)*
The system presents a document checklist by entity type (sole trader, partnership, incorporated,
cooperative) and blocks submission on incomplete mandatory documents.
**Consequences (testable):**
- Submission is blocked until all mandatory documents for the selected entity type are attached.

#### FR-08: Business-name + owner duplicate check *(P1 · Must)*
The system runs a business-name + owner-name duplicate check before Records intake. Realizes UJ-1, UJ-5.
**Consequences (testable):**
- A matching business-name+owner pair is flagged before human review.

#### FR-09: State-allowance employer carve-out *(P3 · Should)*
The system supports state-allowance employers (e.g. a judge employing domestic staff) requiring the
registration form + ID only, no business registration. Realizes UJ-1 (edge case).
**Consequences (testable):**
- A state-allowance employer can complete registration without business-registration documents.

### 4.3 Employed-Person Registration & NIS Number

**Description:** Online registration of employed persons (self- or employer-initiated), lifetime NIS
number generation replicating the legacy algorithm, one-number-per-person integrity, duplicate detection,
a bulk/CSV employer channel, late-registration routing, and lifetime self-service forms. Realizes UJ-2.

**Functional Requirements:**

#### FR-10: Online employed-person registration & NIS number issuance *(P1 · Must)*
An Employed Person is registered online and receives an auto-generated NIS Number on Records Supervisor
sign-off. Realizes UJ-2.
**Consequences (testable):**
- On sign-off, a valid, check-digit-correct NIS Number is generated and persisted.

#### FR-11: NIS-number generation fidelity *(P1 · Must)*
NIS-number generation replicates the legacy `CHK_FOR_UPDATE` algorithm exactly: 8-character identifier
(1-char series prefix + 7-digit sequential base), Luhn check digit computed over the 7-digit base and
stored separately from the displayed number, single **active series** (A or B) at a time — when the
active series' base is exhausted (>9,999,999) it switches to the other series and resets to 1. **Not**
parity-per-number (corrected from an earlier A=odd/B=even assumption once the client's confirmed
algorithm spec — TDD Part 6, PostgreSQL ODS Specification, `generate_nis_number()` — became available;
GAP-REG-001 Luhn logic is marked confirmed there). The only remaining open item is the live seed value
(current `TB_NEXT_NEWNO` / high-water mark), read from NIMS at Phase 0 migration time — an operational
step, not a design gap.
**Consequences (testable):**
- Generated numbers match the legacy algorithm's output for the same input sequence (validated against a
  reference set).

#### FR-12: One NIS number per person for life *(P1 · Must)*
A change of registration type (e.g. employed→self-employed) updates the existing record's status; it never
issues a new number.
**Consequences (testable):**
- A status change on an existing person retains the original NIS Number.
- The system detects an existing person and branches to "status change," not "new number."

#### FR-13: Duplicate detection at application *(P1 · Must)*
The system detects duplicates (name + DOB, + former name, + mother's name) ahead of Records Clerk review
and flags/informs the applicant. Realizes UJ-2, UJ-5.
**Consequences (testable):**
- A name+DOB match is flagged before human review.

#### FR-14: Bulk/CSV employee registration *(P1 · Should)*
The system provides a bulk/CSV batch-submission channel for employer HR to register multiple employees.
Realizes UJ-1.
**Consequences (testable):**
- A valid CSV of N employees creates N registration records/cases.
- Malformed rows are reported without failing the whole batch.

#### FR-15: Late-registration routing *(P2 · Should)*
Registration >1 year after employment start auto-routes to a Compliance Inspector. Realizes UJ-2 (edge
case).
**Consequences (testable):**
- An application with start date >1 year prior is routed to Compliance, not straight to number issuance.
- **[ASSUMPTION: backdated employer contribution liability calculation is a Contributions-capability
  concern; Registration only routes and flags (OD-2 penalty rule pending).]**

#### FR-16: Lifetime self-service forms *(P3 · Should)*
Insured Persons access lifetime self-service forms online — replacement card (R400F13), change of name
(R400F23), change of address (R400F23A).
**Consequences (testable):**
- An insured person can submit a change of address online without an office visit.

### 4.4 Self-Employed Registration (Compliance-First)

**Description:** Self-employed registration that routes to Compliance bona-fide assessment *before* any
number is issued, accommodating trades without a registered business and individuals acting as employers,
with added contact fields and optional digital-or-print submission. Realizes UJ-3.

**Functional Requirements:**

#### FR-17: Compliance-first pathway *(P3 · Must)*
Self-employed registration performs Compliance bona-fide assessment before any NIS Number is generated.
Realizes UJ-3.
**Consequences (testable):**
- No NIS Number exists for a self-employed applicant until Compliance records a bona-fide determination.

#### FR-18: Accommodate unregistered trades & individual employers *(P3 · Should)*
The pathway treats trades without a registered business (plumber, vendor) and individuals acting as
employers as valid cases, not edge failures. Realizes UJ-3.
**Consequences (testable):**
- A self-employed applicant with no business registration can proceed through Compliance.

#### FR-19: Self-employed contact fields *(P1 · Should)*
The self-employed form adds telephone (landline), cell phone, and email fields.
**Consequences (testable):**
- The three contact fields are captured and stored.

#### FR-20: Digital-or-print submission *(P3 · Could)*
Self-employed registration forms are submittable digitally or printable for physical submission.
**Consequences (testable):**
- A user can either submit online or download a print-ready form.

### 4.5 Voluntary Contributor Registration

**Description:** VC registration for existing holders only, with eligibility verification, direct-to-GM
approval (sole authority), and outcome notices. Realizes UJ-4.

**Functional Requirements:**

#### FR-21: VC eligibility verification *(P3 · Must)*
VC eligibility is verifiable at application: holds a NIS Number, was employed/self-employed, ≥100 paid
contributions, and applies **within 1 year** of ceasing employment. Realizes UJ-4.
**Consequences (testable):**
- An applicant failing any criterion is flagged ineligible at application.
- The 1-year window is enforced (OD-7 resolved: 1 year).

#### FR-22: VC direct-to-GM approval *(P3 · Must)*
VC applications route directly to the General Manager as sole authority, bypassing the Inspector chain.
Realizes UJ-4.
**Consequences (testable):**
- A VC case never enters the Inspector approval chain.

#### FR-23: VC outcome notices *(P3 · Should)*
The system issues a Notice of Issue on approval and a Notice of Disallowance on rejection. Realizes UJ-4.
**Consequences (testable):**
- Approval generates a Notice of Issue; rejection generates a Notice of Disallowance.

### 4.6 Approval, Case-Tracking & Document Verification

**Description:** In **Phase 1** a baseline manual control set gates number issuance — an officer queue, a
Records Supervisor sign-off, manual verification at intake, and core role-gating — so no permanent number
is committed without human sign-off. **Phase 2** then automates and instruments that same chain: a digital,
persona-specific approval workflow with live case tracking, SLAs, distinct rejection types, and digital
document verification replacing manual sighting. Statutory roles are preserved throughout, not replaced.
Realizes UJ-5.

**Functional Requirements:**

#### FR-24a: Baseline approval queue & sign-off *(P1 · Must)*
A submitted registration lands in an officer work queue and cannot issue a number until a Records
Supervisor records a sign-off; no permanent NIS/Employer number is committed without human sign-off.
Realizes UJ-2, UJ-5.
**Consequences (testable):**
- No number is generated for any application lacking a recorded sign-off.
- A submitted application is visible in an officer queue for review.

#### FR-24: Digital persona-specific approval workflow *(P2 · Must)*
The approval hierarchy is modelled as a digital, persona-specific workflow (Employer/SE multi-tier with
Georgetown vs. local variation; VC = GM only). Realizes UJ-5.
**Consequences (testable):**
- Each persona's case follows its defined chain; steps cannot be skipped.

#### FR-25: Live case status *(P2 · Must)*
Applicants and staff see live case status/queue position for a submitted application. Realizes UJ-5.
**Consequences (testable):**
- An applicant can see their case's current stage at any time.

#### FR-26: SLA targets & escalation *(P2 · Should)*
The system supports SLA turnaround targets with escalation on breach.
**Consequences (testable):**
- A case exceeding its stage SLA is escalated/flagged.
- **[ASSUMPTION: specific SLA durations are TBC with NIS (OD/REG-EXP-044); the engine must be
  configurable.]**

#### FR-27: Distinct rejection types *(P2 · Should)*
The workflow distinguishes automated non-permanent rejections (system-detected duplicates) from
human-raised rejections (incomplete documents, formal officer rejection). Realizes UJ-5.
**Consequences (testable):**
- A system-detected duplicate is a distinct, reversible state from a formal officer rejection.

#### FR-28a: Baseline manual verification at intake *(P1 · Must)*
Before sign-off, an officer verifies the applicant's documents/identity (carry-over of the current
sighting practice) and records a verification outcome on the case. FR-28 digitises this in Phase 2.
**Consequences (testable):**
- A case cannot reach sign-off without a recorded verification outcome.

#### FR-28: Digital document verification *(P2 · Must)*
Document verification is digital: applicants upload document images; a defined evidence standard scores/
flags verification, replacing the manual "Y-flag."
**Consequences (testable):**
- A verified document carries a Document Verification Flag with the evidence standard recorded.
- No online-path registration requires manual paper sighting.
- **[ASSUMPTION: the evidence standard (e.g. a GPG45-style tiered scheme) is defined in Phase 2 design; FR-28 depends on that definition.]**

#### FR-29: Evidence-role distinction *(P2 · Should)*
Photo ID is treated as identity-only; the birth certificate as the name-verification document.
**Consequences (testable):**
- Name verification requires the birth certificate, not photo ID alone.

#### FR-30: Electronic cross-registry verification *(P2 · Should)*
TIN and Business-Registration/Incorporation documents are verified electronically against the source
registry at submission (once-only), instead of paper attachment. Realizes UJ-1.
**Consequences (testable):**
- A TIN is validated against the source registry at submission where the integration is available.

#### FR-31: Document storage rules *(P2 · Should)*
The system enforces document storage rules — accepted formats (PDF/JPG/PNG), max size (e.g. 5MB),
retention, versioning.
**Consequences (testable):**
- An oversized or unsupported-format upload is rejected with a clear message.
- **[ASSUMPTION: exact size/retention/versioning limits TBC with NIS (REG-EXP-011).]**

### 4.7 Reference Data, Credential & Notifications

**Description:** Governed, standards-aligned reference data; an extended/Unicode name model with an alias
field; a digital credential; and stage-based notifications. Realizes UJ-2, UJ-4.

**Functional Requirements:**

#### FR-32: Governed reference data *(P1 · Should)*
The 11 reference lists move from flat `.TXT` files to governed, versioned reference data, adopting
international standards where they exist (ISO 3166 for countries).
**Consequences (testable):**
- Country codes conform to ISO 3166; each list has an owner and version.

#### FR-33: Unicode & longer name fields *(P1 · Must)*
The data model supports full Unicode/UTF-8 and longer name fields (removing the 20/15-char truncation),
including card/voucher printing of special characters.
**Consequences (testable):**
- A 30-character accented surname is stored and printed without truncation or substitution.

#### FR-34: Searchable alias / call-name field *(P1 · Should)*
The system provides a distinct, searchable alias/"call name" field separate from the legal name.
**Consequences (testable):**
- An alias can be recorded and returned by search independently of the legal name.

#### FR-35: Digital credential *(P3 · Should)*
The system issues a digital NIS card / verifiable credential (e.g. QR-PDF or W3C VC) via email/portal,
alongside or ahead of the physical card.
**Consequences (testable):**
- On registration, a digital credential is generated and delivered.
- **[ASSUMPTION: whether the digital credential replaces or supplements the physical card, and its legal
  weight, is OD-9 pending.]**

#### FR-36: Stage-based notifications *(P2 · Should)*
The system notifies applicants automatically at each registration stage (received, verified, approved,
number issued) with fallback for invalid email. Realizes UJ-2.
**Consequences (testable):**
- Each stage transition triggers a notification via the shared notification service.

#### FR-37: Employer notification of new employee number *(P2 · Could)*
The system implements the confirmed decision on whether the employer is notified when a new employee's NIS
number is issued.
**Consequences (testable):**
- **[ASSUMPTION: notify-employer-or-not is REG-EXP-048 pending; build behind a configuration flag.]**

### 4.8 Access Control

**Description:** A fully populated, enforced role-based access model over all registration actions and PII.

#### FR-38a: Core role-gating *(P1 · Must)*
A core set of roles gates who can capture, verify, sign off, and issue registrations; PII is restricted to
authorised roles from day one.
**Consequences (testable):**
- Only an authorised role can sign off / issue a number.
- PII fields are not visible to unauthorised roles.

#### FR-38: Fully populated & enforced RBAC matrix *(P2 · Must)*
The full Access Matrix (roles × actions × registration types) is populated and enforced, extending the
Phase 1 core role-gating.
**Consequences (testable):**
- Every role × action × registration-type grant behaves per the matrix.

**Dependency (not a flag):** requires the NIS-supplied grant cells (REG-EXP-043, gap G-2) — a real
Phase 0/2 input, without which full enforcement cannot ship.

## 5. Cross-Cutting Non-Functional Requirements

*System-wide qualities not tied to one feature. IDs kept from the BRD.*

- **NFR-01 — Inclusion / assisted-digital (Must).** Every online-only journey has an assisted or
  offline-parity path (hinterland, offshore/oil-rig, rural workers). Applies across **every phase** that
  adds a digital-only path.
- **NFR-02 — Security (Must).** Registration endpoints follow OWASP authentication/automated-threat
  guidance; PII fields are access-controlled per RBAC (see FR-38).
- **NFR-03 — Privacy & legal (Must · GO-LIVE BLOCKER).** A legally reviewed Privacy Policy & Terms of Use
  is in force before go-live.
- **NFR-04 — Legal validity of signatures (Must · GO-LIVE BLOCKER).** GM digital signature meets Guyanese
  legal standing (standard/CA/platform TBC).
- **NFR-05 — Data quality (Must).** Field-level validation (format, range, check-digit) runs at point of
  capture across all channels.
- **NFR-06 — Auditability (Must).** Document verification and approval actions retain a who/when/outcome
  audit trail.
- **NFR-07 — Interoperability (Should).** Cross-registry checks use the shared once-only/API layer, not
  point integrations.
- **NFR-08 — Multi-office access (Must).** All 13 offices have role-gated access (per FR-38a/FR-38) under
  the chosen data architecture (centralised vs. partitioned — OD-6 pending).
- **NFR-09 — Document control (Should).** Printed forms carry ISO document-control numbers (per NIS's ISO
  9001 quality system) and revision dates.
- **NFR-10 — Migration integrity (Must).** Legacy records migrate with duplicate/suspense/invalid-number
  resolution and enrichment of incomplete records.
- **NFR-11 — Data residency / sovereignty (Must · compliance).** Personal data (PII) shall remain within
  Guyana: PII shall not be stored in, transit, or be rendered by any system hosted outside Guyana (e.g.
  public-cloud SaaS). Non-PII operational data may reside abroad. *(Added post-architecture per Guyana
  data-sovereignty law; note the NIS/Employer number is itself PII. Realized by architecture AD-20.)*

## 6. Non-Goals (Explicit)

- This product does **not** perform contributions, benefits, or claims processing (separate capabilities).
- It does **not** build a bespoke NIS identity provider — it consumes the shared government auth layer.
- It does **not** implement national biometric / national-ID de-duplication.
- It does **not** replace the statutory approval roles or the legal basis of the Inspector hierarchy — it
  instruments them digitally.
- It does **not** resolve pending NIS policy questions (§8 / open decisions) — it accommodates them behind
  configuration where possible and flags them where not.

## 7. MVP Scope

The MVP is **Phase 1 — "close the transaction."** It is the anchor: everything downstream (verification,
case tracking, credential) depends on a front door that actually issues numbers. Phase 1 issuance is
**officer-gated**: applicants/employers capture and submit online (the value bet), but every permanent
number is committed only after manual verification (FR-28a), a duplicate check (FR-08/13), and a Records
Supervisor sign-off (FR-24a), under core role-gating (FR-38a). Phase 2 automates and instruments those
baseline controls.

### 7.1 In Scope (MVP / Phase 1)
- Employer and Employed-Person online registration issuing real numbers (FR-04, FR-10, FR-11).
- One-number-per-person integrity and duplicate detection (FR-12, FR-13, FR-08).
- Account creation with bot mitigation and shared auth (FR-01, FR-02).
- Real-time validation, new fields incl. Trade Name and self-employed contact fields, group/branch support,
  entity-type checklists (FR-05, FR-06, FR-06a, FR-07, FR-19).
- Bulk/CSV employer channel (FR-14).
- Governed reference data, Unicode/longer names + alias (FR-32, FR-33, FR-34).
- **Baseline issuance controls (officer-gated): officer queue + Records Supervisor sign-off (FR-24a),
  manual verification at intake (FR-28a), and core role-gating (FR-38a) — no number is committed without
  human sign-off.**
- Data-quality validation at capture (NFR-05); migration foundation (NFR-10, sequenced — see §11).

### 7.2 Out of Scope for MVP (phased later)
- **Phase 2 (verify & instrument) — automates/instruments the Phase 1 baseline controls:** digital
  document verification + evidence scoring (FR-28/29, automating FR-28a), cross-registry verification
  (FR-30), the digital persona-specific workflow + case tracking + SLA + rejection types (FR-24–27,
  automating FR-24a), document storage (FR-31), notifications (FR-36/37), full enforced RBAC matrix
  (FR-38, extending FR-38a), late-registration routing (FR-15).
- **Phase 3 (complete personas & credential):** self-employed compliance-first path (FR-17/18/20), VC
  journey (FR-03/21/22/23), digital credential (FR-35), lifetime self-service forms (FR-16),
  state-allowance carve-out (FR-09).
- **Phase 0 (unblock & discover)** precedes all build: resolve NFR-03/NFR-04 blockers, run the two promised
  SME sessions, profile legacy data, incorporate client-doc inputs (13-office list, occupation/sector
  codes, card layout, reference content), obtain RBAC grants.
  `[NOTE FOR PM: Phase 0 is a gate, not a build phase — track it as a dependency milestone.]`

## 8. Success Metrics

*Targets marked TBC are set during **Phase 0** against the profiled legacy baseline. The metrics are
phase-aware; **SM-P1 is the Phase 1 ship gate** so the MVP can be judged before Phase 2/3 metrics have
data.*

**Phase 1 gate metric**
- **SM-P1 — Safe issuance in pilot.** During a defined Phase 1 pilot: registrations completed online and
  numbers issued with **zero check-digit failures and zero new duplicate permanent numbers**, each behind
  a recorded officer sign-off. Gates the Phase 1 ship. Validates FR-10, FR-11, FR-13, FR-24a, FR-28a.

**Primary**
- **SM-1 — Online registration completion rate.** % of registrations completed online without an office
  visit. Target TBC with NIS. Validates FR-04, FR-10, NFR-01.
- **SM-2 — Registration turnaround.** Median business days from application to number issued. Target TBC.
  Validates FR-24, FR-25, FR-26.
- **SM-3 — Data-quality pass rate.** % of new records passing validation at entry; reduction in
  duplicate/suspense numbers vs. legacy baseline. Validates FR-05, FR-11, FR-13, NFR-05, NFR-10.

**Secondary**
- **SM-4 — Digital verification coverage.** % of documents verified digitally with retained evidence.
  Validates FR-28, NFR-06.
- **SM-5 — Case-status visibility.** % of active cases with live status available to the applicant.
  Validates FR-25.

**Counter-metrics (do not optimize)**
- **SM-C1 — Fraudulent/erroneous registrations.** Speed (SM-2) must not be bought at the cost of a rising
  rate of fraudulent or erroneous registrations. Counterbalances SM-2.
- **SM-C2 — Assisted-channel abandonment.** Online completion (SM-1) must not push offline/assisted users
  to abandon; monitor assisted-path completion. Counterbalances SM-1.

## 9. Stakeholders & Approvals

| Stakeholder | Role | Approval stage |
|---|---|---|
| NIS Records Section | Owns registration data & process | Requirements & UAT |
| NIS Compliance Division | Self-employed bona-fide assessment | Phase 3 design & UAT |
| NIS ICT / Systems Analyst | NIMS, migration, number-generation logic | Architecture & migration sign-off |
| General Manager's office | VC sole authority; digital-signature owner | NFR-04 blocker; VC design |
| NIS management / legal | Policy calls & go-live blockers | Phase 0 gate (NFR-03, OD-1) |
| Delivery PM / Architect | This PRD → architecture, epics | Ongoing |

## 10. Integration & Dependencies

Registration **consumes** shared platform services and must not rebuild them:
- **Shared auth** (`authgw`) — FR-02.
- **Once-only / API interoperability** (`interop`) — FR-30, NFR-07.
- **Rules-as-code** (`rulesengine`) — VC eligibility & statutory thresholds.
- **Master data management** (`mdm`) — canonical person/employer model behind the 8 registration entities.
- **RBAC platform** (`BM-08`) — FR-38.
- **Notifications** (`notify`) — FR-36/37.
- **Assisted-digital design** (`BM-12`) — NFR-01.
- **Dispute/correction workflow** (`BM-15`) — contribution-record disputes (adjacent, cross-capability).
- **Contributions capability** — hand-off boundary (gap G-7); C100F1A/F200F1 out of scope.

`[ASSUMPTION: all shared services are being delivered by the cross-cutting programme and are available to
consume on Registration's phase timeline.]`

## 11. Data Governance & Migration

- **Consolidation.** The 18 legacy `IP_*`/`ER_*` tables collapse into 8 governed entities (`reg_person`,
  `reg_employer`, `reg_identifier`, `reg_refdata`, `reg_accessmatrix`, `reg_document`, `reg_case`,
  `reg_credential`).
- **Migration integrity (NFR-10).** Resolve duplicate permanent numbers, suspense/invalid/temporary numbers
  (dedicated SME session, REG-EXP-016/017), and enrich incomplete records; approach (direct DB vs. extracts)
  decided in Phase 0.
- **Data architecture (OD-6).** Centralised vs. partitioned multi-office model — a Phase 0/architecture
  decision affecting territory design, case routing, and whether physical file transfer between offices
  survives.
- **Reference data (FR-32).** Governed and versioned; standards-aligned where an international standard
  exists.
- **Data residency (NFR-11).** PII (including the NIS/Employer number) is mastered on-prem in Guyana; no
  PII resides in, transits, or renders through any system hosted abroad. Non-PII process/operational data
  may reside in the public-cloud process layer.
- **Cutover strategy.** Replacing NIMS requires a **dual-run** period (new platform and NIMS in parallel),
  a **reconciliation** step proving number/record parity, and a **rollback** path. Migration is
  **sequenced across Phase 0 → Phase 1** (Phase 0 decides approach and profiles data; Phase 1 migrates and
  reconciles) — **not** booked as MVP-complete. No hard NIMS decommission until reconciliation passes.

## 12. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Go-live blocked by Privacy Policy / digital-signature legality (NFR-03/04) | Escalate in Phase 0; they have external lead times independent of build |
| Legacy data quality worse than assumed (duplicate/suspense numbers) | Phase 0 data-profiling pass before committing migration approach |
| NIS-number algorithm mis-replicated | Validate FR-11 against a legacy reference set before Phase 1 exit |
| NIMS cutover without dual-run/rollback corrupts the system of record | Dual-run + reconciliation + rollback (§11); no decommission until number/record parity is proven |
| Pending policy decisions block design (OD-1 foreign-national) | Track as client-owned; build configurable where possible; do not infer |
| Digitisation excludes low-connectivity users | NFR-01 assisted/offline parity enforced every phase |
| Shared services not ready on Registration's timeline | Confirm cross-cutting delivery dates in Phase 0; sequence phases accordingly |

## 13. Open Questions

1. **OD-1 — Foreign-national / illegal-entrant registration handling.** PENDING FROM CLIENT — highest
   sensitivity. **Phase impact: partial Phase 1 blocker.** Guyanese-national employed-person registration
   proceeds in Phase 1; the foreign-national / illegal-entrant sub-scenario is held **out of Phase 1
   scope** until the client ruling lands. (Many insured persons are foreign nationals, so this is not a
   no-impact open question.)
2. **OD-2 — Late-registration penalty** existence & enforcement sequence.
3. **OD-4 — Multiple-employer contribution refund** workflow mechanics.
4. **OD-5 — Reject self-employed payment below re-assessed rate?** ("NIS doesn't refuse money.")
5. **OD-6 — Centralised vs. partitioned** multi-office data architecture.
6. **OD-8 — Suspense/invalid/duplicate legacy-number** resolution approach.
7. **OD-9 — Digital credential:** replace or supplement physical card; legal weight.
8. **OD-10 — Beneficiary capture:** at registration or at claim?
9. **SLA durations (FR-26), document limits (FR-31), employer-notify rule (FR-37)** — configuration values
   TBC with NIS.
10. **OD-3 (change-of-ownership/branch) and client-doc inputs** (13-office list, occupation/sector codes,
    card layout, reference content) — available in NIS client docs; to be incorporated, not decided.

*Resolved and recorded: OD-7 (VC eligibility window) = 1 year.*

## 14. Assumptions Index

- §4.1 FR-01 — specific bot-mitigation rate/challenge thresholds set at design time.
- §4.2 FR-06a — **[DEPENDENCY]** the separate-number-vs-sub-code rule must be incorporated from NIS client
  docs (OD-3) before build; group/branch defers if unavailable.
- §4.6 FR-28 — the document-verification evidence standard (e.g. GPG45-style tiers) is defined in Phase 2
  design.
- §4.3 FR-15 — backdated contribution-liability calculation belongs to Contributions; Registration routes/
  flags only.
- §4.6 FR-26 — specific SLA durations are configurable and TBC with NIS.
- §4.6 FR-31 — document size/retention/versioning limits TBC with NIS.
- §4.7 FR-35 — digital credential replace-vs-supplement and legal weight is OD-9 pending.
- §4.7 FR-37 — employer-notify-on-issue is REG-EXP-048 pending; build behind a flag.
- §4.8 FR-38 — RBAC grant cells supplied from NIS (gap G-2 open).
- §10 — shared platform services are delivered by the cross-cutting programme and available on Registration's
  timeline.
- Phasing (P0–P3) mirrors the BRD/analysis; Phase 0 is a dependency gate, not a build phase.
