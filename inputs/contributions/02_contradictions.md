# 02 — Contradictions (Auditor) — Contributions

Conflicts are **surfaced, never merged**. Both sides are recorded with their sources. Nothing here
is resolved by the Auditor.

**No internal contradiction was found among the contributions as-is sources themselves.** D1 (CS3
rates 8.4%/5.6%/1.5%) is consistent with D3 (rate table current rows); D2, D4, D7 are mutually
consistent. The two entries below are (1) a cross-*capability* relevance note and (2) a corpus-vs-
external discrepancy — neither is an internal contribution contradiction.

---

## XREF-1 — Cross-capability (NOT an internal contribution contradiction) — MATERIAL TO `benefits.C-1`

Recorded here per instruction as a **certified as-is fact with an explicit cross-reference**, because
the conflict it feeds lives *between* capabilities and is therefore the **Weaver's** to resolve — not
this capability's internal conflict, and **not to be edited into `benefits` (that slice is closed).**

**Certified contributions fact (Side A — in-corpus, attested, clean):**
- Insurable-earnings / contribution **ceiling = $280,000.00/month, $64,615.00/week**, continuously
  effective **01-JAN-2020 → 31-DEC-2026** (open row).
- Source: `NIS - External/Discovery/Contributions/LIST_OF_CONTRIBUTION_VALUES.TXT`, final two rows
  (verified verbatim by the Auditor). Also the structural table `TB_CONTRIB` in
  `CONTRIBUTION_DATABASE_SCHEMAS.txt`.

**The open `benefits.C-1` it bears on (do not resolve here):**
- Side B1: D4 *Benefits Payable Booklet* — **$220,000/month**, marked "subject to change".
- Side B2: external-only source — **$280,000**.
- (`benefits.C-1` is SME-deferred in the benefits slice.)

**Auditor note for the Weaver / whoever revisits benefits.C-1:**
- The contributions corpus independently and cleanly attests **$280,000/month effective 01-JAN-2020**.
- **$220,000/month is itself a historical row in this same contributions table** — the ceiling for
  **01-JAN-2017 → 31-DEC-2017**. This strongly suggests the Benefits Payable Booklet's $220,000 is a
  **stale (2017-era) figure**, and that the "external-only $280,000" is in fact corroborated *inside*
  the corpus by the contributions rate table.
- Action owner: **Weaver**, at the global reconciliation gate, keying on the shared insurable-earnings
  ceiling concept across `contributions` and `benefits`. No cross-slice edit is made now.

---

## C-2 — As-is corpus vs. external (effective-date of the $280,000 ceiling)

| Side | Statement | Source | Mode |
|---|---|---|---|
| A (corpus) | $280,000/month ceiling **effective 01-JAN-2020** | D3 `LIST_OF_CONTRIBUTION_VALUES.TXT` (verified verbatim) | as-is (authoritative) |
| B (external) | NIS public website states the ceiling effective **"January 1, 2025"** on one page and **"January 2020"** on another | Scout `outputs/00_context.md` (external website, not an as-is corpus source) | external / briefing |

**Disposition:** surfaced for the human. The **corpus (D3) is the as-is source of record**; the
website is external and internally self-inconsistent. The Scout explicitly warned to expect this
class of discrepancy. Not merged, not resolved by the Auditor.

## GATE — AWAITING HUMAN REVIEW

- **XREF-1** is a certified contributions fact carrying a cross-reference to the open `benefits.C-1`.
  It requires **no contributions-side action**; it is flagged for the **Weaver**. Whoever reopens
  benefits.C-1 should see that $280,000 is in-corpus here and that $220,000 is this table's 2017 value.
- **C-2** (corpus 01-JAN-2020 vs website 2025/2020) is surfaced for human awareness; corpus governs
  the as-is.
- Neither is resolved here. STOP for review.
