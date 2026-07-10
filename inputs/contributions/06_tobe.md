# 06 — To-Be Graph (Composer) — Contributions

**Composed from** `05_decision_log.md` (GATE: APPROVED 2026-07-09, all 69 rows disposed — 24-item
auto-carry batch approved at 33% sample; 45 item-by-item rows filled). **Content is APPLIED** from
the approved decision log; **structure is PROPOSED** (see `06_structure_proposal.md`). Data contract:
`06_tobe.json`, validated against `tools/requirements-structure-map/` — **PASS, 0 errors, 0 warnings.**

`mode = to-be` on every node. Every node's rule/content traces to a decision-log id **and** a source
`{file, locator}` (dual provenance). No new logic was invented.

---

## Node counts

| Layer | Count |
|---|---|
| Personas | 3 (Employer, Self-Employed Person, Contributions/R&P Officer) |
| Journeys | 3 (J-EMP employer, J-SE self-employed, J-OFF internal officer) |
| Touchpoints | 11 (4 J-EMP · 4 J-SE · 3 J-OFF) |
| Capabilities | 6 (C_EMP, C_SE, C_RECON, C_ARREARS + shared-spine C_PARAM, C_DATA) |
| Processes | 6 (P_EMP_SCHED, P_SE_CONTRIB, P_RECON, P_ARREARS, P_PARAM_GOV, P_DATA_GOV) |
| Systems | 12 |
| Data entities | 10 (17 certified DE nodes folded; DE-15/DE-16 dropped) |
| **Relational edges** | **≈ 79** (3 persona→journey · 11 journey→touchpoint · 9 touchpoint-trigger · 6 process→capability · 6 process→system · 21 process→data · 4 process→emit · 10 entity→master · 9 step→system) |

## What was applied (disposition → composition)

- **24 `tier: auto` items** → carried per §1 batch approval (A-1..A-4 personas/refs; R-1/R-2 as rule
  refs; F-1/F-2 as process/touchpoint content; DE-1..DE-13 folded into data entities; BR-8; P-1/P-2 as
  the two external processes).
- **10 of 15 `tier: review` as-is nodes carried:** S-1 (name kept inferred), DE-14, DE-17 (layout kept
  inferred), BR-1, BR-2, BR-3, BR-5, BR-6, BR-7, BR-10.
- **7 nodes carry `NEEDS SME CERTIFICATION`** as a node property (`"cert"`): **DE-14, BR-1, BR-2, BR-3,
  BR-5, BR-6, BR-7.** (The 8th SME-flagged item, **BR-4**, is deferred — see below — so it is not built
  as certified content; its certification obligation folds into the SME model-ruling deferral.)
- **BR-9 REPLACED by corrected residual BR-9′** — 56 distinct effective-dated periods; ceiling moves
  far more frequently than the standard rates. Built on P_EMP_SCHED and P_PARAM_GOV; original BR-9 not
  carried.
- **17 enhancements `new-from-standard`** (BM-01, 03–18), each with dual provenance (as-is gap +
  benchmark). **BM-02 dropped** from this capability (travels with DE-16 to Benefits).

## What was NOT built (and how it is represented, not resolved)

- **BR-4 — late-payment interest/penalty MODEL** (`defer — needs SME`): represented as an `open` rule
  on `P_ARREARS`/`C_ARREARS`. The **1.63% figure is noted as attested** (D3) **but no rate or model is
  composed**, because flat-1.63% vs. "interest = 1% above the Bank of Guyana overdraft rate" (EXP-33)
  is unresolved. `BM-08`'s engine is built as a **mechanism only** and explicitly must not hard-code a
  rate/model until the SME rules. `open: "BR-4 — interest/penalty MODEL UNRESOLVED, pending SME"`.
- **Ceiling 4-way confusion** (XREF-1 / C-2 / CEILING-4WAY): **only BR-7's certified as-is value —
  $280,000/month, $64,615/week, effective 01-JAN-2020 — is built**, on `con_parameter` /
  `P_PARAM_GOV`. The other three figures ($220,000 booklet, $220,000 intent EXP-49, $256,800 FAQ
  SIG-01) are carried as an `open` flag for the **Weaver**. The dispute is **not** resolved here.
  `open: "CEILING-4WAY — $280k/$220k/$220k/$256.8k unreconciled, Weaver"`.
- **4 capability-boundary items dropped:** A-5 (Bank), DE-15 (TB_NEXT_NEWNO → Registration), DE-16
  (electronic bank lodgement file → Benefits), P-3 (bank lodgement of pension payments → Benefits).
  Recorded in the JSON `deferred` block with re-enter routes; not built into this graph.
- **GAP-5** (form `C100F1A CS R0` cross-capability duplicate with registration): contributions-side
  fact carried on `con_contributor` / `C_SE`; flagged for the **Weaver**, **not merged**.
- **Deferred-needs-source gaps** surfaced as `open` flags, not fabricated nodes: GAP-1 (Sage CSV),
  GAP-2-D7 (CS3 CSV data dictionary), GAP-6 (statutory clause text). **GAP-7** (CS3 box-8 formula) is
  `defer — needs SME`, surfaced as an `open` rule on P_EMP_SCHED.
- **EXP-48** (possible second lower rate band): intent-only; no `new-from-intent` disposition exists,
  so it is **surfaced as an `open` item** on P_PARAM_GOV, not composed.

> **Note on intent:** the decision log contains **no `new-from-intent` dispositions**. The 50 EXP
> intent items (incl. the whole Voluntary-Contributor onboarding journey and the arrears/DMU
> governance detail) are **not composed as nodes** — they appear only where an approved enhancement
> or a deferred/open flag references them. This is faithful to the log; see `06_structure_proposal.md`
> §S-0.

---

## Dual-provenance table (every composed node → decision-log id + source)

| Node | Type | Disposition (decision-log) | Source `{file, locator}` |
|---|---|---|---|
| employer | persona | carry A-1 (§1); new-from-standard BM-01/16/13 | 02_certified.md A-1 (D1 field 1) |
| selfemployed | persona | carry A-2 (§1); new-from-standard BM-05/06/18 | 02_certified.md A-2 (D2) |
| contribofficer | persona | carry A-3+A-4 collapsed (§1); new-from-standard BM-11/10/03 | 02_certified.md A-3 (D2), A-4 (D1 footer) |
| J-EMP | journey | carry P-1/F-1/A-1/BR-1/2/5/7/8/9′; BM-01/06/09/13/16 | 02_certified.md P-1 (D1 CS3) |
| J-SE | journey | carry P-2/F-2/A-2/BR-3/6/7/10; BM-05/06/13/16/18 | 02_certified.md P-2 (D2); GAP-5 |
| J-OFF | journey | carry BR-10+DE-6/7/8/9; BM-03/08/10/11/12; BR-4 deferred | 02_certified.md BR-10 (D2), DE-6/7/8 (D4) |
| T-EMP1 | touchpoint | carry BR-8/DE-17; BM-01/04/14 | 02_certified.md BR-8 (D1 f.10), DE-17 (D7) |
| T-EMP2 | touchpoint | carry F-1/BR-1/2/7/9′; BM-06/16; GAP-7 open | 02_certified.md F-1 (D1), BR-1 (D3+D1), BR-2 (D1 f.7.5), BR-7 (D3) |
| T-EMP3 | touchpoint | new-from-standard BM-13 | 04_enhancements.md BM-13 (GSMA) |
| T-EMP4 | touchpoint | carry BR-5; BM-09; BR-4 deferred | 02_certified.md BR-5 (D1 N.B.) |
| T-SE1 | touchpoint | carry F-2; BM-04/05/14 | 02_certified.md F-2 (D2); GAP-5 |
| T-SE2 | touchpoint | carry F-2/BR-3/6/7; BM-06/16 | 02_certified.md BR-3 (D3), BR-6 (D2 Note), BR-7 (D3) |
| T-SE3 | touchpoint | new-from-standard BM-13; carry BR-10 | 04_enhancements.md BM-13 (GSMA) |
| T-SE4 | touchpoint | carry BR-6; BM-18/09 | 04_enhancements.md BM-18 (ISSA CCC Part F) |
| T-OFF1 | touchpoint | carry DE-6/7/8; BM-11 | 02_certified.md DE-6/7/8 (D4) |
| T-OFF2 | touchpoint | carry BR-10; BM-03; GAP-1 open | 02_certified.md BR-10 (D2) |
| T-OFF3 | touchpoint | carry BR-5; BM-08/10; BR-4 deferred | 02_certified.md BR-5 (D1), BR-4 figure (D3, model unresolved) |
| C_EMP | capability | carry P-1/F-1/R-1/BR-1/2/5/7/8/9′; BM-01/16 | 05_decision_log.md §1/§2a/§2b/§2e |
| C_SE | capability | carry P-2/F-2/R-2/BR-3/6/7/10; BM-05/16/18; GAP-5 | 05_decision_log.md §1/§2a/§2c/§2e |
| C_RECON | capability | carry DE-6/7/8/9/BR-10; BM-03/11/12; GAP-1 | 05_decision_log.md §1/§2a/§2c/§2e |
| C_ARREARS | capability | carry BR-5; BR-4 DEFERRED; BM-08/09/10 | 05_decision_log.md §2a/§2e |
| C_PARAM | capability | carry DE-11/14/BR-7/BR-9′; CEILING-4WAY open; BM-07 | 05_decision_log.md §1/§2a/§2b/§2d/§2e |
| C_DATA | capability | carry S-1/DE-17; BM-04/14/15/17; GAP-2-D7 | 05_decision_log.md §2a/§2c/§2e |
| P_EMP_SCHED | process | carry P-1/F-1/BR-1/2/5/7/8/9′; BM-01/16; GAP-7 open | 01_asis.md P-1 (D1); 02_certified.md BR-1/2/5/7 |
| P_SE_CONTRIB | process | carry P-2/F-2/BR-3/6/7/10; BM-05/16/18; GAP-5 | 01_asis.md P-2 (D2); 02_certified.md BR-3/6/7/10 |
| P_RECON | process | carry DE-6/7/8/9/BR-10; BM-03/11/12; GAP-1 open | 02_certified.md DE-6/7/8/9 (D4), BR-10 (D2) |
| P_ARREARS | process | carry BR-5; BR-4 DEFERRED open; BM-08/09/10 | 02_certified.md BR-5 (D1); BR-4 figure (D3) |
| P_PARAM_GOV | process | carry DE-11/14/BR-7/BR-9′; CEILING-4WAY open; BM-07; EXP-48 open | 02_certified.md DE-11 (D4), DE-14/BR-7 (D3) |
| P_DATA_GOV | process | carry S-1/DE-17; BM-04/14/15/17; GAP-2-D7 open | 02_certified.md DE-17 (D7), S-1 (D4) |
| con_schedule | data | carry DE-1/2/3/4 folded | 02_certified.md DE-1..4 (D4) |
| con_wageequiv | data | carry DE-5/13 folded | 02_certified.md DE-5/13 (D4) |
| con_payment | data | carry DE-6/10 folded; BM-13 | 02_certified.md DE-6/10 (D4) |
| con_recon | data | carry DE-7/8 folded; BM-11 | 02_certified.md DE-7/8 (D4) |
| con_account | data | carry DE-9; Weaver (person) | 02_certified.md DE-9 (D4) |
| con_calendar | data | carry DE-12 folded | 02_certified.md DE-12 (D4) |
| con_parameter | data | carry DE-11/14/BR-7 (NEEDS SME); BR-9′; CEILING-4WAY open; BM-07 | 02_certified.md DE-11 (D4), DE-14/BR-7 (D3) |
| con_schedulefile | data | carry DE-17 (inferred); GAP-2-D7 open; BM-01/17 | 02_certified.md DE-17 (D7) |
| con_employer | data | carry A-1; Weaver | 02_certified.md A-1 (D1) |
| con_contributor | data | carry A-2; GAP-5 Weaver | 02_certified.md A-2 (D2) |

---

## Deferred / unresolved / cross-capability (routed, not composed)

| id | disposition | represented as | re-enters |
|---|---|---|---|
| BR-4 | defer — needs SME | `open` on P_ARREARS; no rate/model built; BM-08 un-parameterised | SME model ruling |
| GAP-7 | defer — needs SME | `open` on P_EMP_SCHED (CS3 box-8 formula) | SME |
| GAP-1 | defer — needs source | `open` on P_RECON/BM-03 (Sage CSV) | Librarian |
| GAP-2-D7 | defer — needs source | `open` on con_schedulefile/P_DATA_GOV | Librarian/Excavator (BM-17 produces it) |
| GAP-2-D6 | defer — needs source | not here — travels with DE-16 | Benefits |
| GAP-6 | defer — needs source | flag on C_EMP/C_SE (statutory clause) | cross-cutting D12 |
| A-5, DE-15, DE-16, P-3 | drop — capability-boundary | not built | Registration / Benefits |
| BM-02 | drop from contributions | not built | re-propose in Benefits (with DE-16) |
| GAP-5 | carry + flag Weaver | contributions fact on con_contributor | Weaver (canonical C100F1A CS R0) |
| XREF-1 / C-2 / CEILING-4WAY | carry BR-7 + flag Weaver | `open` on con_parameter/P_PARAM_GOV | Weaver |
| EXP-48 | surfaced (intent, not composed) | `open` on P_PARAM_GOV | Finance/Records confirmation |

**Deferred/unresolved item count: 14** (2 needs-SME, 4 needs-source, 4 capability-boundary drops,
1 enhancement drop, 1 Weaver duplicate, 1 Weaver ceiling cluster, 1 intent-only open).

---

## GATE — see `06_structure_proposal.md`

This graph is **NOT validated for projection** until a human architect signs off the structure
proposal. Validation result, node counts and deferred count are printed there. The Projector must not
run until that gate carries `GATE: APPROVED`.
