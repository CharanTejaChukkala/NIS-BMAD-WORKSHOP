GATE: APPROVED (2026-07-09) — architect approved all structural choices S-0 through S-8 as proposed,
including all four refund categories in one journey, the Undrawn Benefit cross-link to `benefits.B-26`,
and the prominent open-not-invented treatment of G-A. Composer's to-be graph is validated for
projection; Projector cleared.

# 06 — Structure Proposal: refunds-appeals (Composer → Architect gate)

**Agents propose — humans dispose.** Rule *content* in `06_tobe.json` is APPLIED from the approved
decision log (`05_decision_log.md`, GATE: APPROVED 2026-07-09) and is **not** up for debate here.
This file lists every **structural** choice the Composer made — choices that are *not* facts from the
decision log — so a human **architect** can **approve, change, or reject** each one before the graph
is treated as validated and the Projector runs.

Legend for your decision column: **A** = approve · **C** = change (note the change) · **R** = reject.

---

## S-0 — Overarching stance: three claimant life-events on a shared internal spine

**Choice.** Refunds-appeals is modelled as **three claimant-facing journeys** — Apply for a refund
of contributions (`J-REFUND`), Claim an Undrawn Benefit (`J-UB`), Lodge & escalate an appeal
(`J-APPEAL`) — plus **two internal/adjudication journeys**: Conduct the Appeal Tribunal hearing
(`J-TRIB`) and the shared Process/verify/approve/notify/disburse spine (`J-OFF`). The three claimant
journeys do **not** each re-model intake, case routing, correspondence or records — those are
**four shared-spine capabilities** (`C_INTAKE`, `C_CASE`, `C_NOTIFY`, `C_RECORDS`) they invoke.
**Rationale.** The certified as-is (D3 refund routing, D1/D6 Undrawn Benefit, D2 appeal) is three
genuinely different instruments, but they share one internal mechanism: a Compliance → Finance →
Records routing chain (BR-8), templated notification letters (BR-9/F-5/F-6), and (in to-be) digital
intake + case tracking. Modelling those once mirrors the benefits slice's shared-spine pattern and
avoids three near-identical copies.
**Architect decision (A/C/R): ____**

---

## S-1 — Persona set (6)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-1a | Split **four external** personas — Refund Applicant (A-1), Employer (A-2, employer-share refund payee), Undrawn Benefit Claimant (A-14 enum + B-1), Appellant (A-12). | Each initiates a different instrument; the employer is a distinct payee for Cat.3/Cat.4; the UB claimant is death-triggered. Certified as distinct actors. | ____ |
| S-1b | **Appeal Tribunal (A-13) is its own persona**, not folded into the internal hierarchy. | The Tribunal is an *independent* statutory adjudicator that decides appeals *against* the GM — folding it into `nisofficer` would misrepresent its independence. | ____ |
| S-1c | Collapse the **internal hierarchy** (GM A-3, Compliance Section A-4, Inspector A-5, Senior/Chief Inspector A-6/A-7, Head Clerk A-8, Clerical Officer A-9, Head Office Manager A-10, Finance Controller A-11) into ONE `nisofficer` persona; roles preserved as step actors / rule text. | Same precedent as benefits' single `benefitsofficer` and registration's `regofficer`; role granularity lives in `P_ROUTING`/`P_REFUND_CLAIM` rules, not persona proliferation. The GM's approval authority (BR-17) stays an explicit rule. | ____ |

**Alternative if you reject S-1c:** model the General Manager as a separate persona (the GM is the
decision-maker whose decisions are appealed, and the UB approver — arguably a distinct actor).

---

## S-2 — Journey set & boundaries (5)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-2a | **One refund journey (`J-REFUND`) covers all four certified categories**, not one journey per category nor a split employee/employer refund. | All four run through the same intake → verify → Finance → Records → notify spine (BR-8/BR-9); the category differences are eligibility/amount/payee rules, not different journeys. | ____ |
| S-2b | **Undrawn Benefit is its own journey (`J-UB`)**, not folded into the refund journey. | UB is a distinct death-triggered estate benefit (F-1, BR-13..18), a different claimant and payee, and the anchor for the `benefits.B-26` cross-link — it warrants its own front door. | ____ |
| S-2c | **Appeal lodgement/escalation (`J-APPEAL`) is separate from the Tribunal hearing (`J-TRIB`).** | The appellant-facing lodge/track/escalate flow and the Tribunal-facing convene/hear/decide flow have different personas (appellant vs tribunal) and different enhancements (BE-9/10/11/12/13 vs BE-14/15/16/18). | ____ |
| S-2d | **A shared internal journey (`J-OFF`)** carries routing, verification, GM approval, disbursement and correspondence for all three claimant instruments. | Repeating BR-8/BR-9/BR-17 in each claimant journey would duplicate the back-office spine; modelling it once mirrors benefits' `J-OFF`. | ____ |

**Alternative if you reject S-2a:** split the employer-share refund (Cat.3/Cat.4, payable to the
employer, persona `employer`) into its own journey `J-EMP-REFUND`. Flagged because the payee and
claimant differ for those two categories — but the processing spine is identical, so the Composer
kept them in one journey with the employer noted as payee.

**Alternative if you reject S-2c:** fold the Tribunal hearing into `J-APPEAL` as later touchpoints
(fewer journeys, but the tribunal persona and hearing-capture enhancements get less prominence).

---

## S-3 — Touchpoint ordering (18)

| Journey | Proposed order | Rationale | A/C/R |
|---|---|---|---|
| J-REFUND | 1 sign in & start (CR-66) → 2 submit + entitlement/date-reconciliation check → 3 track status → 4 decision/payment notification | Auth (BE-21) → submit (BE-1/BE-2) + reconcile (INT-4/BE-6) → visibility (BE-13) → notify (BE-4). | ____ |
| J-UB | 1 start claim (B700F1) → 2 submit documents/evidence → 3 decision/payment notification | Estate/funeral evidence + $750k threshold applied at seq 2; GM approval → notify. | ____ |
| J-APPEAL | 1 lodge Notice of Appeal (AT4, 2-month deadline) → 2 escalate (AC-1 → courts) & track → 3 status lookup → 4 tribunal outcome notification | Lodge within deadline first; escalation and status are recurring; outcome letter last. | ____ |
| J-TRIB | 1 convene & record panel → 2 conduct hearing (human-certified speech-to-text) → 3 record decision/medical referral/classify | Panel/mode first; hearing; then decision + classification. | ____ |
| J-OFF | 1 work queue & route → 2 verify eligibility/evidence/employer dates → 3 GM approve & authorize payment → 4 generate & dispatch correspondence | Mirrors the certified routing/signature order (BR-8); verify → approve → notify. | ____ |

**Note (inferred ordering).** The account-before-submit ordering, the placement of the
date-reconciliation check before a Cat.1 grant, and the escalation/status sequencing are Composer
**inferences** — the certified as-is is paper-and-in-person and states no digital sequence. Carried
but flagged; please confirm the orderings are acceptable as inferences.
**Architect decision (A/C/R): ____**

---

## S-4 — Capability set & boundaries (7)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-4a | **Three line-of-business capabilities** (`C_REFUND`, `C_UB`, `C_APPEAL`). | One per certified instrument; each owns its eligibility/amount/deadline rules. | ____ |
| S-4b | **Four shared-spine capabilities** (`C_INTAKE`, `C_CASE`, `C_NOTIFY`, `C_RECORDS`). | Digital intake/identity, case routing/status/reporting, correspondence, and records/DMS/forms-register are cross-instrument concerns; better modelled once than scattered. | ____ |
| S-4c | **Tribunal hearing lives under `C_APPEAL`** (two processes `P_APPEAL`, `P_TRIBUNAL`), not a separate capability. | Hearing is part of the appeal life of business; splitting a capability would over-fragment. | ____ |
| S-4d | **No per-instrument intake/notify/records capabilities.** | Would duplicate the shared spine three times. | ____ |

**Alternative if you reject S-4b:** fold `C_INTAKE`/`C_NOTIFY` content into each LOB capability
(fewer shared capabilities, but digital intake and correspondence get repeated per instrument).

---

## S-5 — Where enhancements are placed (fold vs. new capability)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-5a | **BE-1/BE-2/BE-9/BE-10 (online forms)** live in `C_INTAKE` / `P_INTAKE` + the `portal` system, invoked by each LOB claim's first touchpoint. | Submission is per-instrument (different forms); the digital channel is shared. | ____ |
| S-5b | **BE-6 (date-matching)** + **BE-7 (misuse flag)** live in `C_REFUND` / `P_REFUND_CLAIM` (with `rulesengine`), operationalising INT-4 and (contingent) G-A. | Entitlement controls belong with the refund rules they guard (BR-2 / G-A). | ____ |
| S-5c | **BE-4/BE-5 (letters)** are `C_NOTIFY` / `P_NOTIFY` (system-initiated notification touchpoints emitted by the process). | Reuses one correspondence platform across refund + appeal outcomes. | ____ |
| S-5d | **BE-11/12/13/17/18 (routing/status/reporting/audit)** live in `C_CASE` / `P_ROUTING`. | Appeal routing, status and reporting are one case-management concern. | ____ |
| S-5e | **BE-14/15/16 (medical referral, panel, hearing capture)** live in `C_APPEAL` / `P_TRIBUNAL`. | All are hearing-record concerns; the human-certified speech-to-text safeguard (BE-16) mirrors the pipeline's OCR guardrail. | ____ |
| S-5f | **BE-3/BE-19/BE-20 (forms register, DMS, OCR)** live in `C_RECORDS` / `P_RECORDS` (`kind: independent`). | Records/forms governance is non-transactional, not reached by a claim touchpoint. | ____ |
| S-5g | **BE-21 (Keycloak)** and **BE-22 (WCAG)** live in `C_INTAKE` / `P_INTAKE` + the `authgw` system, reused not rebuilt. | Standing engagement decision (MEMORY: unified Keycloak identity) — never a bespoke NIS login. | ____ |

---

## S-6 — Systems & data mastering (12 systems · 12 entities)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-6a | Target-state systems: `core`, `casemgmt`, `notify`, `rulesengine`, `payments`, `dms`, plus channels `portal`/`officeapp`, boundaries `interop`/`authgw`/`mdm`, and `legacy` (NIMS as-is). | Mirrors benefits' target-state system set; the legacy NIMS is retained as the as-is system of record. | ____ |
| S-6b | `ra_refund_claim`/`ra_ub_claim`/`ra_appeal`/`ra_tribunal_decision` master in **`casemgmt`**; `ra_refund_payment` in **`payments`**; `ra_correspondence` in **`notify`**; `ra_document`/`ra_form_register` in **`dms`**; `ra_parameter` in **`rulesengine`**; `ra_person`/`ra_employer` in **`mdm`**; `ra_contribution` in **`interop`**. | Claims/appeals → case platform; money → payments; letters → notify; docs/forms → DMS; parameters → rules engine; reference/identity → MDM/interop boundaries. | ____ |
| S-6c | **`ra_person`, `ra_employer`, `ra_contribution`** are flagged **cross-capability boundaries** the Weaver resolves by NIS number / official code — NOT resolved here. | Same pattern as benefits' `ben_person`/`ben_contribution`; `ra_employer` also feeds the INT-4 dual-employer reconciliation. | ____ |
| S-6d | **`ra_parameter`** holds the deadlines/thresholds/rates as governed, effective-dated parameters — and holds **G-A, INT-6, C-2 as explicit UNRESOLVED open parameters**, never guessed. | Keeps load-bearing open items visible as governed data pending SME/Weaver, not silently omitted. | ____ |

**Alternative if you reject S-6b:** master claims in `legacy`/NIMS (the honest as-is system of
record) — this would surface a deliberate Weaver conflict against a target-state case platform. The
Composer chose target-state mastering, consistent with benefits; flag if you prefer the conflict
surfaced.

---

## S-7 — Process granularity (8) & how open items are structured

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-7a | **One process per LOB claim** (`P_REFUND_CLAIM`, `P_UB_CLAIM`, `P_APPEAL`), holding that instrument's certified BRs as `rules`. | Instrument BRs belong with the instrument; shared services are delegated via steps/edges. | ____ |
| S-7b | **`P_TRIBUNAL` is a separate process** under `C_APPEAL`. | Hearing/decision is a distinct workflow from lodgement/routing. | ____ |
| S-7c | **`P_INTAKE`, `P_ROUTING`, `P_NOTIFY` are shared processes**; **`P_RECORDS` is `kind: independent`.** | Intake/routing/notify are journey-reached; records/forms governance is scheduled/governance, not touchpoint-reached. | ____ |
| S-7d | **G-A (fatal-error-risk gap)** is structured as an explicit `open`-flagged NON-BUILT rule inside `P_REFUND_CLAIM`, DISTINCT from the four built category rules, plus the first entry in the JSON `deferred` block and a `meta` callout. | Applies the decision-log instruction: the graph must SHOW the gap exists prominently, never assert or invent a rule. A claimant asserting the 5th basis is escalated, never auto-refused. | ____ |
| S-7e | **INT-4** is composed as a to-be entitlement-logic `rule` on `P_REFUND_CLAIM` tied to BR-2 (not an as-is fact), operationalised by BE-6. | Applies the §2e `new-from-intent` decision; keeps it distinct from the certified as-is calc. | ____ |
| S-7f | **INT-6, C-2, F-4/F-8, G-D7/G-D8/G-CR66/G-C19B** are `open`-flagged on their nearest rule/node and listed in the `deferred` block — never fabricated. | `defer` outcomes re-enter upstream; F-4's edges E-2/E-3 inherit the deferral. | ____ |
| S-7g | **F-7 is absent from the graph entirely** (not a node, not an edge), recorded only as `excluded` in the `deferred` block with a registry re-tag note. | Applies the `drop` + re-tag-to-registration decision; capabilities do not cross-write. | ____ |

---

## S-8 — The Undrawn Benefit cross-link (careful-citation call)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-8a | **`B-1`/`F-1`/`ra_ub_claim` are built as full refunds-appeals to-be nodes AND flagged for the Weaver to cross-link `benefits.B-26`** — with explicit citation to D1 (full form) + D6. | F-1's structure was fully transcribed here and closes the benefits capability's B-26 placeholder; a downstream capability depends on this content being correct, so the citation is made load-bearing and the Weaver cross-link is explicit (not merged). | ____ |
| S-8b | **BR-14/15/16/18 (UB eligibility/threshold/calc) stay `NEEDS SME CERTIFICATION`** in this capability; the SME certification is not assumed by the benefits dependency. | The benefits slice may rely on the *structure* (F-1); the *rules* remain SME-gated here. | ____ |

---

## Summary for sign-off

- **Validation:** PASS — 0 errors, 0 warnings (`build.py`, run to a scratch path).
- **Counts:** 6 personas · 5 journeys · 18 touchpoints · 7 capabilities · 8 processes · 12 systems ·
  12 data entities.
- **NEEDS SME CERTIFICATION carried forward:** **12 distinct certified rules** flagged (R-2/BR-1 as
  one consolidated 5-yr-deadline rule, BR-2, BR-3, BR-4, BR-5, BR-10, BR-11, BR-14, BR-15, BR-16,
  BR-18) — each with `cert: "NEEDS SME CERTIFICATION"` and a `[NEEDS SME CERTIFICATION]` text prefix;
  none treated as production-final.
- **Deferred / unresolved (not composed):** **1 HIGH-PRIORITY fatal-error-risk gap (G-A)** ·
  3 needs-SME/needs-source open items (G-A counts once; INT-6 needs-SME; C-2 needs-source→Weaver) ·
  4 needs-source review/gap items (F-4 + E-2/E-3, F-8, and the OCR gaps G-D7/G-D8/G-CR66/G-C19B) ·
  **1 dropped + re-tagged (F-7)**. Full list in the JSON `deferred` block (12 entries).
- **Load-bearing structural calls to weigh first:** S-0 (three life-events on a shared spine),
  S-1b/S-1c (Tribunal as its own persona; collapsed `nisofficer`), S-2a (all four refund categories
  in one journey — see the employer-split alternative), S-2c (appeal lodgement vs Tribunal hearing),
  S-3 note (inferred orderings), S-7d (how the G-A fatal-error gap is structured), S-8a (the
  Undrawn Benefit → `benefits.B-26` cross-link).

---

## GATE — ARCHITECT APPROVAL REQUIRED

**Owner: human architect (per CLAUDE.md — the Architect gate). This is a HARD STOP.** The
refunds-appeals to-be graph in `06_tobe.json` is **NOT validated for projection** until a human
architect signs off the structural choices S-0 through S-8 above. Rule *content* traces to the
approved decision log; graph *structure* (journey shape, touchpoint order, capability boundaries,
system/data mastering, and how the open items are structured) is **proposed** here and **disposed**
by the architect. The Composer does not approve its own structure.

**Validation result:** PASS — 0 errors, 0 warnings
(`python3 tools/requirements-structure-map/scripts/build.py outputs/refunds-appeals/06_tobe.json`).

**Node counts:** 6 personas · 5 journeys · 18 touchpoints · 7 capabilities · 8 processes ·
12 systems · 12 data entities.

**Deferred / unresolved items count:** **12** (`deferred` block) — G-A (HIGH-PRIORITY fatal-error
risk), F-7 (dropped + re-tag to registration), F-4 + E-2 + E-3, F-8, INT-6, C-2, G-D7, G-D8,
G-CR66, G-C19B.

Please check in particular:
1. The **three-life-event + shared-spine** grouping (S-0/S-2) and the **all-four-categories-in-one
   refund journey** call (S-2a, with its employer-split alternative).
2. **G-A is represented as an open, HIGH-PRIORITY, NOT-BUILT gap** (S-7d), distinct from the four
   built categories — and that no eligibility rule was invented for it.
3. **F-7 is entirely absent** from the graph (S-7g) and the registry re-tag to `registration` is
   the right routing.
4. The **Undrawn Benefit → `benefits.B-26` cross-link** (S-8a) is cited correctly for the Weaver.
5. The **12 NEEDS SME CERTIFICATION rules** remain flagged, and **INT-6 / C-2** are surfaced as open,
   not resolved.
6. The **inferred touchpoint orderings** (S-3 note) are acceptable as inferences.

**Until this file carries a fresh `GATE: APPROVED`, `06_tobe.json` is NOT validated for projection.
Do not run the Projector.**

**Architect Decision (2026-07-09): APPROVED — all of S-0 through S-8 as proposed**, including S-0/S-2a
(all four refund categories in one journey, employer-split alternative not taken), S-2c (appeal
lodgement separate from Tribunal hearing), S-7d (G-A held prominently open, not invented), S-7g (F-7
entirely absent, re-tag to registration), S-8a (Undrawn Benefit → `benefits.B-26` cross-link), and the
inferred touchpoint orderings. Composer's to-be graph is validated for projection. The Projector may
run for `refunds-appeals`.
