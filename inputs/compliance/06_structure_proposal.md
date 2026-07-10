GATE: APPROVED (2026-07-09) — architect approved all structural choices S-0 through S-8 as proposed,
including modelling Temporary/Standard/Trusted Traders as one certificate journey (not three branch
journeys), the shared adjudication spine, and the open treatment of C-1/C-2/G-7. Composer's to-be
graph is validated for projection; Projector cleared.

# 06 — Structure Proposal: Compliance (Composer → Architect gate)

**Agents propose — humans dispose.** Rule *content* in `06_tobe.json` is APPLIED from the approved
decision log (`05_decision_log.md`, GATE: APPROVED 2026-07-09) and is **not** up for debate here.
This file lists every **structural** choice the Composer made — choices that are *not* facts from
the decision log — so a human **architect** can **approve, change, or reject** each one before the
graph is treated as validated and the Projector runs.

Legend for your decision column: **A** = approve · **C** = change (note the change) · **R** = reject.

---

## S-0 — Overarching stance: two applicant-facing determination journeys on a shared adjudication spine

**Choice.** Compliance is modelled as **two external determination journeys** — Apply for a
Compliance Certificate (`J-CERT`, covering Temporary/Standard/Trusted Traders) and Apply for a
Non-Liability determination (`J-NL`) — that share one internal **Investigate/verify/approve/issue**
adjudication journey (`J-ADJ`), plus a **Monitor & enforce** journey (`J-ENF`) and a third-party
**Verify a certificate** journey (`J-VERIFY`). The three certificate categories are **one journey
with a category-determination step and category-specific rules**, not three journeys; the shared
mechanics (investigation, NIMS verification, approval hierarchy, issuance/dispatch, lifecycle
tracking) live once in the `C_ADJUD` spine rather than being re-modelled per category or per
determination type.
**Rationale.** The certified as-is treats all three certificate categories under one process (P-1,
"Issuance of Compliance Certificate"), and explicitly says Standard intake mirrors Temporary (BR-19)
and Trusted Traders mirrors Standard (BR-35) — the differences are eligibility/fee/validity *rules*,
not different journeys. Non-liability is genuinely different (different applicant intent, different
output F-9, an inferred process P-2), so it earns its own journey. Enforcement and third-party
verification are distinct downstream/parallel flows. This mirrors the benefits slice's approved
"line-of-business journeys on a shared spine" pattern.
**Architect decision (A/C/R): ____**

---

## S-1 — Persona set (3)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-1a | One external **`applicant`** persona folding Employer (A-1), Self-Employed (A-2) and the employed/over-60 non-liability applicant class (ENH-C-03/EXP-C-03). | They all file an application through the same front door; the applicant sub-class drives which form/rules apply, not a separate lane. | ____ |
| S-1b | A **`verifier`** persona = third party relying on a certificate (Tender Board A-13, counterparty). | The verification portal (ENH-C-12) is genuinely third-party-facing; A-13 already receives the government-tender copy (BR-25). | ____ |
| S-1c | Collapse the **internal hierarchy** (A-3 Clerk, A-4 Cashier, A-5 Inspector/Senior Inspector, A-6 Chief Inspector/Office Manager/Local Office Supervisor, A-7 Head Office/Area Manager, A-8 AGM-Ops, A-9 Chief Mgmt Auditor, A-10 GM, A-11 District Inspector, A-12 Office Supervisor, A-15 Chief Inspector) into ONE `complianceofficer` persona, roles preserved as step actors / rule text. | Same precedent as benefits' single `benefitsofficer` and registration's `regofficer`; role granularity lives in process/rule text, not persona proliferation. | ____ |

**Note.** A-14 (National Insurance Board) is **not** made a persona — it is a cross-capability
(debt) touchpoint referenced in `comp_employer`/`C_ELIG` and carried forward for the Weaver.
**Alternative if you reject S-1a:** split a distinct `nonliability-applicant` persona (employed/
over-60) from the certificate `applicant` — flagged because EXP-C-03 treats it as a distinct class,
though it requests a distinct *form*, not necessarily a distinct persona.

---

## S-2 — Journey set & boundaries (5)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-2a | **One certificate journey (`J-CERT`)** covering Temporary + Standard + Trusted Traders, not three journeys. | P-1 is one process; intake mirrors across categories (BR-19/BR-35); differences are rules. | ____ |
| S-2b | **Non-liability is its own journey (`J-NL`)**, not folded into J-CERT. | Different applicant intent (proving non-liability), different output (F-9), a distinct inferred process (P-2). | ____ |
| S-2c | **Internal adjudication is one shared journey (`J-ADJ`)** invoked by both J-CERT and J-NL, not touchpoints duplicated on each. | Investigation/NIMS-verification/approval/issuance is one back-office spine; repeating it would duplicate P_ADJUDICATE. | ____ |
| S-2d | **Enforcement is its own journey (`J-ENF`)**, separate from the disapproval *decision* (which stays an outcome of J-CERT/J-ADJ). | The notice→prosecute→court escalation (EXP-C-06/07) is a distinct downstream flow driven by non-compliance, with its own case model. | ____ |
| S-2e | **Third-party verification is its own journey (`J-VERIFY`)**. | Different persona (verifier), different channel (public portal); ENH-C-12/13. | ____ |

**Alternative if you reject S-2a:** model Temporary/Standard/Trusted Traders as three branch
journeys on the shared spine (mirrors benefits' five branch journeys). Flagged because it would make
the fee/validity/eligibility differences more visually prominent at the cost of three near-identical
intake journeys.

---

## S-3 — Touchpoint ordering (16) — **inferred, please confirm**

| Journey | Proposed order | Rationale | A/C/R |
|---|---|---|---|
| J-CERT | 1 sign in & start → 2 pay fee & submit + eligibility check → 3 track status → 4 receive decision/certificate | Auth → submit + automated debt/court check → visibility → outcome. | ____ |
| J-NL | 1 start (employed-person form) → 2 submit evidence & determine ground → 3 receive letter | Dedicated form first; ground determined on evidence; letter issued. | ____ |
| J-ADJ | 1 work queue & assign investigation → 2 inspect & complete report → 3 verify NIMS & cross-module → 4 approve/disapprove, sign, dispatch, log | Mirrors the certified adjudication order; investigation/verification are distinct gates before issue. | ____ |
| J-ENF | 1 auto monthly notice → 2 Notice to Produce & escalate → 3 track plaint/summons/hearing/warrant | Presumptive-debt notice first; escalation then court tracking. | ____ |
| J-VERIFY | 1 verify (QR/number) → 2 see live status | Lookup first; live status is the deeper view. | ____ |

**Note (inferred ordering).** The certified as-is is paper-and-in-person and does not state a
digital sequence. The auth-before-submit ordering, the placement of the system-initiated monthly
notice at the head of J-ENF, and the split of "decision" (J-CERT seq 4) from "enforcement" (J-ENF)
are Composer **inferences** — carried but flagged. Please confirm they are acceptable as inferences.
**Architect decision (A/C/R): ____**

---

## S-4 — Capability set & boundaries (7)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-4a | **Two line-of-business capabilities** — `C_CERT` (certificate determination) and `C_NL` (non-liability determination). | Each owns its own eligibility/fee/validity or grounds rules; they are the two determination products. | ____ |
| S-4b | **Five shared-spine / governance capabilities** — `C_ADJUD` (investigation/approval/issuance), `C_ENF` (enforcement), `C_ELIG` (cross-module eligibility & inactivity), `C_VERIFY` (verification & live status), `C_GOV` (documents/signatures/data). | Adjudication, enforcement, eligibility-gating, verification and document governance are cross-cutting concerns better modelled once than scattered across the two LoB capabilities. | ____ |
| S-4c | **`C_ELIG` is flagged a cross-capability boundary** with debt-management (A-14, disapproval grounds (a)/(f)) — resolved by the Weaver, not here. | BR-12/EXP-C-02 depend on DMU/Courts facts that belong to other slices; the Composer does not reach across. | ____ |
| S-4d | **`C_GOV` folds document control + form numbering + digital signatures + ISO documented-information + OCR pipeline** into one governance capability (single `P_DOC_GOV`, `kind: independent`). | These are all non-transactional governance concerns; one capability keeps the count manageable. | ____ |

**Alternative if you reject S-4b:** fold `C_ADJUD`/`C_ELIG` content into `C_CERT`/`C_NL` (fewer
shared capabilities, but adjudication and eligibility get repeated per determination type).
**Alternative if you reject S-4d:** split digital signatures (ENH-C-08) into a separate
signature/identity capability.

---

## S-5 — Where enhancements are placed (fold vs. new capability)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-5a | **ENH-C-01 (no-hard-stop matrix)** lives in `C_ADJUD`/`P_ADJUDICATE` as a signatory-agnostic policy rule + touchpoints, NOT resolving C-1. | It replaces the hardcoded BR-23/BR-27 tiers without naming a signatory; C-1 stays open. | ____ |
| S-5b | **ENH-C-02/04 (cross-module check, inactivity)** live in `C_ELIG`/`P_ELIG_CHECK`, invoked by both determination journeys via a step. | Keeps eligibility-gating in one place; the debt/court boundary is a Weaver concern. | ____ |
| S-5c | **ENH-C-05 (lifecycle tracking)** replaces DE-2/DE-3 as a policy in `C_ADJUD` + a "track status" touchpoint. | Reuses the case platform; the certified ledgers become a tracked case object. | ____ |
| S-5d | **ENH-C-06/07 (enforcement, monthly notice)** are their own `C_ENF`/`P_ENFORCE`. | Enforcement is a distinct staged workflow (notice→court) with its own case record. | ____ |
| S-5e | **ENH-C-08/09/10/11/14 (signatures, ISO docs, form numbering, register, OCR)** live in `C_GOV`/`P_DOC_GOV`. | All document/data-governance controls; grouped rather than scattered. | ____ |
| S-5f | **ENH-C-12/13 (verify, live status)** are their own `C_VERIFY`/`P_VERIFY` + `J-VERIFY`. | A genuinely new third-party-facing channel the as-is has no home for. | ____ |
| S-5g | **ENH-C-15 (TT scope review)** and **ENH-C-17 (payment reconciliation)** fold into `C_CERT`/`P_CERT_APPLY`; **ENH-C-16 (appeals referral)** folds into `C_ADJUD`/`P_ADJUDICATE` as a Weaver-boundary policy. | Each attaches to the closest certified anchor (TT product / fee intake / investigation record). | ____ |

---

## S-6 — Data mastering & the as-is fold

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-6a | The certified ledgers/entities (DE-1/DE-2/DE-3) and the 9 forms (F-1..F-9) are **folded into 9 aggregate `comp_*` entities**, not carried as separate per-form/per-ledger nodes. | Keeps the data layer legible; fold-provenance preserved in each entity's `desc`. | ____ |
| S-6b | `comp_application`/`comp_certificate`/`comp_disapproval` master in **`casemgmt`**; `comp_nonliability`/`comp_investigation` in **`core`**; `comp_screen` in **`nims`** (honest as-is system of record for the compliance screen); `comp_eligibility` in **`interop`**; `comp_docregister` in **`docregister`**; `comp_employer` in **`mdm`**. | Cases → case platform; domain records → core; the NIMS screen stays mastered in NIMS; parameters/documents/identity to their governance systems. | ____ |
| S-6c | **`comp_employer`** and **`comp_eligibility`** are flagged **cross-capability boundaries** the Weaver resolves by official code — NOT resolved in compliance. | `comp_employer` corresponds to the canonical Employer / NIS Board (A-14); `comp_eligibility` depends on debt/court facts owned elsewhere. Same pattern as benefits' `ben_person`/`ben_contribution`. | ____ |

**Alternative if you reject S-6b:** master `comp_certificate`/`comp_application` in `nims`
(the honest legacy system of record) instead of the target-state case platform — this would surface
a deliberate Weaver conflict against a target-state case-management platform. The Composer chose
target-state mastering (consistent with benefits); flag if you prefer the conflict surfaced.

---

## S-7 — Process granularity (7)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-7a | **One process per capability** (`P_CERT_APPLY`, `P_NL_DETERMINE`, `P_ADJUDICATE`, `P_ENFORCE`, `P_ELIG_CHECK`, `P_VERIFY`, `P_DOC_GOV`). | Keeps the process layer aligned 1:1 with capabilities at this grain; each holds its capability's certified rules. | ____ |
| S-7b | **`P_ADJUDICATE` is one shared process** invoked by both determination journeys, `emits` T-CERT4 + T-NL3. | Approval/verification/issuance is one back-office mechanism. | ____ |
| S-7c | **`P_DOC_GOV` is `kind: independent`** (governance, not journey-triggered). | Document/data governance is not reached by any applicant touchpoint. | ____ |
| S-7d | **`P_NL_DETERMINE` carries the certified non-liability *rules* but is an inferred *process* placeholder** — its `open` flag states the SOP is not fully specified (P-2/G-5, defer — needs source). | Applies the decision-log disposition: the grounds are certified, the procedure is not. | ____ |
| S-7e | **The C-1 signatory (BR-23/BR-27) is an `open`-flagged rule in `P_ADJUDICATE`**, not an operative rule; no signatory edge is asserted on F-7. | Contradictions surfaced, never merged; the Arbiter/Composer does not pick a signatory. | ____ |

---

## S-8 — What was deliberately NOT structured into the graph

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-8a | **C-1 (signatory), C-2 (F-1/F-2 revision), G-7 (D12 membership)** are **open items**, not built values. | `defer — needs SME`; contradictions/anomalies surfaced never merged. Each has an explicit `open` flag; C-2 keeps F-1/F-2 carried with the revision key held. | ____ |
| S-8b | **P-2/G-5 (Non-Liability SOP) and G-1..G-4 (D4-D7 scans)** are **absent as procedure/content** — flagged on the adjacent node, never fabricated. | `defer — needs source`; re-enter upstream. P_NL_DETERMINE is a placeholder; ENH-C-14 only benchmarks the OCR pipeline pattern. | ____ |
| S-8c | **GAP-debt (grounds a/f + Board agreement)** is carried as an informational cross-capability flag, **not merged**. | `carry — to Weaver`; the canonical Employer/debt/Board entity resolution is the Weaver's. | ____ |
| S-8d | The `nims` legacy system is modelled as the master of the **compliance screen only** (`comp_screen`); cases/certificates master in **target-state** systems (see S-6b). | Consistency with a target-state graph; migration mapping is out of scope here. | ____ |

---

## Summary for sign-off

- **Validation:** PASS — 0 errors, 0 warnings (`build.py`, run to a scratch path).
- **Counts:** 3 personas · 5 journeys · 16 touchpoints · 7 capabilities · 7 processes · 13 systems ·
  9 data entities (≈ 88 relational edges).
- **NEEDS SME CERTIFICATION carried forward:** 25 distinct high-stakes rules (BR-4/5/7/11/12/14/15/
  16/17/18/31/32/33/34/36..46), each `cert`-flagged.
- **Deferred / unresolved (not composed as fact):** C-1 (signatory, BR-23/BR-27 held) · C-2 (F-1/F-2
  revision) · G-7/D12 (membership) · P-2/G-5 (Non-Liability SOP) · G-1..G-4 (D4-D7 scans) · GAP-debt
  (→ Weaver). All 17 enhancements composed as `mode: enhancement`.
- **Load-bearing structural calls to weigh first:** S-0 (two determination journeys on a shared
  spine), S-2a (one certificate journey vs three category journeys), S-2d (enforcement as its own
  journey), S-3 note (inferred orderings), S-4b/S-4c (five shared-spine capabilities; the C_ELIG debt
  boundary), S-6b/S-6c (target-state mastering + the two Weaver boundaries), S-7d/S-7e (the P-2
  inferred placeholder and the C-1 open-rule treatment).

**Until this file is signed off, `06_tobe.json` is NOT validated for projection.** On approval (or a
fresh `GATE: APPROVED` at the top), the Projector may run for `compliance`.

---

## GATE — ARCHITECT APPROVAL REQUIRED

**Owner: human architect (per CLAUDE.md — the Architect gate). This is a HARD STOP.** The compliance
to-be graph in `06_tobe.json` is **NOT validated for projection** until a human architect signs off
the structural choices S-0 through S-8 above. Rule *content* traces to the approved decision log;
graph *structure* (the journey shape, touchpoint order, capability boundaries, the data fold and
mastering) is **proposed** here and **disposed** by the architect. **The Composer does not approve
its own structure, and the Projector must not run before this sign-off.**

Please check in particular:
1. **S-0 / S-2a** — the two determination journeys on a shared `C_ADJUD`/`J-ADJ` spine, and modelling
   Temporary/Standard/Trusted Traders as **one** certificate journey (vs three branch journeys).
2. **S-8a / S-7e** — that the **open contradictions are represented as open, not resolved**: C-1
   signatory (BR-23/BR-27 held, no signatory on F-7), C-2 F-1/F-2 revision key held, G-7 D12
   membership held — and that you agree F-1/F-2 should be carried with the revision held rather than
   omitted.
3. **S-7d / S-8b** — that **P-2 (Non-Liability SOP) is a placeholder** carrying certified grounds but
   no asserted procedure (defer — needs source), and G-1..G-4 stay absent.
4. **S-6c / S-4c** — the two **cross-capability boundaries** (`comp_employer`, `comp_eligibility`)
   and the **GAP-debt** flag left for the Weaver, and **S-6b** target-state mastering vs. the
   surfaced-Weaver-conflict alternative.
5. **S-3 note** — the **inferred touchpoint orderings** are acceptable as inferences.

**Validation result:** PASS — 0 errors, 0 warnings.
**Node counts:** 3 personas · 5 journeys · 16 touchpoints · 7 capabilities · 7 processes · 13 systems
· 9 data entities.
**Deferred / unresolved items held open (not composed as resolved fact):** 6 — C-1, C-2, G-7/D12,
P-2/G-5, G-1..G-4, GAP-debt (plus BR-23/BR-27 held open under C-1).

**Architect Decision (2026-07-09): APPROVED — all of S-0 through S-8 as proposed**, including S-0/S-2a
(one certificate journey covering all three categories, not three branch journeys), S-2d (enforcement
as its own journey), S-8a/S-7e (C-1/C-2/G-7 held open, no signatory/revision/membership asserted),
S-7d/S-8b (P-2 as a placeholder, no SOP invented), S-6b/S-6c (target-state mastering, two
cross-capability boundaries for the Weaver), and the inferred touchpoint orderings. Composer's to-be
graph is validated for projection. The Projector may run for `compliance`.
