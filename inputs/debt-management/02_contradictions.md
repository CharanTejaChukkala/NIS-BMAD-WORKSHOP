# 02 — Contradictions (Auditor) — Debt Management

Conflicts surfaced during certification of `01_asis.md`. Per CLAUDE.md, contradictions are
**surfaced, never merged**: both sides are recorded verbatim with sources; the human/SME decides.

---

## C-1 — NIMS Registration/Business-Address screen code (screen 31)

Same conceptual screen, three different codes across the corpus:

- **EQ_1031** — D1 "Some Important Screens on NIMS" (used 3×: section A Debt Management Module, B
  Employers, C Self-employed — all "Screen 31 (EQ_1031)"); **and** D4 step 4:
  *"…print the screen (EQ_1031)."*
- **EQ_2031** — D3 step 4: *"Enter Number 31 to go into the Basic Registration Details to show the
  Business Address and print the Screen (EQ_2031)."*
- **EQ_31** — D3 step 4, next sentence: *"Verify that the address shown in Screen (EQ_31) matches
  the address on the employer schedules…"*

**Auditor assessment:** near-certain typo cluster in D3 step 4 (`EQ_2031` and `EQ_31` are almost
certainly mis-keyings of `EQ_1031`, which D1 uses consistently three times and D4 confirms).
**Not merged.** DE-14 carries the canonical `EQ_1031` with the D3 variants recorded; tiered
`review`. Low-stakes, but confirm with NIMS/SME before the Composer treats DE-14 as one entity.
Resolves gap-ledger item 5.

## C-2 — NIMS screen-36 Self-Employed code (assessed income / business address)  *(NEW)*

Same conceptual screen (Self-Employed, Screen 36, assessed income / business address), two codes:

- **IP_1036** — D1 "Some Important Screens on NIMS" section C: *"Assessed Income – Screen 36
  (IP_1036) … Business Address - Screen 36 (IP_1036)…"*
- **EQ_1036** — D4 step 5: *"…print the screen (EQ_1036). NB: Ensure that the assessed income
  displayed on screen (EQ_1036)…"*

**Auditor assessment:** genuine source-internal code disagreement (prefix `IP_` vs `EQ_`). The
Excavator captured both in DE-15's code field (`EQ_1036/IP_1036`) but did **not** flag the conflict.
Surfaced here; **not merged.** DE-15 tiered `review`. Confirm with NIMS/SME. This one was not in the
original gap ledger — added as gap-ledger item 16.

## C-3 — Interest-freeze duration (as-is vs intent, cross-mode)

- **As-is (BR-6)** — D1 "2. Calculate the Real Debt": *"After the Debt Management Department
  determines this amount, interest is frozen. The defaulter pays only the established sum,
  regardless of the repayment period."* → interest frozen **indefinitely** once real debt set.
- **Intent (same slide, "Action Required to Improve Efficiency")** — *"Update the current system to
  freeze interest on real debt for **three months from the date the Demand Notice is served**. If
  the debt is not paid within this period, recalculate the amount on the payment date. Repeat…"*

**Auditor assessment:** this is a **cross-mode tension**, not a same-mode fact conflict — the second
statement is a forward-looking change request (correctly excluded from the as-is graph and routed to
the Listener as intent, gap item 9). Recorded here because it signals BR-6 may be a **known internal
pain point**, not a rule NIS wishes to preserve unchanged. Disposition belongs to Listener/Arbiter,
not the Auditor. BR-6 remains certified as-is (`review · SME`); the intent statement stays a Listener
handoff.

## C-4 — D1 "4 Debt recovery mechanisms" step lettering (source-internal quirk)

- Slide labels items **A, B, C**, then an **unlettered** line ("Debt Analysts visit defaulters"),
  then **E** (no D).
- The **next** slide's heading reuses **"C. Court Cases Filed"** (logically following
  "F. Enter into an Agreement…").

**Auditor assessment:** presentation/authoring inconsistency in the source deck, **not** a conflict
of fact and **not** an extraction error. BR-14/BR-20 extracted faithfully without renumbering.
Low-stakes; no action beyond this note. Resolves gap-ledger item 6.

---

## Non-contradiction observations (recorded so they are not mistaken for conflicts)

- **D1 "Some Important Screens" section A** lists *Arrears* and *Documents* both as "Screen 31
  (EQ_1031)", whereas the procedure docs use **CN_4327A** (arrears, screen 15) and **CN_4327B**
  (documents, screen 16). This is most plausibly two different NIMS contexts (Enquiry-menu view vs
  Debt-Management-Module maintenance), not a contradiction. DE-19/DE-20 are correctly sourced from
  the procedure docs (D3). No merge, no conflict logged — noted only.
- **D3 step 6** uses "screen 44" to verify no existing payment (employer path); **D4** uses
  `EQ_1046`/`EQ_1051` (self-employed, DE-22). Different persona paths, not a conflict. D3's "screen
  44" was not extracted as an entity — acceptable (no code beyond "44").

## GATE — AWAITING HUMAN REVIEW

Four conflicts (C-1..C-4) surfaced, none merged. C-1 and C-2 are NIMS screen-code disagreements
needing NIMS/SME confirmation (low-stakes, tier review). C-3 is a cross-mode as-is/intent tension
routed to the Listener/Arbiter. C-4 is a source authoring quirk, faithfully extracted. STOP for
sign-off.
