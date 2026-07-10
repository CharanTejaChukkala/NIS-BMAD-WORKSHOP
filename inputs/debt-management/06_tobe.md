# 06 — To-Be Graph (Composer) — Debt Management

Composed by **applying** the human-approved decision log
(`05_decision_log.md`, **GATE: APPROVED 2026-07-09**, all 130 rows disposed — 64-item auto-carry
batch approved at 25% sample; 66 item-by-item rows filled). Rule/content of every node traces to a
decision-log id **and** a source `{file, locator}` (dual provenance), `mode = to-be`. The **structure**
(journeys, touchpoint ordering, capability boundaries) is the Composer's **proposal** — see
`06_structure_proposal.md`; it is not validated for projection until the architect signs off.

Data contract: `06_tobe.json`. Validated against
`tools/requirements-structure-map/scripts/build.py` — **PASS** (0 errors, 0 warnings).

---

## Node counts

| Layer | Count |
|---|---|
| Personas | 7 |
| Journeys | 8 |
| Touchpoints | 23 |
| Capabilities | 8 |
| Processes | 9 |
| Systems | 9 |
| Data entities | 9 |
| **Total nodes** | **73** |
| Referential edges (persona/journey/touchpoint/process/capability/system/data links) | ~107 |

Business rules are carried as **rule objects** on the 9 processes (not a separate node layer), each
with its own dual-provenance `ref` and — where applicable — a `cert` (NEEDS SME CERTIFICATION) or
`open` (unresolved) flag.

## Disposition applied (from the decision log)

- **64 `tier: auto` nodes** — carried per Section-1 batch approval (25% sample). Includes SYS-1,
  ACT-1..17/19/20, PROC-1..11, DE-1..13/16..22, BR-4/12/13/14/17..23/25/26/27.
- **29 `tier: review` nodes** — carried; **17 preserve NEEDS SME CERTIFICATION** as a node/rule
  property: **REG-1, REG-2, REG-3, REG-4, BR-1, BR-2, BR-3, BR-5, BR-7, BR-8, BR-10, BR-11, BR-15,
  BR-16, BR-29, BR-31, BR-35**. (BR-6 additionally carries as-is with its C-3 tension; BR-9 is
  deferred, not built as a cert-flagged value.)
- **BR-24 `change`** — the "employer status is Active" clause scoped **employer-only** (built on
  `P_ENTRY_EMP`; explicitly absent on `P_ENTRY_SE`).
- **DE-14 `change → EQ_1031`** (C-1) — built with the corrected canonical code; the D3
  `EQ_2031`/`EQ_31` variants recorded as a mis-keying correction, **not merged**.
- **15 enhancements** (EN-1..EN-15) — composed as `mode: enhancement` (11 new-from-intent, 4
  new-from-standard). **EN-16 DROPPED** — not built (no stakeholder ask).

## Deliberately NOT built (open / deferred / dropped)

| id | item | how represented |
|---|---|---|
| BR-9 / GAP-4 | Interest RATE value (HIGH-STAKES) | **Open item** on `P_ESTABLISH` and `P_GOV`, **held UNRESOLVED** in `dm_parameter`. No numeric value anywhere. BR-2/BR-5/BR-8 carry calc **structure only**, each with the `Rate` input flagged `open`. |
| DE-15 / C-2 / GAP-16 | SE screen-36 code IP_1036 vs EQ_1036 | **Open item** on `P_ENTRY_SE`, `dm_screen`, `C_GOV`. No resolved code built — held pending SME. |
| C-3 / BR-6 | Interest-freeze duration | BR-6 built as certified as-is ("frozen indefinitely"); the same-slide **3-month-freeze intent surfaced as a noted TENSION/alternative**, not asserted as a to-be rule. |
| C-4 | Escalation step-lettering | **Cosmetic normalization** to A/B/C/D/E on `P_RECOVER` (BR-14). No rule-content change. |
| SCOPE-1 / GAP-15 | OneDrive `arrears & demand notice.docx` | **Not in the graph at all** — logged gap only (human declined a re-run now). |
| GAP-1/3/13/17 | screenshots / slide numbers / form codes / amnesty snippet | Deferred/carried as gap flags; no content invented. |
| EN-16 | Debtor self-service portal | **Dropped**; recorded in `deferred[]` only. |

---

## Dual-provenance table (representative — full prov blocks live in `06_tobe.json`)

Every node carries `{decision-log id}` **+** `{source file, locator}`. This table samples the
load-bearing and specially-handled nodes.

| Node | Decision (05_decision_log.md) | Source `{file, locator}` | Flag |
|---|---|---|---|
| `employer` (persona) | carry ACT-16 §1 batch | 01_asis.md · ACT-16 (D1 '3. To monitor…'; D3 throughout) | — |
| `selfemployed` (persona) | carry ACT-17 §1 batch | 01_asis.md · ACT-17 (D4 throughout) | — |
| `cashier` (persona) | 2a ACT-18 carry (weakly-attested/intent-adjacent) | 02_certified.md · ACT-18 (D1 'Receipts used') | review |
| `P_ESTABLISH` / BR-1 | 2a BR-1 carry | 01_asis.md · D1 'Responsibility…' + REG-2 | NEEDS SME |
| `P_ESTABLISH` / BR-2 | 2a BR-2 carry (structure-only) | 01_asis.md · D1 'Responsibility…' | NEEDS SME · open (BR-9) |
| `P_ESTABLISH` / BR-5 | 2a BR-5 carry (structure-only) | 01_asis.md · D1 '2. Calculate the Real Debt…' | NEEDS SME · open (BR-9) |
| `P_ESTABLISH` / BR-6 | 2a BR-6 carry as-is + C-3 | 01_asis.md · D1 '2. Calculate the Real Debt…' | open (C-3 tension) |
| `P_ESTABLISH` / BR-8 | 2a BR-8 carry (structure-only) | 01_asis.md · D1 '#2 Cont…' | NEEDS SME · open (BR-9) |
| `P_ESTABLISH` / BR-9 | 2a/2b BR-9 defer — needs SME | 01_asis.md · D1 '#2 Cont…'; REG-3 | open · HIGH-STAKES (no value) |
| `P_ESTABLISH` / REG-1/2/3 | 2a REG-1/2/3 carry | 01_asis.md · D1 '#2 Cont…' | NEEDS SME |
| `P_ENTRY_EMP` / BR-24 | 2a BR-24 change (Active emp-only) | 01_asis.md · D3 'BEFORE ENTERING…' 1–6 | — |
| `P_ENTRY_SE` / BR-24 | 2a BR-24 change (no Active for SE) | 01_asis.md · D4 'BEFORE ENTERING…' 1–6 | — |
| `P_ENTRY_SE` / DE-15 | 2a/C-2 DE-15 defer — needs SME | 01_asis.md · D1 sec C 'IP_1036'; D4 step 5 'EQ_1036' | open (C-2) |
| `dm_screen` / DE-14 | 2a/C-1 DE-14 change → EQ_1031 | 01_asis.md · D1 ×3; D3 step 4 [sic]; D4 step 4 | corrected |
| `P_WAIVER` / BR-10/11 | 2a BR-10/11 carry | 01_asis.md · D1 '#2 Cont…' (s.44(4)) | NEEDS SME |
| `P_WAIVER` / REG-4 | 2a REG-4 carry | 01_asis.md · D1 '#2 Cont…' | NEEDS SME |
| `P_AGREE` / BR-29 | 2a BR-29 carry | 01_asis.md · D2 step 19 | NEEDS SME |
| `P_COURT` / BR-31 | 2a BR-31 carry | 01_asis.md · D5 step 2 | NEEDS SME |
| `P_COURT` / BR-35 | 2a BR-35 carry | 01_asis.md · D5 step 7 | NEEDS SME |
| `P_GOV` / BR-15/16 | 2a BR-15/16 carry | 01_asis.md · D1 'Things that can contribute to Queries' | NEEDS SME |
| `T-PAY2` / EN-1 | 2d EN-1 new-from-intent | 04_enhancements.md · ISSA SQ G31; E-9 | enhancement |
| `T-ENTE1` / EN-2 | 2d EN-2 new-from-intent | 04_enhancements.md · ISSA SQ G13; E-4/E-10 | enhancement |
| `T-REC2` / EN-3/EN-4 | 2d EN-3/EN-4 new-from-intent | 04_enhancements.md · GOV.UK Toolkit / LGA-BIT; E-11/E-12-13 | enhancement |
| `T-CRT3` / EN-5 | 2d EN-5 new-from-intent | 04_enhancements.md · Guyana Judiciary CCMS + e-Litigation; E-14 | enhancement |
| `P_RECOVER` / EN-6/EN-9/EN-15 | 2d EN-6/EN-9/EN-15 | 04_enhancements.md · OECD/ATO; E-15-16/E-19/E-2 | enhancement |
| `P_GOV` / EN-7/EN-10/EN-11 | 2d EN-7/EN-10/EN-11 | 04_enhancements.md · ISSA ICT / GovStack / GOV.UK HMRC; E-20/E-17/S-1 | enhancement |
| `P_WAIVER` / EN-8 | 2d EN-8 new-from-standard | 04_enhancements.md · ISSA SQ G29; E-18 | enhancement |
| `P_ENTRY_*` / EN-12/EN-13/EN-14 | 2d EN-12/13/14 new-from-intent | 04_enhancements.md · ISSA CCC / OECD / GOV.UK; E-5/E-6/E-1 | enhancement |

---

## Validation result

```
python3 tools/requirements-structure-map/scripts/build.py outputs/debt-management/06_tobe.json
Built  (7 personas, 8 journeys, 23 touchpoints, 8 capabilities, 9 processes)  — EXIT 0, no errors, no warnings
```

Referential integrity passes: every journey→persona, touchpoint→journey, touchpoint→triggered
process, process→capability, process→system, process→data-entity, process→emitted-touchpoint,
step→system, and data-entity→master reference resolves within the `to-be` mode. No needed fact was
invented; the interest-rate gap (BR-9) and the DE-15/C-2 code disagreement are represented as **open
items**, not filled. No gap required routing back to the Arbiter to build this graph — the open/
deferred items are carried forward per their existing dispositions (see `06_tobe.json` `deferred[]`).

## GATE — ARCHITECT APPROVAL REQUIRED

**This to-be graph is NOT validated for projection until a human architect signs off
`06_structure_proposal.md`.** Rule *content* traces to the approved decision log; graph *structure*
(the 8 journeys, touchpoint ordering, and 8 capability boundaries) is the Composer's **proposal** and
must be disposed at the architect gate before the Projector runs.

- **Validation:** PASS (build.py, EXIT 0, 0 errors / 0 warnings).
- **Node counts:** 7 personas · 8 journeys · 23 touchpoints · 8 capabilities · 9 processes · 9
  systems · 9 data entities (**73 nodes**, ~107 referential edges).
- **NEEDS SME CERTIFICATION:** **17** rule/regulation nodes (REG-1..4, BR-1/2/3/5/7/8/10/11/15/16/
  29/31/35).
- **Deferred / unresolved items surfaced (not built):** **BR-9/GAP-4** (interest rate, HIGH-STAKES,
  no value), **DE-15/C-2** (SE screen-36 code), **C-3/BR-6** (interest-freeze tension), plus
  GAP-1/3/13/15/17 and dropped EN-16 — 9 entries in `deferred[]`.

**Do not run the Projector.** STOP for human architect review.
