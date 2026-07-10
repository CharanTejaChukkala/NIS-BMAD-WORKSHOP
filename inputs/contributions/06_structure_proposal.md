GATE: APPROVED (2026-07-09) — architect approved all structural choices S-0 through S-8 as proposed,
including the two shared-spine governance capabilities, target-state mastering, and the open
treatment of BR-4/ceiling-4way. Composer's to-be graph is validated for projection; Projector cleared.

# 06 — Structure Proposal: Contributions (Composer → Architect gate)

**Agents propose — humans dispose.** Rule *content* in `06_tobe.json` is APPLIED from the approved
decision log (`05_decision_log.md`, GATE: APPROVED 2026-07-09) and is **not** up for debate here. This
file lists every **structural** choice the Composer made — choices that are *not* facts from the
decision log — so a human **architect** can **approve, change, or reject** each one before the graph is
treated as validated and the Projector runs.

Legend for your decision column: **A** = approve · **C** = change (note the change) · **R** = reject.

---

## S-0 — Overarching stance: two external declare-and-pay journeys + one internal officer journey, on a shared parameter/data spine

**Choice.** Contributions is modelled as **two external journeys** — Employer schedule submission
(J-EMP) and Self-employed declaration/payment (J-SE) — plus **one internal journey**, Reconcile/post/
pursue (J-OFF). The four transactional capabilities (`C_EMP`, `C_SE`, `C_RECON`, `C_ARREARS`) invoke
**two shared-spine governance capabilities** (`C_PARAM` rate/ceiling/penalty parameters, `C_DATA`
data/interface/access/service) rather than each re-modelling parameter lookup and data plumbing.
**Rationale.** The certified as-is has exactly **two collection processes** (P-1 employer CS3, P-2
self-employed C100F1A) with genuinely different forms, actors, rates and deadlines — the natural
external grain. Reconciliation, posting, GL feed and arrears are one back-office spine (the certified
`ER_RECON_*`/`ER_PMT_*` model and BR-10 certification), so they are modelled once under an internal
journey, not duplicated per external journey. The rate/ceiling table and the data-dictionary/identity
concerns are cross-cutting to both external journeys, so they are shared-spine capabilities — mirroring
how the benefits slice used shared `C_ELIG`/`C_GOV` spines rather than per-branch copies.
**Note (intent not composed).** The decision log carries **no `new-from-intent` disposition**, so the
50 EXP intent items — including the entire **Voluntary-Contributor onboarding** journey (EXP-20..27)
and the detailed **arrears/DMU governance** (EXP-31..36) — are **not built as nodes**. They appear only
where an approved enhancement or a deferred/open flag cites them. If the architect wants VC onboarding
or DMU workflow as first-class structure, that requires an intent disposition upstream (Arbiter), not a
Composer decision here.
**Architect decision (A/C/R): ____**

---

## S-1 — Persona set (3)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-1a | Two external personas — **Employer** (A-1) and **Self-Employed Person** (A-2). | They file different instruments (CS3 vs C100F1A) under different rates/deadlines; certified as distinct actors. | ____ |
| S-1b | Collapse **N.I. Clerk (A-3)** + **Records & Payments Department (A-4)** into one internal **Contributions / R&P Officer** persona; specific roles kept in step actors / rule text. | Same precedent as benefits' single `benefitsofficer` and registration's `regofficer`; role granularity lives in `P_RECON`/`P_ARREARS` steps, not persona proliferation. | ____ |
| S-1c | **No Voluntary-Contributor persona and no Compliance/DMU persona.** | Both are intent-only (EXP journeys C, D); no `new-from-intent` disposition exists to ground them. Building them would invent nodes the log did not approve. | ____ |

**Alternative if you reject S-1b:** split a Cashier/EDU-Officer persona from a Finance-Controller
persona (EXP-38/39 describe a role-by-role split) — but that split is intent, not certified as-is.

---

## S-2 — Journey set & boundaries (3)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-2a | **J-EMP** = employer submit-and-pay (monthly/weekly/fortnightly folded into one journey). | Frequency is a schedule attribute, not a separate journey; the certified P-1 covers all frequencies. Weekly/fortnightly digitization specifics are OPEN in intent (EXP-11/14) — flagged, not built. | ____ |
| S-2b | **J-SE** = self-employed declare-and-pay (annual statement + monthly contribution folded). | The certified P-2 bundles the annual C100F1A statement with the monthly assessed contribution; one journey. | ____ |
| S-2c | **J-OFF** = one internal reconcile/post/arrears journey shared across both external types. | Reconciliation/posting/GL/arrears is one back-office spine; repeating it per external journey would duplicate P_RECON and P_ARREARS. | ____ |
| S-2d | **Arrears is a touchpoint on J-OFF (+ system-emitted notice touchpoints on J-EMP/J-SE)**, not its own journey. | Arrears is officer-worked; the claimant-facing side is just the notice. Full DMU workflow is intent-only (EXP-35/36), so no standalone journey. | ____ |

**Alternative if you reject S-2c:** split a separate finance/GL-integration journey from an
arrears/compliance journey (they use different systems). Folded here to keep three journeys.

---

## S-3 — Touchpoint ordering (11)

| Journey | Proposed order | Rationale | A/C/R |
|---|---|---|---|
| J-EMP | 1 sign in & start → 2 complete & submit (validated) → 3 pay & get receipt → 4 receive reminders/arrears notices | Auth (BM-04) → submit+compute (BM-01/16) → pay (BM-13) → system-emitted notices (BM-09). | ____ |
| J-SE | 1 sign in & eligibility check → 2 declare income & submit → 3 pay & get receipt → 4 receive assessment reminders | Auth+check (BM-04/05) → declare (BM-16) → pay (BM-13) → reminder campaign (BM-18). | ____ |
| J-OFF | 1 reconcile/validate/post → 2 certify SE contribution & feed GL → 3 manage interest & arrears | Mirrors the certified reconcile→post→pursue order; certification (BR-10) and GL feed before arrears. | ____ |

**Note (inferred ordering).** The certified as-is is paper-and-in-person and states no digital
sequence. The account-before-submit ordering, the placement of the pay-then-notify step, and the
officer step order are Composer **inferences** — carried but flagged. Please confirm they are
acceptable as inferences.
**Architect decision (A/C/R): ____**

---

## S-4 — Capability set & boundaries (6)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-4a | **Two collection capabilities** (`C_EMP`, `C_SE`), domain *Contribution collection (line of business)*. | One per certified external process; each owns its branch-specific rates/deadlines/forms. | ____ |
| S-4b | **Two processing capabilities** (`C_RECON` reconciliation/posting/GL, `C_ARREARS` late-payment/arrears). | Reconciliation and collections/enforcement are distinct back-office concerns with different systems (finance vs case management). | ____ |
| S-4c | **Two shared-spine governance capabilities** (`C_PARAM` parameters, `C_DATA` data/interface/access/service). | The rate/ceiling table and the data-dictionary/identity/SLA concerns are cross-cutting to every journey; modelling once avoids scattering them. | ____ |
| S-4d | **`C_PARAM` and `C_DATA` hold `kind: independent` governance processes** (P_PARAM_GOV, P_DATA_GOV), not journey-triggered. | Parameter change-control and data/access governance are not reached by any external touchpoint. | ____ |

**Alternative if you reject S-4c:** fold parameter values into each collection capability (but the
56-period table and the 4-way ceiling dispute would then be duplicated and harder to govern once).

---

## S-5 — Where enhancements are placed (fold vs. new capability)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-5a | **BM-01/BM-16** (structured interface, multi-step forms) fold into the two collection processes + `portal` system — not a standalone intake capability. | Submission is per-form; the digital channel is a shared system. | ____ |
| S-5b | **BM-07** (parameter governance) lives in `C_PARAM`/`P_PARAM_GOV`; **BM-17** (data dictionary) in `C_DATA`/`P_DATA_GOV`. | Keeps parameter and data-artifact governance in the shared spine. | ____ |
| S-5c | **BM-08/BM-09/BM-10** (interest engine, notifications, arrears cases) live in `C_ARREARS`/`P_ARREARS`. | Collections/enforcement is one workflow; the interest engine is un-parameterised pending BR-4. | ____ |
| S-5d | **BM-03/BM-11/BM-12** (API GL feed, segregation of duties, integration bus) live in `C_RECON`/`P_RECON`. | Reconciliation/posting/GL is where these controls and feeds belong. | ____ |
| S-5e | **BM-04** (Keycloak) and **BM-14/BM-15** (accessibility, reliability) live in `C_DATA`/`P_DATA_GOV` + the `authgw` system, reused not rebuilt. | Standing engagement decision (unified Keycloak); accessibility/SLA are cross-cutting service governance. | ____ |
| S-5f | **BM-13** (real-time receipt) is a payment touchpoint on both external journeys + the `payments` system. | Payment confirmation is per-payment, shared channel. | ____ |
| S-5g | **BM-05** (auto eligibility) folds into `P_SE_CONTRIB`; **BM-06** (e-signature) into both collection processes; **BM-18** (reminder campaign) into `P_SE_CONTRIB`/J-SE. | These attach to the certified process they modernise; BM-05 takes no position on the open VC-window tension (EXP-21). | ____ |

---

## S-6 — Data mastering & the legacy schema fold

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-6a | The 17 certified `CN_*`/`ER_*`/`IP_*`/`OTH_*`/`TB_*` schemas are **folded into 10 aggregate `con_*` entities**, not carried as 17 nodes. | Keeps the data layer legible; fold-provenance is preserved in each entity `desc`. Mirrors the benefits schema fold. | ____ |
| S-6b | Mastering: `con_schedule`/`con_wageequiv`/`con_recon`/`con_calendar` → **core**; `con_payment` → **payments**; `con_account`/`con_employer`/`con_contributor` → **mdm**; `con_parameter` → **rulesengine**; `con_schedulefile` → **interop**. | Domain records → contributions core; money → payments; reference/identity → MDM; parameters → rules engine; interface file → integration layer. Target-state mastering, consistent with benefits/registration. | ____ |
| S-6c | **`con_account`, `con_employer`, `con_contributor` flagged cross-capability** the Weaver resolves by NIS number / official code — NOT resolved in contributions. | They correspond to registration/cross-cutting canonical person/employer. Same pattern as benefits' `ben_person`. | ____ |
| S-6d | **DE-15 and DE-16 are NOT folded** (dropped, capability-boundary → Registration/Benefits). | Confirmed mis-scoped-by-folder against source content; recorded in the `deferred` block. | ____ |

**Alternative if you reject S-6b:** master the domain records in `contriblegacy` (the honest as-is
system of record) — this would surface a deliberate Weaver conflict against a target MDM/core. The
Composer chose target-state mastering; flag if you prefer the conflict surfaced.

---

## S-7 — Process granularity (6)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-7a | **One process per external journey** (`P_EMP_SCHED`, `P_SE_CONTRIB`), holding that journey's certified BRs. | Branch BRs belong with the branch; parameter lookup delegated to `C_PARAM`. | ____ |
| S-7b | **`P_RECON` and `P_ARREARS` are separate processes** under separate capabilities. | Reconciliation/posting and interest/arrears are different lifecycles on different systems. | ____ |
| S-7c | **`P_PARAM_GOV` and `P_DATA_GOV` are `kind: independent`** (governance), not journey-triggered. | Parameter and data/access governance are not reached by any external touchpoint. | ____ |
| S-7d | **BR-9′ is applied on BOTH `P_EMP_SCHED` (period-correct rate for backdated schedules) and `P_PARAM_GOV` (the 56-period governance rule).** | The corrected residual is both an operational rule and a governance fact; each placement is labelled. | ____ |

---

## S-8 — What was deliberately NOT structured into the graph (the load-bearing calls)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-8a | **BR-4 (interest MODEL)** is an `open` item on `P_ARREARS`, **not a built rate/model**; `BM-08` is a mechanism only and must not hard-code a rate. | `defer — needs SME`; the 1.63% figure is attested but flat-vs-BoG-rate is unresolved (EXP-33). No value invented. | ____ |
| S-8b | **Ceiling 4-way**: only BR-7's **$280,000/mth eff. 01-JAN-2020** is built (on `con_parameter`/`P_PARAM_GOV`); the other three figures are an `open` Weaver flag. | Cross-capability reconciliation is the Weaver's job (XREF-1/C-2/CEILING-4WAY); not resolved locally. | ____ |
| S-8c | **A-5, DE-15, DE-16, P-3** are **not built** (capability-boundary drops); **BM-02** not built (travels with DE-16 to Benefits). | Recorded in the JSON `deferred` block with re-enter routes so they return without re-deriving. | ____ |
| S-8d | **GAP-1, GAP-2-D7, GAP-6, GAP-7, EXP-48** are **`open` flags on adjacent nodes**, never fabricated content. | `defer — needs source/SME` / intent-only; re-enter upstream. | ____ |
| S-8e | **GAP-5** (C100F1A duplicate) carries the contributions fact on `con_contributor`, flagged Weaver — **not merged** with registration. | Entity resolution across capabilities is the Weaver's job by official code. | ____ |
| S-8f | The `contriblegacy` legacy system is the **source of the folded schema**, but domain records master in **target-state** systems (S-6b), not in the legacy system. | Consistency with a target-state graph; migration mapping out of scope. | ____ |

---

## Summary for sign-off

- **Validation:** PASS — 0 errors, 0 warnings (`build.py`, run to a scratch path).
- **Counts:** 3 personas · 3 journeys · 11 touchpoints · 6 capabilities · 6 processes · 12 systems ·
  10 data entities (≈79 relational edges).
- **NEEDS SME CERTIFICATION carried forward:** **7** high-stakes rules — DE-14, BR-1, BR-2, BR-3, BR-5,
  BR-6, BR-7. (BR-4, the 8th SME-flagged item, is **deferred** and not built as certified content.)
- **BR-9 → BR-9′:** the quarantined rule is replaced by the corrected 56-period residual (built, not
  the original).
- **Deferred / unresolved (not composed): 14 items** — 2 needs-SME (BR-4, GAP-7), 4 needs-source
  (GAP-1, GAP-2-D7, GAP-2-D6, GAP-6), 4 capability-boundary drops (A-5, DE-15, DE-16, P-3), 1
  enhancement drop (BM-02), 1 Weaver duplicate (GAP-5), 1 Weaver ceiling cluster (XREF-1/C-2/
  CEILING-4WAY), 1 intent-only open (EXP-48).
- **Load-bearing structural calls to weigh first:** S-0 (two external + one internal journey, no
  intent-derived VC/DMU journeys), S-1c (no VC/Compliance personas — intent not disposed), S-4c
  (two shared-spine governance capabilities), S-6b/S-6c (target-state mastering; three cross-capability
  entities for the Weaver), and S-8a/S-8b (BR-4 interest MODEL and the 4-way ceiling both surfaced
  OPEN, never resolved).

**Until this file is signed off, `06_tobe.json` is NOT validated for projection.** On approval (or a
fresh `GATE: APPROVED` at the top), the Projector may run for `contributions`.

---

## GATE — ARCHITECT APPROVAL REQUIRED

**Owner: human architect (per CLAUDE.md — the Architect gate).** This is a **HARD STOP**. The
contributions to-be graph is **NOT validated for projection** until a human architect signs off the
structural choices S-0 through S-8 above. Rule *content* traces to the approved decision log; graph
*structure* (journey shape, touchpoint order, capability boundaries, the schema fold and mastering) is
**proposed** here and **disposed** by the architect. The Composer does not approve its own structure.

**Validation result:** PASS — 0 errors, 0 warnings (`tools/requirements-structure-map/scripts/build.py`).
**Node counts:** 3 personas · 3 journeys · 11 touchpoints · 6 capabilities · 6 processes · 12 systems ·
10 data entities.
**Deferred / unresolved items:** **14** (see summary above).

Please check in particular:
1. **S-0 / S-1c** — that modelling only the two certified external processes + one internal journey
   (and **not** building the intent-only Voluntary-Contributor or DMU workflows) is the right scope,
   given there is no `new-from-intent` disposition in the decision log.
2. **S-8a** — that **BR-4 (interest MODEL) is represented OPEN, not resolved**: the 1.63% figure is
   attested but no rate/model is built, and BM-08 is a mechanism only.
3. **S-8b** — that the **4-way ceiling confusion** carries only the certified as-is **$280,000** value
   with the dispute flagged for the Weaver, not resolved here.
4. **S-6b/S-6c** — target-state mastering vs. the surfaced-Weaver-conflict alternative, and the three
   cross-capability entities left for the Weaver.
5. The **inferred touchpoint orderings** (S-3 note) are acceptable as inferences.
6. The **7 NEEDS SME CERTIFICATION rules** remain flagged (not treated as production-final).

**Architect Decision (2026-07-09): APPROVED — all of S-0 through S-8 as proposed**, including S-0
(two external + one internal journey, no intent-derived VC/DMU journeys), S-8a (BR-4 interest MODEL
held open), S-8b (ceiling 4-way flagged for Weaver, only BR-7 built), S-6b/S-6c (target-state
mastering, three cross-capability entities for the Weaver), and the inferred touchpoint orderings.
Composer's to-be graph is validated for projection. The Projector may run for `contributions`.
