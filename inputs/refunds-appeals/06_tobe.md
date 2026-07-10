# 06 — To-Be Graph: refunds-appeals (Composer)

**Agents propose content-application; the architect disposes structure.** Rule *content* in
`06_tobe.json` is APPLIED from the human-approved decision log (`05_decision_log.md`, GATE: APPROVED
2026-07-09, all 84 rows disposed). Graph *structure* (journeys, touchpoint order, capability
boundaries) is the Composer's **proposal** — see `06_structure_proposal.md` for the architect gate.
This file is a human-readable summary plus the dual-provenance table.

**Validation:** `python3 tools/requirements-structure-map/scripts/build.py
outputs/refunds-appeals/06_tobe.json` → **PASS, 0 errors, 0 warnings.**

**Counts:** 6 personas · 5 journeys · 18 touchpoints · 7 capabilities · 8 processes · 12 systems ·
12 data entities.

---

## What was applied (from the decision log)

| Disposition | Source | Applied |
|---|---|---|
| `carry` (batch, `tier: auto`) | §1 (25% sample, APPROVED) | 21 nodes: A-1..A-12, A-14, R-1, BR-8, BR-9, BR-12, F-1, F-2, F-5, F-6 (+ 45 auto edges ride with them, expressed as process rules / data ops / touchpoint triggers) |
| `carry` (`tier: review`) | §2a | 26 of 29 review nodes: A-13, R-2, P-1..P-7, BR-1..BR-7, BR-10, BR-11, BR-13..BR-18, F-3, B-1 |
| — of which `NEEDS SME CERTIFICATION` | §2a `[SME]` | **12 nodes** carried with the flag preserved as a node `cert` property: R-2, BR-1, BR-2, BR-3, BR-4, BR-5, BR-10, BR-11, BR-14, BR-15, BR-16, BR-18 |
| `new-from-intent` | §2e | INT-4 → to-be entitlement-logic rule on BR-2 (cross-employer date reconciliation), in `P_REFUND_CLAIM` |
| `new-from-standard` | §2f | 22 enhancements BE-1..BE-22, all `mode: enhancement`, dual provenance |
| `change` | §2d | C-1 → four refund categories (already built four; "two categories" was a D3 drafting error) |

## What was deliberately NOT built (surfaced as open items, never invented)

| Item | Disposition | How it is represented |
|---|---|---|
| **G-A — legislated elderly-new-entrant refund (5th basis)** | `defer — needs SME` **AND** `defer — needs source`, **HIGH PRIORITY / fatal-error risk** | An explicit, prominently-flagged `open` rule on `P_REFUND_CLAIM` — DISTINCT from the four built categories (P-1..P-4/BR-2..BR-5). NO rule or value asserted. Also carried in the top-level `deferred` block (first entry) and named in `meta`. Routes to a scoped Excavator/SME re-run (lead: INT-19). BE-7 is downstream of closure, not a substitute. |
| **F-7 (NOTICE_OF_DISALLOWANCE_VC.pdf)** | `drop` + re-tag to `registration` | NOT built into this graph at all. Recorded in the `deferred` block as `excluded`; registry-level re-tag noted (capabilities do not cross-write). |
| **F-4 (C-19(B) form)** + edges **E-2, E-3** | `defer — needs source` | Known-gap placeholder, not a specified form; the 2 dependent edges inherit the deferral. `deferred` block. |
| **F-8 (Refund form.pdf)** | `defer — needs source` | Placeholder; identity with cross-cutting/benefits copies NOT asserted. `deferred` block + `P_RECORDS` rule. |
| **INT-6 (spousal exception to $750,000)** | `defer — needs SME` | Flagged `open` question on the BR-15 rule (`P_UB_CLAIM`); NOT built into BR-15. `deferred` block. |
| **C-2 (CR-66 field count 9 vs 15)** | `defer — needs source`, then Weaver | BR-6/F-3 built on D3's 9-field account, flagged `open` not-confirmed-exhaustive; Weaver reconciliation pending. |
| **G-D7, G-D8, G-CR66, G-C19B** | `defer — needs source` | `deferred` block; routed through the BE-20 OCR+human-cert mechanism. |

## Cross-capability links surfaced for the Weaver (not merged here)

- **`benefits.B-26` ↔ refunds-appeals `B-1` / `F-1` (Undrawn Benefit)** — carried with careful
  citation (D1 full form + D6); a downstream capability depends on this content. Flagged in
  `C_UB`, `P_UB_CLAIM` and `ra_ub_claim`.
- **A-13 Appeal Tribunal** ↔ cross-cutting canonical Tribunal (ACT-20/BR-47) — existence-only here.
- **BR-6/F-3** ↔ cross-cutting `FRM-45` (C-2 field-count reconciliation).
- **ra_person / ra_employer / ra_contribution** — cross-capability boundaries resolved by the
  Weaver by official code (NIS number).
- **G-A refund basis** ↔ cross-cutting `BR-33` / Contributions Regs reg. 11.

---

## Dual-provenance table (every to-be node traces to a decision id + source {file, locator})

Provenance blocks live in `06_tobe.json` on each node. Summary of the load-bearing traces:

| Node(s) | Decision id (05_decision_log.md) | Source {file, locator} | Mode |
|---|---|---|---|
| Personas A-1/A-2/A-12/A-14/A-3..A-11, A-13 | §1 batch / §2a | 02_certified.md A-1..A-14 (D1..D4); A-13 (D7 title, corrob. cross-cutting) | to-be |
| R-2 / BR-1 (5-yr deadline) `[SME]` | §2a | 02_certified.md R-2/BR-1 (D3 p.1, D5) | to-be |
| BR-2/3/4/5 (refund amounts) `[SME]` | §2a | 02_certified.md (D3) | to-be |
| P-1..P-5 (refund categories + non-entitlement) | §2a | 02_certified.md (D3, D5) | to-be |
| BR-6 / F-3 (CR-66 fields) — C-2 flagged | §2a / §2d | 02_certified.md (D3 prose); cross-cutting FRM-45 | to-be |
| BR-7 (evidence gate), BR-8 (routing), BR-9 (letter), BR-10 (non-entitlement) `[SME on BR-10]` | §1 / §2a | 02_certified.md (D3, D4, D5) | to-be |
| BR-11 (2-month appeal deadline) `[SME]`, BR-12, P-6, F-2 | §1 / §2a | 02_certified.md (D2) | to-be |
| B-1, BR-13..BR-18, F-1, P-7 (Undrawn Benefit) `[SME on 14/15/16/18]` | §1 / §2a | 02_certified.md (D1, D6) | to-be |
| F-5, F-6 (letter templates) | §1 batch | 02_certified.md (D4, D5) | to-be |
| INT-4 (date-reconciliation rule) | §2e new-from-intent | 03_expectations.md INT-4 (MoM S14 Dec.11) | to-be |
| BE-1..BE-22 (enhancements) | §2f new-from-standard | 04_enhancements.md (each with its benchmark URL) | enhancement |

---

## GATE — AWAITING HUMAN REVIEW

See `06_structure_proposal.md` for the HARD-STOP architect gate. The graph is **NOT validated for
projection** until a human architect signs off the structural choices. Validation PASS, node counts,
and deferred/unresolved counts are printed there. Do not run the Projector.
