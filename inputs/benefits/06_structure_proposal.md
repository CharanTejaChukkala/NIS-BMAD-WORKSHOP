GATE: APPROVED (2026-07-09) — architect disposed S-0 through S-8 below (see "Architect Decisions"
section before the original GATE section). Composer's to-be graph is validated for projection;
Projector is cleared to run.

# 06 — Structure Proposal: Benefits (Composer → Architect gate)

**Agents propose — humans dispose.** Rule *content* in `06_tobe.json` is APPLIED from the approved
decision log (`05_decision_log.md`, GATE: APPROVED 2026-07-09) and is **not** up for debate here. This
file lists every **structural** choice the Composer made — choices that are *not* facts from the
decision log — so a human **architect** can **approve, change, or reject** each one before the graph is
treated as validated and the Projector runs.

Legend for your decision column: **A** = approve · **C** = change (note the change) · **R** = reject.

---

## S-0 — Overarching stance: benefits is a branch-organized line-of-business slice on a shared spine

**Choice.** Benefits is modelled as **five claim journeys by benefit branch** (Long-Term,
Survivors/Death/Funeral, Short-Term, Industrial, CARICOM) plus **three supporting journeys** (Receive &
manage payment; Provider onboarding & medical evidence; internal Adjudicate/approve). The five branch
claims do **not** each re-model eligibility, medical evidence, adjudication, payment or governance —
those are **five shared-spine capabilities** (`C_ELIG`, `C_MEDEVID`, `C_ADJUD`, `C_PAY`, `C_GOV`) the
branches invoke.
**Rationale.** NIS's own materials (Scout `00_context.md`) organize benefits by the three branches
crossed with functional lines; the corpus (D4 booklet, D1 memo, D2 deck) is branch-structured. But the
mechanics (eligibility check, medical assessment, approval hierarchy, disbursement) are common across
branches — modelling them once avoids five near-identical copies and mirrors how the certified as-is
already shares P-7 (encashment), P-10 (vetting) and the BN_* data model across benefit types.
**Architect decision (A/C/R): ____**

---

## S-1 — Persona set (7)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-1a | Split four **external claimant-side** personas — Claimant (A-1), Employer (A-2), Self-Employed (A-3), Survivor/Dependant (A-12). | Each files or contributes to claims differently (employer completes SB1/IB1; self-employed vetted against receipts; survivor is death-triggered). Certified as distinct actors. | ____ |
| S-1b | A **Pensioner/Nominee** persona (A-9 + A-10 folded) for the payment/life-certificate/nomination journey. | A-9 and A-10 are two sides of the same payee-delegation flow (P300F3); the pensioner is a distinct post-award actor, not a claimant. | ____ |
| S-1c | A **Provider** persona = Medical Practitioner + institutional care provider (A-6 external side + BM-14/BM-15). | Medical-evidence submission, practitioner verification and institutional onboarding are all "provider-facing"; one persona keeps the layer readable. | ____ |
| S-1d | Collapse the **internal hierarchy** (Benefits Officer A-5, NI Clerk A-8, Medical Board/Adviser A-6, General Manager A-7) into ONE `benefitsofficer` persona, roles preserved as step actors / rule text. | Same precedent as registration's single `regofficer`; role granularity lives in `P_ADJUDICATE`/`P_MED_EVIDENCE` rules, not persona proliferation. | ____ |

**Note.** A-6 (Medical) appears in **two** personas: as an external certifier under `provider` and as
the internal Medical Board under `benefitsofficer`. Flagged deliberately — if you prefer a single
`medical` persona spanning both, that is a one-line change.

**Alternative if you reject S-1d:** model Medical Board and General Manager as separate personas
(the GM has a statutory annuity-substitution power, BR-21).

---

## S-2 — Journey set & boundaries (8)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-2a | **Five claim journeys by benefit branch** (J-LTB, J-SURV, J-STB, J-IND, J-CARICOM), not one journey per benefit (25 benefits) nor one "claim" journey. | Branch is the natural claimant-facing grain; each branch has genuinely different eligibility/rate/duration rules and forms. One-per-benefit would bloat; one-for-all would hide branch differences. | ____ |
| S-2b | **Old Age + Invalidity share J-LTB**; **Sickness + Maternity + grouped Care share J-STB**; **Injury + IMC + Disablement + Constant Attendance + Provisional Assessment share J-IND**. | These are the three statutory branches from the Scout briefing and the D4 booklet's own grouping. | ____ |
| S-2c | **Survivors' + Industrial-Death + Funeral share one J-SURV** (life-event: death). | All three are death-triggered and a survivor typically initiates them together; this is also where the BR-19 (Survivors/B-5) vs BR-20/21 (Industrial Death/B-7) attribution correction is enforced. | ____ |
| S-2d | **CARICOM totalisation is its own journey (J-CARICOM)**, not folded into J-IND Disablement. | It has a distinct cross-border data exchange (BM-09), its own Action Sheet (F-10) and calc (BR-28), and a partner-scheme actor. | ____ |
| S-2e | **Payment/life-cert/nomination is a separate journey (J-PAY)**, not touchpoints on each claim journey. | Post-award payment management is shared across all awarded benefits; modelling it once avoids repeating BR-7/BR-53/EFT in five journeys. | ____ |
| S-2f | **Officer adjudication is one internal journey (J-OFF)**, shared across all five claim types. | Approval/verification/assessment/authorization is one back-office spine; repeating it per branch would duplicate P_ADJUDICATE five times. | ____ |
| S-2g | **Provider onboarding + medical-evidence submission share J-PROV.** | Both are provider-facing and both feed the shared `C_MEDEVID` capability. | ____ |

**Alternative if you reject S-2c:** split Funeral into its own journey (it has a non-relative payee
rule, BR-23, and no contribution-record calc). Flagged because Funeral is arguably a distinct
life-event from Survivors' Pension.

---

## S-3 — Touchpoint ordering (27)

| Journey | Proposed order | Rationale | A/C/R |
|---|---|---|---|
| J-LTB | 1 sign in & start → 2 submit + eligibility check → 3 track status → 4 decision/payment notification | Auth (BM-05) → submit (BM-01) + automated check (BM-07) → visibility (BM-02) → notify. | ____ |
| J-SURV | 1 report death & start → 2 submit documents/evidence → 3 decision/payment notification | Death event first; the distinct Survivors/Industrial-Death/Funeral rule sets are applied at seq 2. | ____ |
| J-STB | 1 start claim → 2 submit medical cert + employer statement → 3 decision/payment notification | Short-term claims hinge on the medical certificate + earnings statement (BM-08). | ____ |
| J-IND | 1 report accident & start → 2 submit accident/medical/injury docs → 3 attend Medical Board assessment → 4 decision/payment notification | Disablement requires a Medical Board % assessment (BR-25/26/27) as a distinct gate. | ____ |
| J-CARICOM | 1 start claim → 2 electronic exchange with partner scheme → 3 decision notification | The cross-border data exchange (BM-09, system-initiated) sits between intake and decision. | ____ |
| J-PAY | 1 choose/receive payment (EFT default) → 2 submit Life Certificate → 3 nominate person to act | Payment method first; life-cert and nomination are recurring post-award actions. | ____ |
| J-PROV | 1 onboard as provider → 2 submit e-evidence + verify practitioner → 3 periodic compliance renewal | Onboarding precedes evidence submission; renewal is periodic thereafter. | ____ |
| J-OFF | 1 work queue & route → 2 verify eligibility/contributions → 3 assess medical/disablement → 4 approve/authorize/appeals | Mirrors the certified adjudication order; doc/eligibility/medical are distinct gates before approval. | ____ |

**Note (inferred ordering).** The account-before-submit and report-death-before-submit orderings, and
the placement of the system-initiated CARICOM exchange (T-CAR2) between intake and decision, are
Composer **inferences** — the certified as-is is paper-and-in-person and does not state a digital
sequence. They are carried but flagged; please confirm the orderings are acceptable as inferences.
**Architect decision (A/C/R): ____**

---

## S-4 — Capability set & boundaries (10)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-4a | **Five branch-adjudication capabilities** (`C_LTB`, `C_SURV`, `C_STB`, `C_IND`, `C_CARICOM`), domain *Benefit branch (line of business)*. | One capability per statutory branch; each owns its branch-specific eligibility/rate/duration rules. | ____ |
| S-4b | **Five shared-spine capabilities** (`C_ELIG`, `C_MEDEVID`, `C_ADJUD`, `C_PAY`, `C_GOV`), domains *Shared benefit spine* / *Benefit data & governance*. | Eligibility calc, medical evidence, adjudication/appeals, disbursement and data/parameter/access governance are cross-branch concerns; better modelled once than scattered across five branch capabilities. | ____ |
| S-4c | **`C_GOV` folds data model + parameter engine + longitudinal history + staff access** into one governance capability (two independent processes `P_DATA_GOV`, `P_ACCESS_GOV`). | These are all non-transactional governance concerns; a single capability keeps the count manageable. | ____ |
| S-4d | **No per-branch eligibility/medical/payment capabilities.** | Would duplicate the shared spine five times; branches reference it instead. | ____ |

**Alternative if you reject S-4b:** fold `C_ELIG`/`C_MEDEVID`/`C_PAY` content into each branch
capability (fewer shared capabilities, but eligibility automation, medical exchange and disbursement
get repeated per branch). **Alternative if you reject S-4c:** split staff-access (BM-17) into its own
`C_ACCESS` capability.

---

## S-5 — Where enhancements are placed (fold vs. new capability)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-5a | **BM-01 (online submission)** is a policy rule + touchpoint in each branch claim, plus the `portal` channel — NOT a standalone "intake capability". | Submission is per-branch (different forms); the digital channel is a shared system. | ____ |
| S-5b | **BM-07 (auto eligibility)** and **BM-16 (parameter engine)** live in `C_ELIG` / `P_ELIG_CALC`, invoked by branch claims via a step. | Keeps eligibility logic in one place; branches delegate rather than each automating. | ____ |
| S-5c | **BM-02 (status/notifications)** is modelled as **system-initiated notification touchpoints emitted by `P_ADJUDICATE`** + a "track status" touchpoint, reusing `casemgmt`/`notify`. | Reuses the case/notification platform; keeps claim status visible without a bespoke tracking service. | ____ |
| S-5d | **BM-06 (appeals)** is its own process `P_APPEAL` under `C_ADJUD`, backed by the legacy `BN_APPEAL` structure (DE-10). | Appeals is a distinct staged workflow with its own case record; the product lead decided to implement it. | ____ |
| S-5e | **BM-05 (Keycloak auth)** and **BM-17 (RBAC)** live in `P_ACCESS_GOV` + the `authgw` system, reused not rebuilt. | Standing engagement decision (MEMORY: unified Keycloak identity) — never a bespoke NIS login. | ____ |
| S-5f | **BM-15 (provider onboarding)** is its own process `P_PROVIDER_ONBOARD` + `ben_provider` entity + `J-PROV` journey. | It is an entire administrative sub-process the certified corpus is silent on; it needs its own home. | ____ |

---

## S-6 — Data mastering & the legacy schema fold

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-6a | The ~40 legacy `BN_*` tables (DE-1..DE-13) + EFT file (DE-14) are **folded into 10 aggregate `ben_*` entities**, not carried as 40 data-entity nodes. | Keeps the data layer legible while preserving the fold-provenance in each entity's `desc`; mirrors registration's fold of 18 IP_/ER_ schemas into 2 entities. | ____ |
| S-6b | `ben_claim` masters in **`casemgmt`**; `ben_person`/`ben_benefit`/`ben_beneficiary`/`ben_contribution` in **`mdm`**; `ben_disablement`/`ben_carecoupon`/`ben_medevidence`/`ben_provider` in **`core`**; `ben_payment` in **`payments`**; `ben_appeal` in **`casemgmt`**; `ben_parameter` in **`rulesengine`**. | Claims/appeals → case platform; reference/identity → MDM; domain records → benefits core; money → payments; parameters → rules engine. | ____ |
| S-6c | **`ben_person`** (insured person) and **`ben_contribution`** (wage/contribution history) are flagged **cross-capability boundaries** the Weaver resolves by NIS number — NOT resolved in benefits. | `ben_person` corresponds to registration/cross-cutting `insured`; contribution history belongs to the contributions slice. Same pattern as registration's G-7. | ____ |

**Alternative if you reject S-6a:** carry each `BN_*` table as its own data-entity node (~40 nodes,
field-for-field, but an unreadable L6 layer). **Alternative if you reject S-6b:** master `ben_claim`
and the domain records in `benefitslegacy`/`nims` (the honest as-is system of record) — this would
surface a deliberate Weaver conflict against a target-state MDM/case platform. The Composer chose the
target-state mastering; flag if you prefer the conflict surfaced.

---

## S-7 — Process granularity (13)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-7a | **One process per branch claim** (`P_*_CLAIM`), holding that branch's certified BRs as `rules`. | Branch BRs (eligibility/rate/duration) belong with the branch; the shared engine is delegated to via a step. | ____ |
| S-7b | **`P_ELIG_CALC` is a single shared process** invoked by all branches, not per-branch eligibility. | The automated ledger check + parameter lookup is one mechanism. | ____ |
| S-7c | **`P_MED_EVIDENCE` and `P_PROVIDER_ONBOARD` are separate processes** under `C_MEDEVID`. | Evidence submission (per claim) and provider onboarding (periodic, institution-level) are different lifecycles. | ____ |
| S-7d | **`P_ADJUDICATE` and `P_APPEAL` are separate processes** under `C_ADJUD`. | Approval/authorization and grievance-handling are distinct workflows. | ____ |
| S-7e | **`P_DATA_GOV` and `P_ACCESS_GOV` are `kind: independent`** (scheduled/governance), not journey-triggered. | Reference-data/parameter governance and access-control governance are not reached by any claim touchpoint. | ____ |
| S-7f | **BR-19/BR-20/BR-21 attribution correction is enforced in `P_SURV_CLAIM` rule text** (BR-19→B-5; BR-20/21→B-7; A-7 approves BR-21), each rule explicitly labelling its benefit. | Applies the §2B decision-log correction as the Composer was instructed; leaves no implicit Survivors association for the Industrial-Death rules. | ____ |

---

## S-8 — What was deliberately NOT structured into the graph

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-8a | **C-3/BR-14 (widower age), C-1 (ceiling), C-2/BR-3-floor** are **open items**, not built values. | `defer — needs SME`; contradictions are surfaced never merged. Each has an explicit `open` flag on its node; C-2 keeps BR-3's calc structure with the floor unresolved. | ____ |
| S-8b | **B-26, F-4, BR-41/P-11 and GAP-01..18** are **absent as content** — flagged in adjacent node desc, never fabricated. | `defer — needs source`; re-enter upstream. GAP-19/BR-55 is dropped entirely. | ____ |
| S-8c | **BM-03, BM-04, BM-10, BM-12** are **not built at all**. | `drop — ignored for now` (product lead); recorded in the JSON `deferred` block with revisit notes so they can return without re-deriving. | ____ |
| S-8d | The `benefitslegacy` legacy system is modelled as the **source of the folded schema**, but domain records master in **target-state** systems (see S-6b), not in the legacy system. | Consistency with a target-state graph; the migration mapping is out of scope here. | ____ |

---

## Summary for sign-off

- **Validation:** PASS — 0 errors, 0 warnings (`build.py`, run to a scratch path).
- **Counts:** 7 personas · 8 journeys · 27 touchpoints · 10 capabilities · 13 processes · 11 systems ·
  12 data entities (≈147 relational edges).
- **NEEDS SME CERTIFICATION carried forward:** 38 distinct high-stakes rules (the 40 certified SME
  rows minus BR-14 [not built, deferred] and BR-50 [de-duped into BR-29]); BR-3 among them is
  structure-only with its floor flagged unresolved; BR-26 at the human-corrected value (multiple of 10).
- **Deferred / unresolved (not composed):** 4 needs-SME (C-1, C-2, C-3/BR-14) · 4 needs-source
  review items (B-26, F-4, BR-41, P-11) · 18 gap-ledger rows · 1 dropped gap (GAP-19/BR-55) · 4 dropped
  enhancements (BM-03/04/10/12).
- **Load-bearing structural calls to weigh first:** S-0 (branch journeys on a shared spine), S-1c/S-1d
  (provider persona; A-6 in two personas; single officer persona), S-2c (Survivors+Industrial-Death+
  Funeral in one journey — where the BR-19/20/21 correction lives), S-3 note (inferred orderings),
  S-4b (five shared-spine capabilities vs per-branch), S-6a/S-6b/S-6c (schema fold, target-state
  mastering, and the two cross-capability boundaries for the Weaver).

**Until this file is signed off, `06_tobe.json` is NOT validated for projection.** On approval (or
`GATE: APPROVED` at the top), the Projector may run for `benefits`.

---

## Architect Decisions (2026-07-09) — GATE: APPROVED

Reviewed for legal/coverage/stakeholder-intent risk first (see human note above S-8), then disposed
each structural section. All **A (approve)**, as proposed, with the reasoning discussed:

- **S-0 (branch journeys + shared spine): A.** Matches how NIS's own materials already group benefits;
  avoids five near-identical copies of eligibility/medical/adjudication/payment logic.
- **S-1 (personas), including S-1d (collapsed `benefitsofficer`): A.** Confirmed consistent with the
  precedent already set and approved in `outputs/registration/06_structure_proposal.md` (S-1b:
  registration's internal approval hierarchy — Inspector, Records Officer, GM-for-VC — was likewise
  collapsed into one `regofficer` persona, with specific statutory roles preserved in rule text, not
  as separate persona lanes). Benefits' `benefitsofficer` follows the same pattern; A-6 (Medical)
  legitimately appears in both `provider` (external certifier) and `benefitsofficer` (internal Board)
  since those are genuinely different capacities. The GM's BR-21 annuity-substitution power stays an
  explicit edge, not lost to the persona fold.
- **S-2 (journey set), including S-2c (Survivors + Industrial-Death + Funeral in one death-triggered
  journey): A.** Matches how families actually experience a death — one front door, underlying
  branch-specific rules still apply separately.
- **S-3 (touchpoint ordering, inferred): A.** Sensible common-sense ordering, explicitly labelled as
  inference (not a stated as-is fact), easy to revise later.
- **S-4 (capability set, shared spine vs. per-branch): A.** Follows directly from S-0.
- **S-5 (enhancement placement): A.** Follows directly from S-0/S-4.
- **S-6 (data mastering), including S-6b (target-state systems, not legacy, as system of record): A.**
  Assumes migration into the new case-management/MDM/payments/rules-engine platforms being designed by
  this project, consistent with how registration was already mastered.
- **S-7 (process granularity): A.** Follows directly from S-0.
- **S-8 (deferred items — open contradictions, gap-ledger rows, dropped enhancements): A, unchanged.**
  Per the human note above: the CARICOM-scope gap (S-2d — only Disablement modelled, 14/15 CARICOM
  Action-Sheet forms unread), the Undrawn Benefit gap (B-26), and the overseas medical-care FX gap
  (GAP-18/S-2) are **kept open**, to be checked with stakeholders when drafting the BRD from this
  graph — not resolved or blocked on here.

**Composer's to-be graph (`06_tobe.json`) is now validated for projection. The Projector may run for
`benefits`.**

---

## GATE — AWAITING HUMAN REVIEW *(superseded — see "Architect Decisions" above; GATE: APPROVED)*

**Owner: human architect (per CLAUDE.md — the Architect gate).** This is a HARD STOP. The benefits
to-be graph is **NOT validated for projection** until a human architect signs off the structural
choices S-0 through S-8 above. Rule *content* traces to the approved decision log; graph *structure*
(journey shape by branch, touchpoint order, capability boundaries, the schema fold and mastering) is
**proposed** here and **disposed** by the architect. The Composer does not approve its own structure.

Please check in particular:
1. The **branch-journey grouping** (S-2) and that **Survivors + Industrial-Death + Funeral in one
   journey** (S-2c) with the **BR-19→B-5 / BR-20+21→B-7** attribution correction (S-7f) is correct.
2. The **three open contradictions/deferred rules are represented as open, not resolved** (S-8a) —
   C-1 ceiling, C-2/BR-3 floor, C-3/BR-14 widower age — and that you agree BR-3 should carry its calc
   structure with the floor held unresolved rather than being omitted.
3. The **38 NEEDS SME CERTIFICATION rules** remain flagged (not treated as production-final) and
   **BR-26** carries at the human-corrected value (multiple of 10).
4. **S-6c** — the two cross-capability boundaries (`ben_person`, `ben_contribution`) left for the
   Weaver, and **S-6b** target-state mastering vs. the surfaced-Weaver-conflict alternative.
5. The **inferred touchpoint orderings** (S-3 note) are acceptable as inferences.

**Human note (2026-07-09):** Architect reviewed for legal/coverage/stakeholder-intent risk before
disposing S-0..S-8. Findings — the CARICOM-scope gap (only Disablement modeled, 14/15 Action-Sheet
forms unread, per GAP-01/S-2d), the Undrawn Benefit gap (B-26), and the overseas medical-care FX gap
(GAP-18/S-2) — are **kept as open gaps, not resolved now**. Decision: verify these with stakeholders
when drafting the BRD from this graph, rather than blocking the structure gate on them today. No
change to S-8a/b/c's disposition of open items/gaps as a result.

**Do not run the Projector until this file carries a fresh `GATE: APPROVED`.**
