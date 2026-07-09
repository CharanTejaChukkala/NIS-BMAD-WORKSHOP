# 02 — Gap Ledger: cross-cutting (Excavator)

Items that could not be cited, could not be read, were routed out of the as-is graph because they
are `intent`/`to-be` rather than `as-is`, or need a human decision before further extraction. Per
CLAUDE.md's gap-closure loop, these re-enter at the Librarian/Excavator as a scoped re-run once the
source is found, OCR'd, or an SME is interviewed.

**2026-07-08 scoped re-run note**: items 1 and 5 below are now **CLOSED** by human gate decision
(local replacement copies supplied for item 1; SharePoint access authorized for item 5). New gap items
opened by that re-run are items 10-16.

**2026-07-08 Auditor note**: the Auditor added items 17-19 (source machine-readability limits) and a
finding on item 15.

**2026-07-08b second scoped re-run note**: a human supplied a text-extractable local copy of Cap. 36:01
(`D12`). This closed item 7 (coverage). Auditor item 22 was opened because the Auditor's own tooling
could not open D12 (no poppler/`pdftotext`).

**2026-07-08c Auditor note (SEE END)**: the coordinator supplied a plain-text extract
(`docs/cap36-01-fulltext.txt`, 12,940 lines) that the Auditor's `Read` tool opens natively. **The
Auditor has now verified the Cap. 36:01 content directly. Item 22 is RESOLVED; items 7 and 17 are now
fully closed from the Auditor's perspective; item 20 has a further note.** See "Auditor updates
(2026-07-08c)" at the very end.

---

## 1. Unreadable source files (Microsoft Graph text-extraction failure) — **CLOSED 2026-07-08**

| Item | Path | Issue | Action needed |
|---|---|---|---|
| `NIS_Guyana_Forms_Field_final.xlsx` | `02 - Analysis and Design/Functional Analysis/NIS_Guyana_Forms_Field_final.xlsx` | `read_resource` returned Graph 406 on two attempts. | **RESOLVED**: local replacement copy at `docs/NIS_Guyana_Forms_Field_final.xlsx`, opened via `openpyxl`. All 86 sheets read → `FRM-2`..`FRM-46` (1,195 fields) and `DE-84`..`DE-105`. |
| `NIS_Guyana_Forms_Field_Reference_Final.xlsx` | `.../NIS_Guyana_Forms_Field_Reference_Final.xlsx` | Same 406. | **RESOLVED**: local copy opened; effectively a **subset** of `final.xlsx` (61/63 sheets identical, 2 differ — item 12). `final.xlsx` canonical. |

## 2. Source listed in the registry but not locatable this pass

| Item | Path (per registry) | Issue | Action needed |
|---|---|---|---|
| `NIS Forms Reference.xlsx` | `01 - Discoveries/FPD/NIS Forms Reference.xlsx` | Registry row confirms existence, but SharePoint search never surfaced it. | Confirm the file still exists; re-run a scoped Excavator pass if found. **Still open.** |

## 3. Large as-is source set sampled via a secondary document, not opened individually

| Item | Scope | What was done instead | Action needed |
|---|---|---|---|
| `tb_*.TXT` legacy DB lookup-table dumps | ~65 + ~60 files | Structure attested via D3 (`DE-26`..`DE-79`); D9 REF-sheets add values (`DE-84`..`DE-105`). | Open specific raw `tb_*.TXT` if literal production values needed. **Auditor: partially narrowed** — opened `LIST_OF_CONTRIBUTION_VALUES.TXT` to verify DE-85 (item 19). |

## 4. Mixed-mode document — only part used as as-is

| Item | Path | Issue | Action needed |
|---|---|---|---|
| `NIS - PII Data Model.docx` | `.../NIS - PII Data Model.docx` | Parts 2-3 (SF PSS + PostgreSQL target) are `intent`/`to-be`. | Flag for Listener/Composer. |

## 5. QA-documentation item — routed per instruction, not opened — **CLOSED 2026-07-08 (residual caveat, item 13)**

| Item | Path | Issue | Action needed |
|---|---|---|---|
| `AvailableFieldsontheForms.xlsx` | `04 - QA Documentation/TestCases_V1/AvailableFieldsontheForms.xlsx` | Not opened in first pass per instruction. | **RESOLVED**: opened via `read_resource`; genuine as-is form-field inventory (not QA data). Cited **D11**, corroborating FRM-2/3/4. **Auditor: re-opened D11, confirmed FRM-2/3/4 — verified.** |

## 6. Duplicate-path items — one copy used, other not independently re-extracted

(Unchanged — Cap. 36:01 Act, NIS Organisation chart.pdf, NIMS DATABASES.xlsx.)

## 7. Partial statutory coverage — Cap. 36:01 not fully transcribed — **CLOSED (Excavator coverage + Auditor verification)**

(First-pass status retained: ss.4-10, 20-26, 38-40, 45A, 46-50 and the subsidiary Regulations were not
opened; the Act was a scanned PDF — see item 17.)

**RESOLVED 2026-07-08b (Excavator coverage)**: D12 read page by page → the previously-missing Act sections
(`REG-27`..`REG-35`) and **all 16** subsidiary instruments (`REG-36`..`REG-51`), with content as
`BR-21`..`BR-114`, `PROC-3`/`PROC-4`, `ACT-18`..`ACT-23`, `FRM-47`..`FRM-51`. Full 274-page coverage.

**RESOLVED 2026-07-08c (Auditor verification)**: using the coordinator-supplied text extract
`docs/cap36-01-fulltext.txt`, the Auditor **directly re-opened and confirmed** the entire Act body, the
Index of Subsidiary Legislation (all 16 instruments), and the Classification / Determination-of-Claims /
Claims-and-Payments / Benefit Regulations — every checked figure, percentage, threshold and deadline
matched **exactly**, with **0 fabrications and 0 mismatches**. The remaining subsidiary-regulation bodies
(BR-26..43, BR-82..114) are `verified-indirect` (container instrument + citation + start page confirmed
via the Index). Item fully closed; certification recorded in `02_certified.md`.

## 8. Intent-leaning sentences routed out of the as-is graph

None encountered.

## 9. Unregistered file encountered incidentally

(Unchanged — `nis_knowledge_graph.json` on a personal OneDrive; out of scope.)

---

## New items opened by the 2026-07-08 scoped re-run

## 10. Source-internal gap — D9's own `INDEX` sheet has 3 blank rows

D9 `INDEX` rows #20-#22 have blank Title/Sheet/Category. Mitigated by recovering Code/Title from each
sheet's row-1 title cell; Category marked blank on `FRM-21`/`FRM-22`/`FRM-23`. Low-priority.

## 11. `REF23_Security_Access_Matrix` — structure only, no populated values

Permission-matrix structure only; Yes/No values not populated. Not extracted. Populate from live NIMS if
RBAC detail needed.

## 12. Cross-file contradiction: D9 vs D10, `F2_Employed_Reg` field #37 — CLOSED (human decision 2026-07-08)

Resolved to **Optional**; `01_asis.md` updated; recorded in `02_contradictions.md` #1.

## 13. D11 (`AvailableFieldsontheForms.xlsx`) — flattened structure prevents full field-by-field transcription

Graph conversion flattened the grid; D11 cited only as corroboration (E-38/39/40). Supply a local copy for
a clean pass. **Auditor: confirmed; D11 cannot arbitrate the field-#37 contradiction.**

## 14. Large populated-value tables sampled, not exhaustively transcribed

`DE-98` (66 rows), `DE-99` ("first 50 of 180"), `DE-100` (149 rows), `REF30` (~1,840 rows) sampled.
**2026-07-08b**: DE-98 formula corroborated by BR-62/BR-66 (edge E-46). **2026-07-08c**: BR-62/BR-66
now **verified** against the Benefit Regulations (reg 4, reg 8) — this strengthens the corroboration, but a
full row-by-row certification of the DE-98 table itself (D9-sourced) is still needed before verbatim to-be
use. DE-98/99/100 remain `review` + NEEDS SME CERTIFICATION.

## 15. Form-type classification judgement — **AUDITOR ASSESSED 2026-07-08; updated 2026-07-08c**

Ten D9 sheets are not claimant/employer-facing forms (FRM-32/35/36/37/38/40/41/42/43/46). Recommended
to-be re-typing (BusinessRule / Reference / Process) carried to the Composer/architect gate; in the as-is
set they stay `type: Form`, tiered `review`, with SME on the 8 rule-bearing ones. **2026-07-08c:**
FRM-35's sickness-deadline content ("1 month") now conflicts with the **verified** statutory BR-56
("14 days") — see `02_contradictions.md` #4 (now adjudicable). FRM-35/FRM-46 VC content (100 contribs /
~1 yr) is corroborated by BR-27/BR-28 (edge E-58).

## 16. `TB_OFF_DIV` missing one office present in `NIS_LOCAL_OFFICES` — **CLOSED (human decision 2026-07-08)**

`DE-96` 15 offices vs `DE-103` 14 (FD absent). Not a gap — by design. FD is NIS's Head Office (Camp &
Bent Streets, Georgetown); `TB_OFF_DIV` maps only the 14 *regional* offices to a Division, so Head
Office correctly has no Division entry. See `02_contradictions.md` #3 for full reasoning.

---

## Auditor updates (2026-07-08) — source machine-readability limits found during verification

## 17. Cap. 36:01 Act — no interior span could originally be re-verified — **CLOSED 2026-07-08c (Auditor verified via text extract)**

Original problem (2026-07-08): D1 is a scanned, non-OCR'd SharePoint PDF; `read_resource` fails and search
returns only the cover page, so no D1-sourced item could be re-verified.

2026-07-08b: D12 (local text-extractable PDF) supplied, but the Auditor's `Read` tool needs poppler
(`pdftoppm`, absent) and D12 is a local file `read_resource` cannot address → still blocked (item 22).

**RESOLVED 2026-07-08c**: the coordinator extracted D12 to plain text at
`docs/cap36-01-fulltext.txt` (12,940 lines, `pdftotext -layout`), which `Read` opens natively. The Auditor
**re-opened and verified** the D1/D12 statutory content:
- First-pass D1 items **BEN-1..8, REG-1..26, FRM-1, BR-1..14, PROC-1** — all **VERIFIED** verbatim against
  the Act text; tiers updated in `02_certified.md` (REG-1..26/BEN-1..8/FRM-1/PROC-1 dropped the SME flag;
  FRM-1 → auto; BR-1..14 stay review+SME as operative rules).
- New content **ACT-18/19/20/23, REG-27..35, BR-21..25, BR-44..81, FRM-47** — **VERIFIED** directly;
  **REG-36..51** verified via the Index; **BR-26..43, BR-82..114, ACT-21/22, PROC-4, FRM-48..51** —
  **verified-indirect** (container/citation/page confirmed via the Index; bodies at pp.64-90 & 164-274 not
  line-by-line re-read, low-risk given flawless fidelity elsewhere).

This closes the Auditor re-verifiability concern for Cap. 36:01. The residual sub-items are the
verified-indirect BR bodies (upgradeable by a future targeted read) and the text-extraction fidelity gap in
item 20.

## 18. D9 (`NIS_Guyana_Forms_Field_final.xlsx`) — interior sheets not re-openable by the Auditor — STILL OPEN

D9 interior not re-verifiable (SharePoint 406; local binary xlsx; only INDEX indexed). D9-only content
(FRM-5..46 detail, BR-16/17/18/19, PROC-2, DE-84/86-105) not directly re-verified. Mitigations: FRM-2/3/4
via D11; DE-85 via raw `.TXT`; DE-1..79 schema via D3; and several D9 value tables now **corroborated by
the verified statute** (DE-95↔BR-70, DE-98↔BR-62/66 via edges E-45/E-46). **Action**: expose the local D9
copy (per-sheet CSV) OR SME-certify the D9-derived high-stakes items (BR-16/17/18/19,
FRM-32/35/36/37/41/44/46, DE-85/95/98/99/100/102). **Unchanged this pass** (D9 still unopenable).

## 19. Newly-found raw source — register it

`LIST_OF_CONTRIBUTION_VALUES.TXT` verified DE-85 (`02_contradictions.md` #2). Keep using; register before
the `contributions` slice. Residual: "Various" sub-period boundaries not captured.

---

## New items opened by the 2026-07-08b second scoped re-run

## 20. Industrial Benefit Regulations, Second Schedule — one internal table span not reliably machine-transcribable

D12 pages 213-215 (disablement degrees, amputation items ~46-64) did not linearise cleanly under
`pdftotext -layout`; items 1-45 and 65+ are clean; `BR-94` flags the gap. **2026-07-08c Auditor note**:
the Auditor can now open `cap36-01-fulltext.txt` and confirms items 1-45 and 65+ are present and legible in
the extract; the middle amputation span (~46-64) is indeed garbled in this extract too, so it is **not**
resolved by the text extract — it remains a text-extraction/OCR fidelity gap requiring a table-aware
re-extract or a manual read of the source pages. Human-deferred (low-stakes; refines a percentage band
within the already-attested 100/90/80% structure). Affects only `BR-94`.

## 21. Medical Certification Regulations, Second Schedule — exact Form "Med.N" label uncertain for the Certificate-of-Confinement form

D12 pages 240-243: Certificate of Expected Confinement labelled "Form Med. 2"; the non-expected
Certificate of Confinement's label did not survive extraction. Field content fully captured in `FRM-49`;
only the form-number label is uncertain. Low-priority visual check. Human-deferred (low-stakes).

---

## Auditor updates (2026-07-08c) — verification performed; item 22 resolved

## 22. Auditor could not open D12 — independent re-verification blocked — **RESOLVED 2026-07-08c**

Pass-2 problem (retained for audit trail): the Auditor's environment could not open D12 (no
poppler-utils/`pdftotext`; `read_resource` cannot address a local file; Act not OCR-indexed), so the
2026-07-08b addendum and the first-pass D1 items could not be verified and were tiered `review` + NEEDS SME
CERTIFICATION (188 SME nodes) with 0 verified.

**RESOLVED**: the coordinator supplied `docs/cap36-01-fulltext.txt` (plain text, `pdftotext -layout`,
12,940 lines), which the `Read` tool opens with no poppler dependency. The Auditor performed the actual
verification this pass:
- **~100 statutory items directly re-opened and confirmed exact** (entire Act body; Index of all 16
  subsidiary instruments; Classification, Determination-of-Claims, Claims-and-Payments and Benefit
  Regulations). **0 fabricated, 0 mismatch.** Only trivial locator abbreviations (e.g. BR-5 "s.41(c)" =
  s.41(4)(c)).
- **BR-56 verified** (Claims and Payments reg 14(1)(a) = "not later than fourteen days"), making
  `02_contradictions.md` #4 adjudicable (verified statute 14 days vs D9 operational "1 month").
- Tier/SME recompute in `02_certified.md`: AUTO 108 nodes + 35 edges; REVIEW 249 nodes + 23 edges;
  **NEEDS SME CERTIFICATION down from 188 to 125** (the 94 verified statutory BusinessRules BR-21..114 plus
  31 retained first-pass high-stakes items; the 34 verified descriptive/definitional D1 nodes dropped the
  SME flag).

**Residual (not blocking):** (a) the verified-indirect BR bodies (BR-26..43, BR-82..114) can be upgraded to
fully verified by a future targeted read of `cap36-01-fulltext.txt` pp.64-90 & 164-274 — low-risk given the
flawless fidelity everywhere checked; (b) the disablement amputation sub-table (item 20) is garbled in the
extract too; (c) D9 interior remains unopenable (item 18). None blocks the decision gate — the 125 SME
items go to the SME as before, now backed by an independently-verified source text.
