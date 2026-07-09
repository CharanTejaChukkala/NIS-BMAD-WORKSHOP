# Business Requirements Document -- Cross-Cutting Foundational Spine

**NIS Guyana Discovery-to-Target-State Pipeline -- Projector output -- rebuild r2 (COR-1 amendment)**

> NIS Guyana — cross-cutting (foundational spine) · rebuild r2 · re-projected after COR-1 journey-scoping correction

## 0. How to Read This Document

This BRD is **generated mechanically from `06_tobe.json`** -- the architect-approved, human-gated to-be graph for the `cross-cutting` capability. It adds no logic and consults no prior BRD or Blue Prints document; every statement below is a direct rendering of a graph node (persona, journey, touchpoint, capability, process, system, data entity or business rule) or its `desc`/`prov` field. Where the source content itself references an open item (a gap, a deferred decision, a contradiction kept surfaced-not-merged), that is carried through verbatim as a flag for stakeholders -- it is not a new finding added here.

**Dual provenance.** Every node in the graph carries a `prov` block linking its content to (a) a decision-log id in `05_decision_log.md` (the human-dispositioned rule/content) and (b) a source `{file, locator}` (the certified as-is fact, stakeholder expectation, or benchmark it traces back to). This BRD reproduces that provenance at every level -- see the traceability appendix (Section 14) and the per-item tables throughout.

**What changed in this re-projection.** Correction **COR-1** (`05_decision_log.md §3`) added journey-scoped data edges (`{e, ops, journeys:[...]}`) to the two shared processes `P_SELFSERVE_STATUS` and `P_CASE` -- one entity can now appear as several edges with different operations and journey scope on the same process. No other graph content changed. This document adds one new section (Section 9, "Journey-Scoped Data Reach") to render that correction; everything else is the same mechanical rendering as the prior projection.

## 1. Purpose & Title

The cross-cutting to-be structure: the shared foundation — auth, master data, rules-as-code, RBAC, notifications, analytics, case management — that the line-of-business slices hang off, plus the statutory & governance framework.

## 2. Executive Summary

A composed to-be graph for the cross-cutting capability. Content is applied from the human-approved decision log (05_decision_log.md): certified as-is items carried/changed, decided enhancements added (new-from-intent / new-from-standard), the dropped item excluded, and deferred items NOT composed. Every node's rule/content traces to a decision-log id and a source {file, locator} (dual provenance, mode=to-be) held in each node's `prov` block and in 06_tobe.md. The STRUCTURE — how touchpoints sequence into journeys, how processes group under capabilities, and the capability boundaries — is the Composer's PROPOSAL. This is REBUILD r2, re-composed from the decision log after the architect recorded structural decisions in 06_structure_proposal.md (2026-07-08): beneficiary/pensioner split into its own persona (S-4); audit-trail access moved from analytics to RBAC (S-10); transactional/operational data mastered in legacy NIMS during Phase 1 while reference/master data moves to MDM immediately (S-11/S-12). It is not validated for projection until the architect confirms the rebuild.

> **Editorial note (Projector, not part of the graph text above):** the paragraph above is quoted verbatim from `06_tobe.json` `meta.lede` as authored by the Composer prior to the architect gate (including its trailing caveat, which the Projector never edits). The architect gate recorded **`GATE: APPROVED`** on `06_structure_proposal.md` on 2026-07-08, and was **re-approved on 2026-07-09** after correction **COR-1** (journey-scoped data edges on `P_CASE` and `P_SELFSERVE_STATUS`; the `P_SELFSERVE_STATUS` `contribution:R` edge was deliberately left **unscoped**, with the pensioner-vs-survivor visibility question deferred to SME — see Section 9 and Section 12). That re-approval is why the Projector is running again; the caveat in the quoted paragraph is preserved unedited per the guardrail against hand-editing graph content.

## 3. Strategic Framing

Cross-cutting is deliberately modelled as a **reusable foundational spine**, not a line-of-business journey set: the **Platform foundations** capabilities (authentication, MDM, rules-as-code, RBAC, interoperability, notifications, analytics, case management, dispute resolution, payment-data integrity) are **core** shared services the registration/benefits/contribution slices will invoke; the **Statutory &amp; governance** capabilities are **country**-specific (they encode Cap. 36:01 and its 16 subsidiary Regulations). The external self-service audience is split into two personas — the **insured contributor** (active contribution lifecycle) and the **beneficiary/pensioner** (benefit receipt, entitlement and claim/voucher status). During Phase 1 the two data platforms **coexist**: canonical/reference entities (insured, employer, contribution rates, org reference, benefit values) master in the new **MDM** immediately, while operational/transactional entities (contribution, benefit, claim, voucher) stay mastered in **legacy NIMS** with a planned later cutover. Contradiction C-4 is represented surfaced-not-merged: the statutory 14-day deadline (BR-56) and the operative 1-month practice (FRM-35) are both present as distinct rules.

## 4. Capability Portfolio (Epics)

Fifteen capabilities organize the cross-cutting spine into two domains. Each capability is tagged with a **reuse tier** (`country` = Guyana-specific statutory/regulatory framing; `core` = reusable service any NIS line-of-business slice can invoke).

### 4.1 Platform foundations

| ID | Capability | Reuse tier | Description | Trace | Processes |
|---|---|---|---|---|---|
| C_AUTH | Whole-of-government authentication | country | Authenticate NIS digital channels against Guyana's shared, Keycloak-based whole-of-government auth layer (SSO token); no bespoke NIS login. Distinct from biometric identity/de-dup (BM-03, deferred). | BM-01A | P_AUTH |
| C_SELFSERVICE | Online self-service access | core | Let insured contributors, beneficiaries and employers see and act on their own records, statements and statuses online — no self-service exists anywhere in the 357-node as-is graph. | BM-01 | P_SELFSERVE_STATUS |
| C_INTEROP | Registry interoperability (once-only) | country | API-based verification against external registries (GRA TIN, Commercial Registry) and internal cross-registration (Medical Section) so the citizen is not the integration layer. | BM-02 | P_INTEROP_VERIFY |
| C_MDM | Master data management & canonical model | core | Single governed source of truth for contribution rates and organisational reference data; canonical IP master with TIN folded in; baseline data-flow mapping feeds it. Masters the canonical/reference entities immediately (S-11). | BM-07/BM-16 | P_MDM_GOVERN, P_ARCH_BASELINE |
| C_RBAC | Role-based access control & security | core | Populate and enforce an RBAC policy over benefit/contribution data — the as-is REF23 access matrix is empty (zero access-control facts attested) — and govern Internal Audit's full, unrestricted audit-trail access (moved here from analytics per architect gate S-10). | BM-08/EXP-024 | P_RBAC |
| C_RULES | Rules-as-code / configurable statutory rules | country | Computable, machine-readable engine for statutory rates/thresholds/deadlines alongside the legal text — directly answers contradiction C-4 and configurability asks. | BM-05 | P_RULES_CONFIG |
| C_NOTIFY | Multi-channel notifications | core | SMS/mobile + email notification of claim/appeal deadlines, receipt confirmation and per-stage status — reduces time-bar risk under either C-4 figure. | BM-10 | P_NOTIFY |
| C_ANALYTICS | Analytics, actuarial & fraud monitoring | core | Continuous data-analytics/actuarial + fraud monitoring between the statutory 5-year reviews, with threshold-based anomaly alerting. (Auditor audit-trail access moved to C_RBAC per architect gate S-10.) | BM-11 | P_ANALYTICS |
| C_CASE | Case management & status tracking | core | Single case-based tracking for the statutory claims/appeal cascade end-to-end — targets NIS's own multi-year stuck-case failure mode. | BM-09 | P_CASE |
| C_DISPUTE | Data correction & dispute resolution | core | Tracked, audited correction/dispute workflow with a named decision authority — wrong-NIS-number correction, employer cessation, record merge/de-dup, extended-name support. | BM-15 | P_DISPUTE |
| C_PAYDATA | Payment-data integrity & entitlement view | core | Non-truncating structured payee-name standard (ISO 20022 lesson) plus a single real-time entitlement view across claim + coupon channels checked at issuance. | BM-13/BM-14 | P_PAYEE_CAPTURE, P_ENTITLEMENT_VIEW |

### 4.2 Statutory & governance

| ID | Capability | Reuse tier | Description | Trace | Processes |
|---|---|---|---|---|---|
| C_GOV | Fund governance & reporting | country | Cap. 36:01 Fund receipts/disbursements, interest & waiver, offence penalties, disclosure, penalty cap, annual report (s.36) and actuarial review (s.37). | PROC-1/BR-1..14 | P_GOVERN_FUND |
| C_CONTRIB_FW | Contribution & registration framework | country | Statutory classification, contribution thresholds/rates/ceilings, VC eligibility, and the registration/compliance forms (Schedule A Forms 1-2, Employer/Self-Employed). | BR-21..43/DE-85 | P_REG_CONTRIB |
| C_BENEFIT_FW | Benefit entitlement framework | country | s.19 benefit-type definitions and the operative benefit eligibility/rate rules (OAP, invalidity, survivor, sickness, maternity, funeral, industrial, constant attendance) with their value tables. | BEN-1..8/BR-61..114 | P_BENEFIT_DETERMINE |
| C_ADJUD | Statutory claims determination & appeals | country | Claim-determination deadlines and the appeal cascade (General Manager → Appeal Tribunal → Commissioner), medical certification, and the C-4 deadline pair (statutory vs operative). | PROC-3/4/BR-44..56 | P_ADJUDICATE_APPEAL |

## 5. Personas

| ID | Persona | Role | Goal | External? |
|---|---|---|---|---|
| employer | Employer | External · Contributor | Register the business once and remit correct contributions online without re-submitting paper | Yes |
| insured | Insured Contributor | External · Contributor | See my contributions, gaps and statements online without an office visit | Yes |
| beneficiary | Beneficiary / Pensioner | External · Benefit recipient | Claim benefits, see my entitlement and track claim/voucher status without an office visit | Yes |
| nisofficer | NIS Officer | Internal · Front / Back office | Administer records, payments and cases digitally with full status visibility | No |
| adjudicator | Statutory Adjudicator | Internal / Statutory · Claims & appeals | Determine claims and run the statutory appeal cascade correctly and within deadline | No |
| auditor | Internal Auditor | Internal · Audit & fraud oversight | Full audit-trail visibility and proactive anomaly detection between statutory reviews | No |
| sysadmin | System Administrator | Internal · Platform governance | Configure computable rules, govern master data and enforce access control | No |
| board | NIS Board & Executive | Internal · Governance | Govern the Fund — receipts, disbursements, annual reporting and actuarial review | No |

## 6. Journeys at a Glance

| ID | Persona | Journey | Outcome | Touchpoints | Trace |
|---|---|---|---|---|---|
| J1 | Insured Contributor | Access my contribution record & statements online | Insured contributor self-serves contribution status, gaps and statements without an office visit | T1, T2 | BM-01 |
| J2 | Employer | Register & remit via self-service | Employer registered with once-only verified identifiers, remitting online | T5, T6, T7, T8 | BM-01/BM-02 |
| J3 | NIS Officer | Administer records, payments & cases digitally | Officers work cases, corrections and payments with status visibility and clean payee data | T9, T10, T11 | BM-09/BM-13/BM-15 |
| J4 | Statutory Adjudicator | Determine claims & run the appeal cascade | Claims determined against statutory rules; appeals cascade GM → Tribunal → Commissioner within deadline | T12, T13 | PROC-3/BR-44..56 |
| J5 | Internal Auditor | Oversee, monitor & detect anomalies | Continuous audit-trail visibility and threshold-based fraud/actuarial alerts between statutory reviews | T14, T15 | BM-11 |
| J6 | NIS Board & Executive | Govern the Fund | Fund receipts/disbursements administered; annual report by 30 June; actuarial review every 5 years | T16, T17 | PROC-1/BR-1..14 |
| J7 | System Administrator | Configure & govern the shared platform | Computable rules, master data and access control governed centrally as the reusable spine | T18, T19, T20 | BM-05/BM-07/BM-08 |
| J8 | Beneficiary / Pensioner | View entitlement, claim benefits & track status online | Beneficiary/pensioner self-serves entitlement position and claim/voucher/query status without an office visit | T21, T22, T3, T4 | BM-01/BM-14 |

Full touchpoint-level sequencing (initiator, channel, description, triggered process) for every journey is rendered in the interactive map (`07_map.html`); the map's journey highlight for each of J1/J3/J8 now excludes any data edge scoped to a *different* journey, and its inspector marks a scoped edge "only J..." per the COR-1 correction described in Section 9.

## 7. Systems Landscape

| ID | System | Type | Mastered data entities |
|---|---|---|---|
| portal | Self-service portal (Experience Cloud) | channel | -- |
| officeapp | NIS office application | channel | -- |
| authgw | Shared whole-of-government auth (Keycloak) | external | Authentication token (idtoken), RBAC access-control policy (accessmatrix) |
| nims | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data | legacy | Contribution record (contribution), Benefit entitlement record (benefit), Benefit claim / case record (claim), Voucher / payment record (voucher) |
| core | NIS target core domain services | core | -- |
| mdm | Master data management platform | core | Insured Person master record (insured), Employer record (employer), Contribution rates / ceilings / penalty-% reference (contribrates), Benefit / pension / survivor % value tables (benefitvalues), Organisational reference data (orgref) |
| rulesengine | Rules-as-code engine | core | Codified statutory rules register (statute) |
| casemgmt | Case & dispute management | core | Data-correction / dispute case (disputecase), Medical certification record (medicalcert) |
| notify | Notification hub (SMS/mobile + email) | core | -- |
| analytics | Analytics, actuarial & fraud monitoring | core | Audit trail / activity log (auditlog) |
| interop | Interoperability / API gateway | external | -- |

## 8. Data Entities & Mastering Strategy

Per the architect-approved structural decisions S-11/S-12: **reference/master data** (person, employer, contribution rates, org reference, benefit value tables) masters in the **MDM** platform immediately; **transactional/operational data** (contribution, benefit, claim, voucher) stays mastered in **legacy NIMS during Phase 1** with a planned later cutover -- NIMS is an active Phase-1 master, not an empty legacy node. (Mastering assignment is unaffected by the COR-1 journey-scoping correction in Section 9 -- COR-1 scopes *who reads which entity through which journey*, not *where the entity is mastered*.)

| ID | Entity | Master system | Description |
|---|---|---|---|
| idtoken | Authentication token | Shared whole-of-government auth (Keycloak) (authgw) | Shared whole-of-government SSO token (Keycloak); NIS is one participating service. mode=to-be, trace BM-01A. |
| insured | Insured Person master record | Master data management platform (mdm) | Canonical person master: name (extended/accented), NIS number, DOB, TIN (folded in). Reference/master entity — masters in MDM immediately (S-11). Carries legacy DE person schema in canonical form. mode=to-be. |
| employer | Employer record | Master data management platform (mdm) | Registered business, identifiers (TIN, Business Registration), contribution obligations. Reference/master entity — masters in MDM immediately (S-11). Carries FRM-2 / legacy schema. mode=to-be. |
| contribution | Contribution record | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Per-member, per-period contribution line and status; carries legacy contribution schema. Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| contribrates | Contribution rates / ceilings / penalty-% reference | Master data management platform (mdm) | Canonical rate/ceiling/penalty-% reference (DE-85), adopted in its C-2 split-row form (1997: 1.79% / 1.88%); configurable via the rules engine (EXP-037/038). Reference/master entity — masters in MDM immediately (S-11). 'Various' spans open (G-19). mode=to-be. |
| benefit | Benefit entitlement record | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Approved entitlement, amount, schedule; single entitlement key across claim + coupon (BM-14). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). Carries s.19 benefit types (BEN-1..8). mode=to-be. |
| benefitvalues | Benefit / pension / survivor % value tables | Master data management platform (mdm) | Benefit-rate value tables (DE-95/98/99/100/102), corroborated by statute; reference/master entity — masters in MDM immediately (S-11). Full row-by-row certification of DE-98/99/100 open (G-14). mode=to-be. |
| claim | Benefit claim / case record | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Claim record, benefit type, checklist, decision fields; tracked as a case (BM-09). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| voucher | Voucher / payment record | NIMS legacy (Progress/4GL, OpenVMS) — Phase-1 master for transactional data (nims) | Voucher/payment with non-truncating structured payee name (BM-13) and tracked status (EXP-039). Operational/transactional entity — stays mastered in legacy NIMS during Phase 1 with a planned later cutover (S-11/S-12). mode=to-be. |
| orgref | Organisational reference data | Master data management platform (mdm) | Board, officers, divisions and the 14 regional offices + Head Office (DE-96 = 14 regional + 1 HQ per C-3; ACT-1..17). Reference/master entity — masters in MDM immediately (S-11). mode=to-be. |
| statute | Codified statutory rules register | Rules-as-code engine (rulesengine) | Computable, versioned register of statutory rates/thresholds/deadlines alongside legal text (BM-05). Holds the BR-* operative rules in machine-readable form. mode=to-be. |
| accessmatrix | RBAC access-control policy | Shared whole-of-government auth (Keycloak) (authgw) | Populated role-based access-control matrix (closes the empty REF23_Security_Access_Matrix, BM-08); also governs Internal Audit's audit-trail access (S-10). mode=to-be. |
| auditlog | Audit trail / activity log | Analytics, actuarial & fraud monitoring (analytics) | Time-stamped, user-attributed activity log; exportable for investigation. Access is governed by the RBAC policy (Internal Audit full access, EXP-024/026, per S-10); analytics reads it for anomaly detection. mode=to-be. |
| disputecase | Data-correction / dispute case | Case & dispute management (casemgmt) | Tracked correction/dispute case with named authority and audit trail (BM-15; wrong NIS number, cessation, de-dup). mode=to-be. |
| medicalcert | Medical certification record | Case & dispute management (casemgmt) | Med.1/Med.2 medical-certification forms and industrial-medical records (FRM-48/49, BR-101). FRM-49 form-label uncertain (G-21). mode=to-be. |

## 9. Journey-Scoped Data Reach (COR-1)

**Why this section exists.** `P_SELFSERVE_STATUS` (self-service status/statements, `C_SELFSERVICE`) and `P_CASE` (claim/appeal case management, `C_CASE`) are **shared processes**: each is triggered from more than one journey (`P_SELFSERVE_STATUS` from J1 and J8; `P_CASE` from J3 and J8). Before COR-1, a single unscoped `data` edge on a shared process meant *every* journey that triggers it appeared to read *every* entity the process touches -- which overstated what an insured contributor or a beneficiary actually sees. COR-1 (`05_decision_log.md §3`) fixes this by attaching a `journeys` qualifier to the edges that are journey-specific, while leaving genuinely cross-journey edges unscoped. Per the graph's own data contract, **one entity can appear as multiple edges on the same process** with different operations and different journey scope.

### 9.1 P_SELFSERVE_STATUS -- data edges

| Entity | Ops | Journey scope | Note |
|---|---|---|---|
| contribution | R | **Unscoped** (applies to every journey that triggers this process: J1, J8) | Deliberately left unscoped per COR-1: J1 (insured contributor) reads it via T2/EXP-006, but whether a J8 beneficiary/pensioner should also see it is **persona-ambiguous** (pensioner's own contribution history vs. a survivor-beneficiary's relationship to someone else's contributions) and is **deferred to SME** -- never scoped on guesswork. See Section 12 for the open-item entry. |
| voucher | R | J8 only | Beneficiary tracks voucher status (at NIS / posted / dispatched / on hold) via T22 (EXP-055/056). Not reachable from J1. |
| claim | R | J8 only | Beneficiary tracks claim/query status via T22 (EXP-056). Not reachable from J1. |

### 9.2 P_CASE -- data edges

| Entity | Ops | Journey scope | Note |
|---|---|---|---|
| claim | CRU | J3 only | Officer works the claim/appeal case end-to-end (T9/BM-09/EXP-003). |
| claim | R | J8 only | Beneficiary tracks their own claim status (T3/EXP-056). |
| disputecase | R | J3 only | Data-correction/dispute review is an officer function; the beneficiary self-service touchpoints (T3, T22) track claim/voucher/query status, **not** dispute cases. Not reachable from J8. |

### 9.3 Resulting per-journey data reach (traversal of all touchpoint-triggered processes)

Only J1, J3 and J8 trigger the two amended shared processes; the other five journeys (J2, J4, J5, J6, J7) are unaffected by COR-1.

| Journey | Reachable data entities | Explicitly excluded by journey scoping |
|---|---|---|
| **J1** (insured self-service: T1→P_AUTH, T2→P_SELFSERVE_STATUS) | `contribution`, `idtoken` | `claim`, `voucher` (both scoped to J8 only on `P_SELFSERVE_STATUS`) |
| **J3** (officer: T9→P_CASE, T10→P_DISPUTE, T11→P_PAYEE_CAPTURE/P_ENTITLEMENT_VIEW) | `claim` (CRU), `disputecase`, `voucher`, `benefit`, `insured`, `contribution`, `auditlog` -- unchanged full reach | -- (J3 reach is not narrowed by COR-1; officer touchpoints already carried the J3-scoped edges) |
| **J8** (beneficiary: T21→P_AUTH, T22→P_ENTITLEMENT_VIEW/P_SELFSERVE_STATUS, T3→P_CASE) | `benefit`, `claim`, `contribution`, `idtoken`, `voucher` | `disputecase` (scoped to J3 only on `P_CASE`) |

This matches the graph's intent as recorded in the persona/journey `desc` fields: J1's outcome text is "self-serves contribution status, gaps and statements" (no claim/voucher language); J8's outcome text is "self-serves entitlement position and claim/voucher/query status" (no dispute-case language); J3's outcome text is "work cases, corrections and payments" (dispute handling is explicitly an officer activity).

## 10. Cross-Cutting Business Rule Themes

The graph carries **37 typed rules** across the 17 processes, distributed by type:

| Rule type | Count | Example (ref) |
|---|---|---|
| policy | 19 | BM-01A |
| validation | 5 | BM-02 |
| calculation | 4 | BR-3/BR-4 |
| eligibility | 4 | BR-21..25 |
| routing | 3 | BM-02/SIG-002 |
| derivation | 2 | BM-07 |

COR-1 added journey scoping to `data` edges on `P_SELFSERVE_STATUS`/`P_CASE`, not to the `rules` array on either process -- the rule-type distribution above is unchanged from the prior projection. Every rule is rendered in full, with its process, type and functional-requirement text, per-process in `06_tobe.json`.

## 11. Process Portfolio (Features)

| Process ID | Process | Capability | Kind | System | Journey-scoped data edges (COR-1) |
|---|---|---|---|---|---|
| P_AUTH | Authenticate via shared government login | C_AUTH -- Whole-of-government authentication | journey | authgw | -- |
| P_SELFSERVE_STATUS | Serve record, statement & status online | C_SELFSERVICE -- Online self-service access | journey | portal | Yes -- see Section 9.1 |
| P_INTEROP_VERIFY | Verify external registry data once-only | C_INTEROP -- Registry interoperability (once-only) | journey | interop | -- |
| P_MDM_GOVERN | Govern canonical master data | C_MDM -- Master data management & canonical model | journey | mdm | -- |
| P_ARCH_BASELINE | Baseline current-state data-flow mapping | C_MDM -- Master data management & canonical model | independent | mdm | -- |
| P_RBAC | Administer & enforce RBAC and audit-access policy | C_RBAC -- Role-based access control & security | journey | authgw | -- |
| P_RULES_CONFIG | Configure & publish computable statutory rules | C_RULES -- Rules-as-code / configurable statutory rules | journey | rulesengine | -- |
| P_NOTIFY | Send deadline & status notifications | C_NOTIFY -- Multi-channel notifications | independent | notify | -- |
| P_ANALYTICS | Monitor analytics, actuarial & fraud | C_ANALYTICS -- Analytics, actuarial & fraud monitoring | journey | analytics | -- |
| P_CASE | Manage claim / appeal case & status | C_CASE -- Case management & status tracking | journey | casemgmt | Yes -- see Section 9.2 |
| P_DISPUTE | Resolve data-correction / dispute case | C_DISPUTE -- Data correction & dispute resolution | journey | casemgmt | -- |
| P_PAYEE_CAPTURE | Capture payee & payment data | C_PAYDATA -- Payment-data integrity & entitlement view | journey | core | -- |
| P_ENTITLEMENT_VIEW | Single entitlement view at issuance | C_PAYDATA -- Payment-data integrity & entitlement view | journey | core | -- |
| P_GOVERN_FUND | Administer Fund governance & reporting | C_GOV -- Fund governance & reporting | journey | core | -- |
| P_REG_CONTRIB | Register & classify contributors; compute contributions | C_CONTRIB_FW -- Contribution & registration framework | journey | core | -- |
| P_BENEFIT_DETERMINE | Determine benefit entitlement | C_BENEFIT_FW -- Benefit entitlement framework | journey | core | -- |
| P_ADJUDICATE_APPEAL | Adjudicate claim & run appeal cascade | C_ADJUD -- Statutory claims determination & appeals | journey | casemgmt | -- |

Per standing scope, this projection produces the map and BRD only -- no PRDs or backlog are generated or updated in this run. (`07_prds/` and `07_backlog.md` remain untouched from the prior run and are not indexed here; see the note at the end of this document.)

## 12. Open Items Already Flagged in the Graph

These are not new findings -- they are deferred/open items **already asserted inside the to-be graph's own node text** (capability/process descriptions, rule text and COR-1 provenance), surfaced here for stakeholder visibility. Resolution is upstream (Arbiter/Excavator re-run or SME interview), never a Projector patch.

| Node | Field | Flag text |
|---|---|---|
| P_SELFSERVE_STATUS | prov (COR-1) | "voucher:R and claim:R scoped to J8 (beneficiary entitlement view via T22; EXP-055/056); contribution:R left UNSCOPED because J1 (insured) reads it via T2/EXP-006 while the J8 reach is persona-ambiguous (pensioner history vs survivor-beneficiary) — flagged for architect per COR-1, never scoped on guesswork." **This is an open SME question, not a silently resolved one**: whether a beneficiary/pensioner's own self-service view should read `contribution` at all, and if so whose contribution history (their own prior contributions as a former contributor, or a deceased contributor's history as a survivor claimant), remains undecided. |
| C_AUTH (Whole-of-government authentication) | capability desc | Authenticate NIS digital channels against Guyana's shared, Keycloak-based whole-of-government auth layer (SSO token); no bespoke NIS login. Distinct from biometric identity/de-dup (BM-03, deferred). |
| P_AUTH rule BM-01A | rule text | NIS digital channels authenticate against the shared, Keycloak-based whole-of-government authentication layer (a common login/SSO token across participating Guyana government services). NIS does not build a bespoke login/SSO. Does not resolve biometric identity/de-dup (BM-03, deferred). |
| P_NOTIFY rule BM-10/EXP-030/031 | rule text | Notify at each registration stage (received, verified, approved, NIS number issued) and ahead of statutory claim/appeal/contribution deadlines, with defined fallback if a channel is invalid. (Timing/frequency/opt-out remain an open design decision — EXP-030, deferred.) |
| P_DISPUTE rule BM-15/EXP-045/046/047 | rule text | Correction/dispute cases (wrong NIS number, duplicate records, employer cessation) are tracked with a named correction authority and a full audit trail. (Who holds authority for EXP-046/047 needs an SME decision — deferred.) |
| P_REG_CONTRIB rule DE-85/C-2/G-19 | rule text | Contribution = insurable earnings × the statutory rate for the period; the penalty-% for the 1997 period is represented as the C-2 split rows (1.79% / 1.88%) from the authoritative raw dump. ('Various' 2007/2012/2017-19 spans remain open — G-19, deferred.) |
| P_BENEFIT_DETERMINE (Determine benefit entitlement) | process desc | Assess benefit eligibility and compute awards against the s.19 benefit-type definitions and the operative Benefit-Regulation rules and value tables. Statutory content carried verbatim from Cap. 36:01. Full row-by-row certification of DE-98/99/100 remains open (G-14, deferred). |
| P_BENEFIT_DETERMINE rule DE-95/98/99/100/102/G-14 | rule text | Benefit value % tables (DE-95/98/99/100/102) corroborate the statute (DE-95↔BR-70, DE-98↔BR-62/66); full row-by-row certification of DE-98/99/100 is still open (G-14, deferred). |
| contribrates (Contribution rates / ceilings / penalty-% reference) | data entity desc | Canonical rate/ceiling/penalty-% reference (DE-85), adopted in its C-2 split-row form (1997: 1.79% / 1.88%); configurable via the rules engine (EXP-037/038). Reference/master entity — masters in MDM immediately (S-11). 'Various' spans open (G-19). mode=to-be. |
| benefitvalues (Benefit / pension / survivor % value tables) | data entity desc | Benefit-rate value tables (DE-95/98/99/100/102), corroborated by statute; reference/master entity — masters in MDM immediately (S-11). Full row-by-row certification of DE-98/99/100 open (G-14). mode=to-be. |

## 13. Structural Rebuild Notes (carried from graph meta)

The graph is `rebuild r2`, re-composed after the architect gate recorded structural decisions (see `06_tobe.json` `meta.lede`, reproduced in Section 2 above): the beneficiary/pensioner persona and journey J8 were split out from the insured-contributor persona; audit-trail access moved from analytics to RBAC; and the mastering split between MDM (reference data, immediate) and legacy NIMS (transactional data, Phase 1) was finalised. Node-count: personas 8, journeys 8, touchpoints 22, capabilities 15, processes 17, systems 11, data entities 15, typed rules 37 -- matching `06_tobe.json` `meta` (unchanged by COR-1, which added edges to existing `data` arrays rather than new nodes).

**COR-1 amendment (this projection).** After the r2 structural approval, correction COR-1 (`05_decision_log.md §3`) added journey-scoped `data` edges to the two processes shared across journeys, `P_SELFSERVE_STATUS` and `P_CASE`, so that a shared process's data reach reflects which journey actually exercises which edge rather than the union of everything the process ever touches. The architect gate was re-approved on 2026-07-09 with three dispositions recorded on `06_structure_proposal.md`: (1) `P_SELFSERVE_STATUS`'s `contribution:R` edge stays **unscoped**, deferring the pensioner-vs-survivor visibility question to SME rather than guessing; (2) `disputecase` access is confirmed J3-only (beneficiaries do not track dispute cases); (3) J1 is confirmed to exclude claim/voucher reads (T3, the claim/voucher/query touchpoint, belongs to J8 only). See Section 9 for the full data-edge rendering and Section 12 for the open SME question.

## 14. Traceability & Provenance Appendix

Every node in `06_tobe.json` carries one or more `prov` entries of the form `{decision, file, locator}`. `decision` is the disposition recorded against a decision-log id in `05_decision_log.md` (e.g. `carry`, `change`, `new-from-intent`, `new-from-standard`); `file`/`locator` cite the certified as-is fact, stakeholder expectation, benchmark, or statute paragraph the content traces to. A representative sample follows (persona level, plus the two COR-1-amended processes); full per-node provenance is in `06_tobe.json`.

**employer -- Employer**

| Decision | Source file | Locator |
|---|---|---|
| carry (FRM-2, ACT batch) | 02_certified.md | FRM-2 Employer Registration; D9 F1_Employer / D11 |
| new-from-intent BM-01 | 05_decision_log.md | 2d BM-01; EXP-001 |

**insured -- Insured Contributor**

| Decision | Source file | Locator |
|---|---|---|
| carry (FRM-3/FRM-4; VC per s.15/BR-14) | 02_certified.md | FRM-3 Employed, FRM-4 Self-Employed; s.15 voluntary contributor |
| new-from-intent BM-01 | 05_decision_log.md | 2d BM-01; EXP-006/009/056 |

**beneficiary -- Beneficiary / Pensioner**

| Decision | Source file | Locator |
|---|---|---|
| carry (BEN-1..8, as experienced by a recipient) | 02_certified.md | cap36-01-fulltext.txt s.19(1)(a)(i)-(viii) benefit types |
| new-from-intent BM-14, EXP-039/055/056; persona driver EXP-013 (pensioner proof-of-life; biometric mechanism BM-03 deferred) | 05_decision_log.md | 2d BM-14; 2f EXP-039; EXP-013/SIG-003/SIG-008 |

**nisofficer -- NIS Officer**

| Decision | Source file | Locator |
|---|---|---|
| carry (ACT-1..17) | 02_certified.md | D3 org tables; D1 s.3 officers/divisions/offices |
| new-from-intent BM-09/BM-15 | 05_decision_log.md | 2d BM-09, BM-15; EXP-003/046/047 |

**adjudicator -- Statutory Adjudicator**

| Decision | Source file | Locator |
|---|---|---|
| carry (ACT-18..23, PROC-3/4) | 02_certified.md | Commissioner/Appeal Tribunal/Medical Board; Determination-of-Claims + Industrial Benefit Regs |
| carry/change (BR-44..50, BR-56, FRM-35) | 05_decision_log.md | 2a BR-56; 2c C-4 |

**auditor -- Internal Auditor**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-11; audit-trail access EXP-024/026 (governed via RBAC per S-10) | 05_decision_log.md | 2d BM-11; 2f EXP-024/026/027 |

**sysadmin -- System Administrator**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent/standard BM-05/BM-07/BM-08 | 05_decision_log.md | 2d BM-05, BM-07, BM-08; EXP-037/038/010 |

**board -- NIS Board & Executive**

| Decision | Source file | Locator |
|---|---|---|
| carry (ACT-1..10, BR-1..14, PROC-1) | 02_certified.md | D1 s.3 Board; ss.15-55 Fund rules; s.33/36/37 governance cycle |

**P_SELFSERVE_STATUS -- Serve record, statement & status online (COR-1 amended)**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-01, EXP-006/056 | 05_decision_log.md | 2d BM-01; EXP-006/009/056 |
| COR-1 — journey-scope shared-process data edges: voucher:R and claim:R scoped to J8; contribution:R left unscoped, flagged for architect, never scoped on guesswork | 05_decision_log.md | §3 COR-1 |

**P_CASE -- Manage claim / appeal case & status (COR-1 amended)**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-09, EXP-003 | 05_decision_log.md | 2d BM-09; EXP-003; SIG-006/007 |
| COR-1 — journey-scope shared-process data edges: claim split into CRU[J3] + R[J8]; disputecase:R scoped to J3 only | 05_decision_log.md | §3 COR-1 |

## GATE -- AWAITING HUMAN REVIEW

This BRD was generated mechanically from `outputs/cross-cutting/06_tobe.json` (architect-approved, rebuild r2, re-approved 2026-07-09 after COR-1). `outputs/cross-cutting/07_map.html` was regenerated from the same graph in this run. Per standing scope, `07_backlog.md` and `07_prds/` were **not** touched and remain exactly as produced in the prior run.

Please review specifically for:

1. **J1 (insured self-service) data reach** -- Section 9.3 shows J1 reaches only `contribution` and `idtoken`; confirm it correctly **excludes** `claim` and `voucher` (the previous leak this correction fixes).
2. **J8 (beneficiary) data reach** -- Section 9.3 shows J8 reaches `benefit`, `claim`, `contribution`, `idtoken`, `voucher`; confirm it correctly **excludes** `disputecase` (the previous leak this correction fixes).
3. **J3 (officer) data reach is unchanged** -- Section 9.3 confirms J3 retains full reach including `claim` (CRU), `disputecase`, and `voucher`.
4. **The open SME question is stated, not resolved** -- Section 9.1 and Section 12 flag that `P_SELFSERVE_STATUS`'s `contribution:R` edge is deliberately left unscoped pending an SME decision on pensioner-vs-survivor visibility. Confirm this reads as an open question awaiting disposition, not as a silently-made call.
5. General accuracy of Section 9 (the new section) against the underlying `06_tobe.json` `data` arrays on `P_SELFSERVE_STATUS` and `P_CASE`, and against the interactive map's per-journey highlighting/inspector behaviour in `07_map.html`.

Approve to close this re-projection, or return with corrections -- any correction to graph *content* routes back through the decision log, not a hand-edit here.
