GATE: APPROVED (2026-07-09) — CONFLICT-01 (ceiling, $280,000 adopted) and CONFLICT-02 (contribution
mastering, logged) both have recorded human decisions; canonical entity registry approved. Projector
may run once on `tobe_master.json`.

# Cross-capability conflicts — for human decision (Global Reconciliation Gate)

Surfaced by the Weaver, **never auto-resolved.** Each conflict records both/all sides, the
capabilities and provenance, and a **PROPOSED** resolution that a human decides on. A proposed
resolution is *not* pre-applied — any resolution that changes a rule is a decision that routes back
to the relevant capability's Arbiter as `defer` and re-runs that slice; it is never fixed in the
master graph.

Intra-capability open items (widower age; signatory/code disputes) are **out of scope** for the
Weaver and stay open exactly as each slice left them — listed at the end for completeness only.

---

## CONFLICT-01 — Insurable-earnings ceiling: 4-way value dispute — **CRITICAL (financial materiality)**

The single most material cross-capability conflict. The insurable-earnings ceiling (the cap on
earnings against which contributions are computed and on which many benefit calculations depend)
appears with **four different values** across three capabilities. This ceiling flows into
contribution calculation, arrears/debt calculation, and benefit rate ceilings — a wrong value is
mispriced money system-wide.

| # | Value (monthly / weekly) | Source | Capability | Provenance | Reading |
|---|---|---|---|---|---|
| A | **GYD 280,000 / mo · 64,615 / wk**, effective **01-JAN-2020** | `LIST_OF_CONTRIBUTION_VALUES.TXT` (D3) — historical rate table | **contributions** `BR-7` (`XREF-1` / `CEILING-4WAY`) | `contributions/06_tobe.json` `P_EMP_SCHED` rule BR-7 (05_decision_log §2a carry) | In-corpus, certified as-is, **continuously effective since 2020** |
| B | **GYD 220,000 / mo** ("subject to change") | D4 Benefits Payable Booklet | **benefits** `C-1` | `benefits/06_tobe.json` `deferred` C-1; `ben_parameter` holds UNRESOLVED | Contributions notes this is that table's **2017 ceiling row** (stale) |
| C | **GYD 220,000 / mo · 50,769 / wk** | internal "Confirmed" register `EXP-49` | **contributions** (intent) | `contributions` meta / decision log (EXP-49) | = the 2017 table row (same stale figure as B, with its weekly) |
| D | **GYD 256,800 / mo · 59,262 / wk** | NIS public FAQ `SIG-01` | **contributions** (signal) / **debt-management** | `SIG-01`; `debt-management` `BR-16` | Per dm BR-16 this is the **pre-2020 value** that was raised to 280,000 |

**Debt-management corroborates side A.** `debt-management.BR-16` (`P_GOV`, from D3, 02_certified §2a
carry) states the ceiling "effective 1 Jan 2020: monthly **256,800 → 280,000**; weekly
**59,262 → 64,615**; stated in effect as of June 2026" and explicitly "ties into the
cross-capability ceiling confusion flagged for the Weaver — not resolved here." This independently
places 256,800 (D) as the *superseded* pre-2020 figure and 280,000 (A) as the current one, and 220,000
(B/C) as older still.

**Circumstantial evidence (for the human, not a Weaver ruling):** side A ($280,000, eff. 2020) is the
only figure that is in-corpus, verified, dated, and continuously effective, and it is independently
corroborated by debt-management's transition record. Benefits' $220,000 (B) is very likely the
**stale 2017 ceiling row** carried forward in a booklet marked "subject to change". Neither
`contributions` nor `benefits` nor `debt-management` resolved this within its own slice — all three
deferred it to the Weaver / gate. The Weaver does **not** pick a side.

**Both/all sides are represented in the master graph** (surfaced-not-merged): contributions carries
$280,000 as its certified as-is fact with the 4-way dispute flagged OPEN; benefits holds $220,000
UNRESOLVED in `ben:ben_parameter` and takes no position in `ben:P_ELIG_CALC`; debt-management holds
it in `dm:dm_parameter`.

**PROPOSED resolution (human decides — NOT applied):** adopt **A — GYD 280,000 / mo, 64,615 / wk,
effective 01-JAN-2020** as the canonical operative ceiling, and publish it in the rules-as-code
parameter register (`cc:C_RULES` / `cc:P_RULES_CONFIG`) as the single governed, effective-dated
source that benefits, contributions and debt-management all read. Because adopting a value **changes
a rule** in benefits (C-1) and confirms it in contributions/debt-management, on approval this routes
back to the **benefits Arbiter** (and debt-management for BR-16) as `defer → SME confirmation`, and
those slices re-run to consume the governed value — it is **not** written into the master here.
**Owner: Product lead + SME (statutory).**

**HUMAN DECISION (2026-07-09): Option A adopted — "go with latest."** GYD 280,000/month, GYD
64,615/week, effective 01-JAN-2020, is the canonical operative insurable-earnings ceiling — the only
value that is in-corpus, verified, dated, continuously effective, and independently corroborated by
a second capability (debt-management). GYD 220,000 (B/C) and GYD 256,800 (D) are both superseded
historical values (2017 and pre-2020 respectively), not live alternatives. Per the routing above,
`benefits.C-1` and `debt-management.BR-16` should re-enter their Arbiter as `defer → SME confirmation`
of this value before their respective graphs are considered final — not yet executed, flagged as a
follow-up action, not silently applied to those capabilities' already-approved graphs.

---

## CONFLICT-02 — Contribution-record mastering / ownership divergence — **MEDIUM**

The "contribution record" is read across capabilities but **mastered in four different systems**,
and no single slice owns it end-to-end. This is a same-entity / different-master conflict, so it is
surfaced, not merged (merging would assert a mastering decision the Weaver is not authorized to make).

| capability | node | master system | role |
|---|---|---|---|
| contributions | `con:con_account`, `con:con_payment`, `con:con_schedule` | `mdm` / `payments` / `core` | **owns** the real contribution data (collection, posting, reconciliation) |
| cross-cutting | `cc:contribution` | `nims` | Phase-1 transactional master (legacy NIMS) |
| benefits | `ben:ben_contribution` | `mdm` | read as "wage-history basis (cross-capability boundary)" for eligibility/calc |
| refunds-appeals | `ra:ra_contribution` | `interop` | read as "contribution / wage-schedule reference" for refund date-reconciliation |

Every reference resolves to a real local node (no dangling edge / coverage gap), but the four point
at different master systems for the same real-world entity.

**PROPOSED resolution (human decides — NOT applied):** designate **contributions** as the owning
capability and name **one** system of record for the contribution ledger (candidate: `mdm` for the
canonical account summary with the transactional detail in the Phase-1 `nims` → target `core`
per the cross-cutting S-11/S-12 coexistence decision), then convert the benefits / refunds-appeals /
cross-cutting references into explicit read-links to it. Route to **architect** (data architecture)
with the **contributions Arbiter**; do not merge in the master. **Owner: Architect.**

**HUMAN DECISION (2026-07-09): logged, not resolved now.** Kept open as a known gap in the master
graph — each capability's reference stays exactly as built (no dangling edges, just four masters for
one real-world entity). Revisit with the architect when data-architecture work on the ledger's
system of record is actually scheduled, rather than forcing a mastering decision today.

---

## Cross-capability items RESOLVED by the Weaver (no human decision needed — recorded for sign-off)

These were legitimate merges/links (identity by official code), not conflicts:

- **Undrawn Benefit — benefits.B-26 → refunds-appeals (gap closed).** `benefits.B-26` was a
  `defer — needs source` placeholder ("not built") on `ben:P_PAY`; `refunds-appeals` built the full
  content under official form code **B700F1 UB R0 / F-1** (`ra:ra_ub_claim`, `ra:P_UB_CLAIM`,
  BR-13..BR-18) and flagged the cross-link. Linked via an explicit read edge
  `ben:P_PAY → ra:ra_ub_claim` (LINK ONLY, no new logic). Closes a gap benefits could not close
  itself. *(Note: within refunds-appeals, the UB spousal-threshold exception INT-6/BR-15 remains an
  intra-capability `defer — needs SME` open item — untouched.)*
- **`INSURED_PERSON` (NIS number) and `EMPLOYER` (employer registration number)** canonical entities
  merged cleanly (all constituents master in `mdm`; provenance preserved). See `tobe_master.md`.
- **`C100F1A CS R0`** confirmed as ONE canonical form across registration (self-employed
  registration, E-28/E-29, G-7) and contributions (self-employed monthly declaration, GAP-5).

## Form-duplication items with STATUS (not merged — either resolved elsewhere or a source gap)

- **`NOTICE_OF_DISALLOWANCE_VC.pdf` (F-7)** — already dropped from refunds-appeals and re-tagged to
  **registration** at the registry level; not built into any graph; content awaits OCR once
  re-homed. No conflict; status confirmed.
- **`Refund form.pdf` (F-8)** — duplication across refunds-appeals / cross-cutting / benefits is
  **UNRESOLVED (`defer — needs source`)**: 5 filename matches, differing timestamps, sameness **not
  confirmable**. The Weaver does not assert identity. This is an **open source gap**, not a conflict
  to decide — route to Librarian/Excavator for source retrieval + OCR, then re-tag.

---

## OUT OF SCOPE for the Weaver — intra-capability open items (left exactly as each slice filed them)

These are **not** cross-capability conflicts and were **not** touched. They remain open in the
master graph and re-enter through their own slice's gap-closure loop:

- **benefits** — Survivors' Widower minimum age (`BR-14 / C-3`, D4 ">45" vs D2 ">55"),
  `defer — needs SME`; OAP rate floor (`C-2 / BR-3`), `defer — needs SME`.
- **compliance** — signatory / code disputes (C-1/C-2/G-7 open per its structure proposal).
- **debt-management** — signatory / code disputes and interest-rate `BR-9` held UNRESOLVED (EN-11).
- **refunds-appeals** — G-A and INT-6 (UB spousal threshold) open, plus C-2 field-count.

---

## GATE — GLOBAL RECONCILIATION REQUIRED

The master graph (`tobe_master.json`) is **not final** and must **not** be projected until:
1. **CONFLICT-01 (ceiling)** and **CONFLICT-02 (contribution mastering)** each have a recorded human
   decision (architect + product / SME), and
2. the canonical entity registry in `tobe_master.md` is approved.

Deciding CONFLICT-01 or CONFLICT-02 in a way that changes a rule routes back to the owning
capability's **Arbiter as `defer`** and re-runs that slice — it is never edited into the master.
After sign-off, the **Projector runs once** on `tobe_master.json` for the unified system
deliverables (map + BRD).

**GATE: APPROVED (2026-07-09).** Both conflicts have a recorded human decision (CONFLICT-01: option A
adopted; CONFLICT-02: logged, not resolved). The canonical entity registry (`INSURED_PERSON`,
`EMPLOYER`, both keyed by official code, all constituents mastered in `mdm` with no merge conflicts)
is approved as-is — the merges themselves were clean, not disputed. The Projector may run once on
`tobe_master.json`.

**Outstanding follow-up, not yet executed:** per CONFLICT-01's resolution, `benefits.C-1` and
`debt-management.BR-16` should route back to their respective Arbiters as `defer → SME confirmation`
of the $280,000 ceiling before those two capabilities' graphs are treated as fully final — this has
not been done automatically and should be tracked as a follow-up action, not silently applied.
