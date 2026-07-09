# NIS Registration — As-Is / To-Be Analysis

**Client:** National Insurance Scheme (NIS), Guyana
**Capability slice:** Registration (Employer · Employed Person · Self-Employed · Voluntary Contributor · Officer/Inspector)
**Author:** Mary — Business Analyst
**Date:** 2026-07-09
**Status:** Analysis for review

> **Evidence base.** Every claim below traces to the certified registration knowledge-graph
> (`inputs/registration/01_asis.md` → `06_tobe.md`) and its companion files. As-Is facts carry their
> node ids (`REG-PROC-*`, `REG-FRM-*`, `REG-DE-*`, `REG-BR-*`, `REG-ACT-*`, `REG-SYS-*`); stakeholder
> intent carries `REG-EXP-*`; benchmarked change candidates carry `REG-01..09`; To-Be structure carries
> journey/capability/process codes (`J-*`, `C_*`, `P_*`). Nothing here is invented — where the source
> is silent or unresolved, it is flagged as an open item, not asserted.

---

## 1. Executive summary

**Today, NIS registration is a paper-and-hierarchy process with a thin digital veneer.** A person or
business becomes registered — and receives a NIS Number or Employer Registration Number — entirely
through paper forms (R400 series), manual document sighting, a multi-tier officer sign-off chain, and
re-keying into an 18-table legacy database. The online portal that exists today (`REG-SYS-1`) does
**not** register anyone: it only lets someone who *already holds* a number create a login account.
The number-issuing path is 100% offline.

**The To-Be target moves the registration *transaction itself* online, standardises it across the four
contributor types, and reuses shared government platform services instead of rebuilding them.** The
validated To-Be graph defines **5 journeys, 5 personas, 18 touchpoints, 8 capabilities, 11 processes,
10 systems, and 8 data entities** — a self-service front door that captures, validates, routes,
approves, and issues a credential end-to-end, with case-tracking and SLAs layered over the existing
approval hierarchy rather than replacing it.

**Three things make this achievable and three things gate it:**

- **Enablers** — (1) the direction is proven — a self-service portal already runs in production, so the
  new (Salesforce-based) platform **replaces** NIMS and that portal against a known target UX rather
  than inventing one; (2) the NIS-number generation algorithm is now sourced at primary-source level
  (`REG-BR-4`), unblocking auto-generation; (3) the full legacy data model is captured field-for-field
  (`REG-DE-13..30`), so migration can be scoped concretely.
- **Gates** — (1) roughly two dozen business-rule/policy questions remain unanswered (e.g. late-
  registration penalties, foreign-national handling flagged "above our pay grade"); (2) a legally
  approved Privacy Policy is a hard go-live blocker (`REG-EXP-046`); (3) legacy data quality
  (duplicate permanent numbers, truncated/foreign names, suspense/invalid numbers) is an unquantified
  migration risk (`REG-EXP-016/017/025`).

**Bottom line:** the gap between As-Is and To-Be is less about *whether* to digitise (the portal proves
the direction) and more about *closing the transaction* — standing up a new front door that issues numbers,
formalising the approval workflow digitally, and resolving the policy/data questions that the paper
process quietly absorbed through human discretion.

---

## 2. Scope and method

**In scope:** the registration capability only — how the four contributor types and the internal
approval hierarchy get from "want to register" to "registered with a number and a credential," plus the
reference data, documents, and RBAC that surround it.

**Out of scope (cross-capability, reused not rebuilt):** shared authentication (`BM-01A`),
API/once-only interoperability (`BM-02`), rules-as-code (`BM-05`), master data management (`BM-07`),
RBAC platform (`BM-08`), notifications (`BM-10`), assisted-digital/offline parity (`BM-12`), and
dispute/correction workflow (`BM-15`). These are foundational services the To-Be *consumes*; the
contributions capability (Forms C100F1A / F200F1) is cross-referenced but owned elsewhere.

**Sources.** Certified as-is extraction and to-be graph for the registration slice; the stakeholder
expectations register (65 intent items, 5 external signals); the benchmarked enhancement set. The
`docs/` folder and legacy `07_*` planning artifacts were deliberately excluded per project direction.

**Confidence flags.** Some as-is nodes are *existence-only* (forms R400F5/F5A/F6 — `REG-FRM-3/4/5`,
gap G-4), *structure-only* (RBAC matrix `REG-DE-12`, gap G-2), or *provisional* (portal domain
`esched.nis.org.gy`, gap G-5). These are called out where they matter rather than smoothed over.

---

## 3. The As-Is state

### 3.1 Operating model in one picture

Registration today is **branch-and-office organised, paper-first, and discretion-heavy.** The scheme
runs a Georgetown head office plus ~14 regional offices; a Records Section owns the registration
document set; and an Inspector-led hierarchy adjudicates eligibility. The only digital component is a
Drupal-style self-service portal for account access — bolted on *after* registration, not part of it.

### 3.2 Actors (`REG-ACT-1..12`)

| Actor | Role in registration |
|---|---|
| Employer (`REG-ACT-1`) | Registers itself (R400F1), registers its employees (R400F4), distributes cards |
| Employed Person (`REG-ACT-2`) | Registered via employer; later uses R400F13/F23/F23A for card/name/address changes |
| Self-Employed Person (`REG-ACT-3`) | Registers via R400F4A; must provide business registration + TIN |
| Voluntary Contributor (`REG-ACT-4`) | Prior contributor re-entering via R400F1 VC; GM-approved |
| Inspector (`REG-ACT-5`) | Statutory officer (s.31 Cap. 36:01); certifies self-employed bona-fides |
| Senior Inspector — Georgetown only (`REG-ACT-6`) | Countersigns — **a single-location bottleneck** |
| Chief Inspector / Office Manager / Supervisor (`REG-ACT-7`) | Affirms recommendation |
| Records Officer (`REG-ACT-8`) | Confirms insurability, allots the number |
| General Manager (`REG-ACT-9`) | Sole authority for VC issue/disallowance |
| Records Section / Supervisor-Registration / Dispatch Clerk (`REG-ACT-10/11/12`) | Data entry, sign-off, card dispatch |

### 3.3 The registration processes (`REG-PROC-*`)

**Employer** (`REG-PROC-6`): paper R400F1 → back-of-form "For Official Use" checklist (industry code →
number allotted → R400F2 prepared/checked/issued), each line hand-initialled. On registration the
employer receives R400F2 plus bulk-employee forms (R400F5/F5A/F4) to enrol existing staff in triplicate
(`REG-PROC-8`), after which NIS issues Social Security Cards (R400F6) back through the employer.

**Employed Person** (`REG-PROC-3`): registered *by the employer* via R400F4; once a number is assigned,
the person's lifetime touchpoints are all paper (R400F13 replacement card, R400F23 name change, R400F23A
address change).

**Self-Employed** (`REG-PROC-4`, `REG-PROC-7`): R400F4A routed through the full approval hierarchy —
Inspector (statutory bona-fide certification) → Senior Inspector (Georgetown only) → Chief
Inspector/Manager → Records Officer allots the number. Notification letters (R400F2A / R400F2A-1)
generated on approval.

**Voluntary Contributor** (`REG-PROC-5`): eligibility-gated (see 3.5) application R400F1 VC → GM signs
either Notice of Issue (R400F5 VC) or Notice of Disallowance (R400F6 VC). Approval bypasses the Inspector
chain entirely.

### 3.4 The online portal — what it actually does (`REG-SYS-1`, `REG-PROC-9/10`, `REG-FRM-6..9`)

**Critical finding (gap-ledger item 1):** the document titled and flagged as *the* as-is registration
process depicts only a self-service **account creation / login / password-reset** flow for someone who
**already holds** a NIS Number (format `A1234567`) or Employer Registration Number. It is *not* the
number-issuing process. Observed detail worth carrying:

- IP "Create new account" (`REG-FRM-6`) collects username, email, password, full name, DOB, mother's
  maiden name, place of birth, current-country dropdown, the pre-existing NIS number, a self-employed
  flag — **and a CAPTCHA**.
- Employer "Create new account" (`REG-FRM-8`) collects the Employer Registration Number, email,
  password, business name/address, contact person, phone, position — **and has no CAPTCHA** (confirmed
  by image inspection). This asymmetry is the basis of enhancement `REG-01`.
- The employer login help text ties this portal to "Electronic Schedule Submission," corroborating the
  `esched.nis.org.gy` schedule portal (provisional, gap G-5). No portal↔NIMS integration is visible.

### 3.5 Business rules (`REG-BR-1..5`)

- **NIS-number generation (`REG-BR-4`)** — sourced from the actual legacy 4GL procedure
  `CHK_FOR_UPDATE`: locks a counter table, computes a Luhn-style check digit, assigns prefix A (odd) /
  B (even), concatenates letter + 7-digit base + check digit. This is the load-bearing algorithm any
  new system must replicate exactly (`REG-EXP-015` calls it a critical blocker for Salesforce
  auto-generation).
- **VC eligibility (`REG-BR-1`)** — must already hold a NIS number, have been employed/self-employed,
  have ≥100 paid contributions, and apply within 1 year of leaving employment. Today a manual paper
  self-declaration check.
- **Required documents by type (`REG-BR-2`)** — employed: form + birth cert + one ID; self-employed:
  + business registration + TIN; employer: + incorporation docs + TIN. Verified today by physical
  sighting (the "Y-flag" practice, `REG-EXP-054`).
- **Form/document control (`REG-BR-3`)** — printed forms must carry ISO numbers + revision date.
- **Index convention (`REG-BR-5`)** — asterisk denotes indexed fields in the legacy schemas.

### 3.6 Data model (`REG-DE-13..30`)

Eighteen legacy Progress/4GL tables, captured field-for-field: **12 Insured-Person tables**
(`IP_MASTER`, `IP_BASIC` [46 fields], `IP_BASIC2`, `IP_TIN`, `IP_EMPLOYER`, `IP_NOTES`,
`IP_SELF_EMPLOYED(2)`, `IP_TEMP_TO_PERM`, `IP_CHANGE_NAME`, `IP_DEPEND`, `IP_TRANSFER`) and **6 Employer
tables** (`ER_MASTER`, `ER_BASIC` [38 fields], `ER_BASIC2`, `ER_OWNER`, `ER_TIN`, `ER_NOTES`). Keyed on
SSN / REGNO. Notable constraints that become To-Be problems: **surname capped at 20 chars, first name at
15**, Latin-only characters (`REG-EXP-041`), separate suspense/temp-to-perm/transfer tables implying a
history of number-quality issues, and no evidenced validation-at-entry layer.

### 3.7 Reference data & RBAC

- **11 lookup tables** as flat `.TXT` files (`REG-DE-1..11`: countries, marital status, occupation
  classes, regions/wards/districts, sector codes, ILO classes, etc.) — no attested owner, versioning,
  or standards alignment; row content unsampled (gap G-3).
- **Role/Security Access Matrix (`REG-DE-12`)** — the *structure* survives (roles: Operator, Verifier,
  Approver, Supervisor, Manager, Officer × actions: create, view, edit, delete, verify/approve,
  export, view-reports) but the **grant cells are unreadable** (gap G-2).

### 3.8 As-Is limitations (the case for change)

| # | Limitation | Evidence |
|---|---|---|
| L1 | Registration transaction is 100% paper; portal only manages accounts | `REG-PROC-3/6/7/8`, gap-ledger 1, ext-signals `REG-SIG-001/002/004` |
| L2 | Single-location approval bottleneck (Senior Inspector = Georgetown only) | `REG-PROC-7`, `REG-ACT-6` |
| L3 | No case tracking / SLA visibility — paper file is the only record of progress | `REG-PROC-7`, `REG-EXP-044` |
| L4 | Manual document sighting ("Y-flag") — not auditable, doesn't scale | `REG-EXP-054` |
| L5 | Employer signup form has no bot/abuse control | `REG-FRM-8`, `REG-01` |
| L6 | Name model truncates/rejects foreign & hyphenated names; no alias field | `REG-DE-13`, `REG-EXP-041/057` |
| L7 | Ungoverned flat-file reference data; no standards alignment | `REG-DE-1..11`, gap G-3 |
| L8 | Empty/unenforced RBAC matrix | `REG-DE-12`, gap G-2 |
| L9 | No validation-at-entry; silent data-corruption path | `REG-DE-13..30`, `REG-EXP-020` |
| L10 | Legacy number quality — suspense/invalid/duplicate permanent numbers | `REG-EXP-016/017/025` |

---

## 4. The To-Be state

### 4.1 Governing principle

**One digital front door that completes registration end-to-end, standardised across contributor types,
built on shared platform services — with human approval instrumented, not eliminated.** The physical
approval hierarchy and statutory roles are preserved; what changes is that capture, validation, routing,
approval, issuance, and notification become a tracked digital transaction.

### 4.2 Personas & journeys (5 each)

| Journey | Persona | Target outcome |
|---|---|---|
| **J-ER** | Employer | Register the business & get an Employer Number online |
| **J-EE** | Employed Person | Register & get my NIS number (incl. employer bulk/CSV channel) |
| **J-SE** | Self-Employed | Register **compliance-first** (bona-fide assessment before a number is issued) |
| **J-VC** | Voluntary Contributor | Register as a VC — **surfaced only to existing NIS-number holders** |
| **J-OFF** | Registration Officer / Inspector | Review, approve & issue — with digital case tracking |

### 4.3 Capabilities (8)

*Line-of-business:* `C_ACCOUNT`, `C_EMPLOYER_REG`, `C_EMPLOYEE_REG`, `C_SELFEMP_REG`, `C_VC_REG`,
`C_REG_APPROVAL`. *Registration data & documents:* `C_REG_DATA`, `C_REG_DOCS`. No foundational
capability (auth/RBAC/rules/MDM/notify/interop/dispute) is re-created — all reused.

### 4.4 Processes (11)

`P_REG_ACCOUNT` (account creation, now with bot mitigation) · `P_ER_SUBMIT` · `P_EE_SUBMIT` ·
`P_EE_SELFSERVE` (lifetime forms on the portal) · `P_SE_SUBMIT` · `P_SE_COMPLIANCE` (bona-fide gate) ·
`P_VC_SUBMIT` · `P_REG_CASE` (case tracking + SLA) · `P_REG_APPROVE` (digital approval chain) ·
`P_REG_DOCVERIFY` (digital doc verification replacing Y-flag) · `P_REG_DATA_GOV` (governed reference
data & validation).

### 4.5 Systems (10)

*Registration-owned:* `portal`, `officeapp`, `nims`, `core`. *Reused shared services:* `authgw`
(shared auth), `interop` (once-only verification), `mdm`, `casemgmt`, `notify`, `rulesengine`.

### 4.6 Data entities (8)

`reg_person`, `reg_employer`, `reg_identifier`, `reg_refdata`, `reg_accessmatrix`, `reg_document`,
`reg_case`, `reg_credential` — consolidating the 18 legacy tables into a governed model with a
validation layer, extended/Unicode names, alias field, governed reference data, a populated RBAC matrix,
a document store, a case object, and a digital credential.

### 4.7 The nine transformations (benchmarked change candidates)

| ID | Transformation | Benchmark anchor |
|---|---|---|
| REG-01 | Add bot/abuse mitigation to the employer signup form | OWASP OAT-019 |
| REG-02 | **Extend the portal to complete the registration transaction & issue numbers online** | GovStack Registration BB; ISSA Guideline 11 |
| REG-03 | Electronic TIN / business-registration verification at submission (once-only) | ISSA ICT G31; GovStack Info-Mediation |
| REG-04 | Digital case-tracking + SLA visibility over the approval chain | GOV.UK Service Std 14; GovStack Workflow BB |
| REG-05 | Field-level validation + check-digit enforcement + duplicate detection at entry | ISSA ICT G63; ISSA SQ G13 |
| REG-06 | Governed, versioned, standards-aligned reference data (ISO 3166 first) | ISO 3166; UK Data Standards Authority |
| REG-07 | Digital document-upload + verification flag replacing "Y-flag" sighting | GOV.UK GPG45 |
| REG-08 | Unicode + longer name fields + searchable alias/"call name" | W3C names; GOV.UK Names pattern |
| REG-09 | Digital NIS card / verifiable credential (QR-PDF or W3C VC) | W3C VC Data Model 2.0 |

---

## 5. As-Is → To-Be gap analysis

| Dimension | As-Is | To-Be | Bridged by |
|---|---|---|---|
| **Registration channel** | Paper R400 forms; portal = account access only | End-to-end online transaction; paper as fallback | REG-02, J-ER/EE/SE/VC |
| **Number issuance** | Manual allotment by Records Officer | Auto-generated via `CHK_FOR_UPDATE` logic, live-validated | REG-05, `reg_identifier` |
| **Document verification** | Physical sighting, "Y-flag", paper copy | Digital upload + scored/flagged verification | REG-07, `P_REG_DOCVERIFY` |
| **Cross-registry checks** | Applicant hand-carries TIN / business-reg paper | Electronic verification against GRA/Registry | REG-03, `interop` |
| **Approval workflow** | Paper routing; Georgetown-only bottleneck; invisible status | Digital, persona-specific chains; tracked; SLA'd | REG-04, `P_REG_CASE`, `P_REG_APPROVE` |
| **Data model** | 18 siloed legacy tables; 20/15-char, Latin-only names | Consolidated governed model; Unicode; alias field | REG-08, `reg_person`/`reg_employer` |
| **Reference data** | 11 ungoverned flat `.TXT` files | Governed, versioned, standards-aligned | REG-06, `reg_refdata` |
| **RBAC** | Structure only; grant cells empty/unenforced | Populated & enforced via shared RBAC | `reg_accessmatrix`, BM-08 |
| **Credential** | Physical Social Security Card via employer | Digital card/verifiable credential + physical | REG-09, `reg_credential` |
| **Notifications** | None attested | Automated at each stage, w/ fallback | `REG-EXP-047/048` → BM-10 |
| **Self-employed path** | R400F4A into full hierarchy | **Compliance-first** before any number | REG-EXP-029, `P_SE_COMPLIANCE` |
| **VC placement** | Paper, GM-approved | Portal surfaces VC only to existing holders | REG-EXP-040, J-VC |
| **Abuse control** | Employer form has no CAPTCHA | Bot mitigation on both create-account forms | REG-01 |

---

## 6. Open decisions, dependencies & risks

These must be resolved with NIS before or during design — the paper process absorbed them through human
discretion; a digital system cannot.

### 6.1 Hard go-live blockers
- **Privacy Policy & Terms of Use** — legally reviewed, not yet received (`REG-EXP-046`).
- **GM digital-signature legal standing** under Guyanese law (`REG-EXP-052`).

### 6.2 Policy calls (need management/legal ruling)
- **Foreign nationals / illegal entrants who gained employment** — handled ad hoc today, flagged
  verbatim "above our pay grade" (`REG-EXP-055`). Highest-sensitivity item. **Pending from client** —
  NIS to provide the ruling before this scenario can be designed.
- Late-registration penalty existence & enforcement sequence (`REG-EXP-012/013`).
- Multiple-employer contribution refund mechanics (`REG-EXP-024`). *(Change-of-ownership and
  branch/group-registration rules exist in NIS client docs per NIS 2026-07-09 — to be incorporated, not
  an open call; data-model support already present in `ER_BASIC2`/`ER_OWNER`.)*
- Whether to reject a self-employed payment below the re-assessed rate ("NIS doesn't refuse money",
  `REG-EXP-030`).

### 6.3 Data & migration risks
- **Suspense / invalid / temporary numbers** and the global-transfer/merge process — a dedicated
  session was explicitly requested by NIS's own Systems Analyst (`REG-EXP-016/017`).
- **Duplicate permanent numbers** from historical error; enrichment strategy for incomplete legacy
  records (`REG-EXP-025`).
- NIMS migration approach — direct DB access vs. extracts (`REG-EXP-025`).

### 6.4 Architecture decisions
- Centralised single Salesforce org vs. per-office partitioning (all 13 offices need access,
  `REG-EXP-049`).
- Elimination of physical file movement between offices at go-live (`REG-EXP-051`).

### 6.5 Source gaps still open (from the certified graph)
- G-2 RBAC grant cells · G-4 R400F5/F5A/F6 field content · G-7 contributions boundary (routes to the
  contributions slice + Weaver) remain open. G-1 physical card layout and G-3 reference-list content are
  **available in NIS client documentation** (per NIS 2026-07-09) — to be incorporated. G-5 portal domain
  is moot under the replacement approach.

---

## 7. Proposed delivery phasing

Phasing is driven by **dependency, not appetite**: blockers and the NIS-number algorithm gate the build;
REG-02 (close the transaction) is the anchor everything else hangs off; verification/workflow layers sit
on top of a working front door; and the compliance-first and credential work depends on prior SME/policy
resolution. Phases are indicative — sizing and sequencing are for the architect and PM to firm up.

| Phase | Theme | Scope (candidates / To-Be nodes) | Exit criteria / gate |
|---|---|---|---|
| **Phase 0** | **Unblock & discover** | Resolve Privacy Policy (`REG-EXP-046`) & GM digital-signature legal standing (`REG-EXP-052`); run the 2 promised SME sessions (self-employed compliance `REG-EXP-026`, suspense/invalid numbers `REG-EXP-017`); legacy data-quality profiling (`REG-EXP-025`); obtain RBAC grant matrix (`REG-EXP-043`, still outstanding); incorporate the 13-office list (`REG-EXP-050`), occupation/sector codes (`REG-EXP-042`), card layout & reference-list content from NIS client docs; confirm/replicate `CHK_FOR_UPDATE` (`REG-BR-4`) | Blockers cleared; migration approach chosen; policy calls in §6.2 answered or explicitly deferred with owners |
| **Phase 1** | **Close the transaction** (anchor) | REG-02 online employer + employee registration issuing real numbers; REG-05 validation-at-entry + check-digit + duplicate detection; REG-01 bot mitigation; REG-06 governed reference data; REG-08 Unicode/longer names + alias; `P_ER_SUBMIT`, `P_EE_SUBMIT`, `reg_person`/`reg_employer`/`reg_identifier` | Employer & employed-person can register end-to-end online and receive a number; core data model live & validated |
| **Phase 2** | **Verify & instrument** | REG-07 digital document verification (replaces Y-flag); REG-03 once-only TIN/business-reg verification (`interop`); REG-04 digital case tracking + SLA (`P_REG_CASE`); digital approval chains (`P_REG_APPROVE`); notifications (`REG-EXP-047/048` → BM-10); populated/enforced RBAC (`reg_accessmatrix`) | Approvals tracked & SLA-visible; documents verified digitally; applicants notified at each stage |
| **Phase 3** | **Complete the personas & credential** | Self-employed **compliance-first** path (`P_SE_COMPLIANCE`, `REG-EXP-029`); VC journey surfaced to existing holders only (`J-VC`, `REG-EXP-040`); REG-09 digital NIS card / verifiable credential; insured-person lifetime self-service forms (`P_EE_SELFSERVE` — R400F13/F23/F23A online) | All 4 contributor journeys live; digital credential issued; lifetime changes self-service |

**Note on assisted-digital parity (`BM-12`):** hinterland/remote and offshore-worker access
(`REG-EXP-027/056`) is a *cross-cutting* constraint that must accompany **every** phase that adds a
digital-only path — not a standalone phase. Flag it in each phase's design so digitisation doesn't
exclude users without reliable access.

---

## 8. Recommendations & next steps

1. **Anchor the programme on REG-02 (close the transaction).** Everything else (validation, case
   tracking, credential) hangs off the front door actually issuing numbers. The existing portal proves
   the direction, but the target is a new (Salesforce-based) platform **replacing** NIMS and that portal
   — plan for build-and-migrate, not extend-in-place.
2. **Run the two requested SME sessions first** — self-employed compliance assessment (`REG-EXP-026`)
   and suspense/invalid-number handling (`REG-EXP-017`). Both are load-bearing and both were promised
   by NIS staff.
3. **Escalate the two blockers now** — Privacy Policy and GM digital-signature legal standing — because
   they have external lead times independent of build.
4. **Commission a legacy data-quality profiling pass** to quantify duplicate/suspense numbers and name-
   truncation impact before committing to a migration approach.
5. **Incorporate the client-doc inputs and chase the RBAC grants.** The 13-office list (`REG-EXP-050`),
   occupation/sector codes (`REG-EXP-042`), card layout, and reference-list content are available in NIS
   client docs — fold them in. The RBAC grant matrix (`REG-EXP-043`) is still outstanding and blocks
   Salesforce profile/permission configuration.
6. **Take the foreign-national policy question to NIS management/legal as a distinct decision**, not a
   design assumption — it was explicitly flagged beyond the delivery team's authority.

---

*Prepared by Mary (Business Analyst). All findings grounded in the certified registration knowledge-
graph; open items flagged rather than resolved by inference. Ready for review — recommend a walkthrough
with NIS Records/Compliance stakeholders and the delivery architect before this feeds PRD/architecture.*
