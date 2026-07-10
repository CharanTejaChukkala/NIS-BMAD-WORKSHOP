# 02 — Contradictions: refunds-appeals (Auditor)

Conflicts surfaced while re-verifying `01_asis.md` against source. **Surfaced, never merged.** Both
sides are recorded with their citations; resolution is a human/SME (or, for cross-capability items,
Weaver) decision. Read-only on sources.

None of these are fabrications — both sides genuinely exist in their respective sources.

---

## C-1 — D3 intra-document: "two (2) categories" vs FOUR categories enumerated

| Side | Source span | Says |
|---|---|---|
| A | `REFUND PROCESSING.docx` (D3), p.1, intro | "There are basically **two (2) categories** of refunds processed and this includes;" |
| B | `REFUND PROCESSING.docx` (D3), p.1 (list) + pp.1–6 (headings) | The same list then enumerates **four**: "1. Dual remittances…; 2. Over sixty (60)…; 3. Employers who remitted payment for secondary employees; 4. Employer who remits payment for persons over sixty (60)", each with a full CATEGORY 1–4 section. |

**Nature:** intra-document drafting inconsistency in a single source. The Excavator correctly extracted
all four categories (P-1..P-4, BR-2..BR-5). The "two (2)" appears to be an uncorrected earlier draft
count. **Not merged.** Recorded so the count "four operational categories" is not silently trusted as
exhaustive — see also the gap ledger's §A (a *fifth*, legislated refund basis exists that D3 omits).
Low risk to the extraction itself (the four categories are unambiguous); flagged for SME confirmation
that four is the intended operational set.

---

## C-2 — CR-66 refund form: 9 fields vs 15 fields (cross-capability; DEFER TO WEAVER)

| Side | Source span | Says |
|---|---|---|
| A | `REFUND PROCESSING.docx` (D3), "The applicant completes said form with the following information; a.–i." | **9 fields**: Name; Address; Date of application; NIS number; Period of the refund; Telephone number; Name of the employer(s); Address of the employer(s); Signature of applicant. Form code written **`C100F66CR RO`**. |
| B | `outputs/cross-cutting/01_asis.md` `FRM-45` (from `NIS_Guyana_Forms_Field_final.xlsx`, sheet `F44_Contribution_Refund`) — certified in `outputs/cross-cutting/02_certified.md` | **15 fields** for the same instrument, form code **`C100F66 CR R0`** ("Application for Refund of Contributions (Overpaid after Age 60)"). |

**Nature:** cross-capability discrepancy on the same official form code (field count 9 vs 15; code
spacing `CR RO` vs ` CR R0`). D3's a–i list is very likely a **prose summary** of the applicant-facing
fields, while `FRM-45` is the full form layout — but this cannot be confirmed until the standalone
CR-66 PDF is located and OCR'd (it was not found in the refunds-appeals source set — see gap ledger).
**Not merged.** Per CLAUDE.md, resolving the same entity across capabilities is the **Weaver's** job
(by official code). Surfaced here so the Weaver reconciles `refunds-appeals.F-3` ↔ `cross-cutting.FRM-45`
rather than either side being taken as complete. F-3 / BR-6 are tiered `review` in `02_certified.md`
on account of this conflict.

---

## Not a contradiction (recorded for clarity)

- **Elderly-new-entrant refund (age-60-within-one-year, reg. 11):** this is an **omission/gap**, not a
  contradiction — D3 does not *assert a conflicting rule*, it simply does not cover a refund basis the
  Regulations allow (cross-cutting `BR-33`). Logged in `02_gap_ledger.md` §A, not here.
- **`Notice_of_Appeal` form code** reads `AP1100 F 4 R0` in the re-read source, matching the Excavator's
  F-2 code — no conflict.
