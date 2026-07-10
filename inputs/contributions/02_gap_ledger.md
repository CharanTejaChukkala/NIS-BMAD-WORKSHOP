# 02 — Gap Ledger (Excavator pass + Auditor updates) — Contributions

Items known to exist in the `capability: contributions` / `mode: as-is` slice of
`outputs/00_source_registry.md` but not read, only partially read, or not readable with confidence in
this Excavator pass. Each should be closed by a scoped Excavator re-run (or a Librarian re-run if the
source needs to be located first) per the pipeline's gap-closure loop before the contributions capability
is considered fully extracted.

> **Auditor status keys added below:** `OPEN`, `CLOSED (Auditor)`, `CONFIRMED-OPEN (Auditor)`, `NEW (Auditor)`.

## 1. Document identified in the registry but not located

| Item | Registry path (as listed) | Why it matters | Status |
|---|---|---|---|
| `sample CSV file for Sage Accpac.csv` | `10 - Client Documents/June 29 2026/sample CSV file for Sage Accpac.csv` (registry row, as-is / data-model / contributions / med confidence) | Could not be located via `sharepoint_search` despite ~8 distinct query attempts. **No fact in `01_asis.md` rests on this file.** If it documents an existing NIMS-to-Sage-Accpac general-ledger export/integration, that would be a material as-is fact currently absent from the graph. | **CONFIRMED-OPEN (Auditor).** Independently re-searched ("Sage Accpac", "Accpac … csv", GL/journal keywords) — the file itself never surfaces; only *references* to a "NIMS → CSV → Sage ACCPAC" process appear inside excluded/forward-looking artifacts (a Refund-Contributions FRD; `MoM_Discovery_Session13_NIS_June10_2026.docx`). Genuine source-not-found, not a search-effort gap. **Importance raised:** the references confirm a live accounting-system integration exists. Needs a Librarian re-run / direct folder browse. |

## 2. Documents read but only from a sample, not a full/authoritative extract

| Item | What's missing | Status |
|---|---|---|
| D6 — Electronic lodgement sample file.txt | Only sample rows reviewed; no field-width/data-dictionary doc to confirm exact byte boundaries. DE-16 field list is best-effort, tagged `inferred`. | **OPEN.** Auditor confirms record-type framework (O/I/R, PENS/CREDIT) is attested; byte layout stays inferred → DE-16 `tier: review`. Also see item 4 (capability-boundary). |
| D7 — contribution schedule CSV sample file.txt | Only sample rows read; field boundaries inferred visually, no data dictionary. Logged as `inferred` (DE-17). | **OPEN (structure).** Auditor re-read sample rows; groupings match DE-17. Field boundaries stay inferred → DE-17 `tier: review`. (Existence + the second location are now confirmed — see item 3.) |

## 3. Duplicate-location claims that could not be independently confirmed

| Item | Issue | Status |
|---|---|---|
| `contribution schedule CSV sample file.txt` | The registry implied a copy at `10 - Client Documents/June 29 2026/` alongside the two other June-29 files; the Excavator could only retrieve the `…/Benefits/Short-Term/Documents requested on June 2, 2026/` copy. | **CLOSED (Auditor).** The `10 - Client Documents/June 29 2026/contribution schedule CSV sample file.txt` copy **is now directly confirmed** via search (same content snippet `038196202604MA17906017LA ROC THANABHA…`). The BMAD copy is the excluded mirror. Duplicate-location claim resolved. |

## 4. Capability-boundary flags (surfaced per the run's explicit instruction, not treated as extraction failures)

| Item | Registry-assigned capability | Content actually observed | Status |
|---|---|---|---|
| `Control file for number generation.txt` (`NEXT_EMPLOYEE_NO`) | contributions | Single next-sequence-number control for employee/registration numbering — a Registration concern | **CONFIRMED-OPEN (Auditor).** Source re-read: single field `NEXT_EMPLOYEE_NO`. Genuinely mis-scoped-by-folder → Registration. Kept `flag: capability-boundary` (DE-15, `tier: review`). Librarian/human to decide corpus-wide re-tag. |
| `Electronic lodgement sample file.txt` (O/I/R bank-lodgement) | contributions | Direct-bank-deposit file **crediting pension payments** to beneficiaries — Benefits disbursement (money out), not contribution collection | **CONFIRMED-OPEN (Auditor).** Source re-read: `RB,PENS,…,CREDIT,…,Pension Payments`. Genuinely mis-scoped-by-folder → Benefits disbursement. Kept `flag: capability-boundary` (DE-16/P-3/A-5, `tier: review`). Librarian/human to decide re-tag (candidate: benefits, or a cross-cutting "Payments" grouping). |

## 5. Cross-capability duplicate (not a gap; flagged for the Weaver — entity resolution across capabilities is the Weaver's job)

| Item | Locations | Status |
|---|---|---|
| Form code **C100F1A CS R0** ("Statement of Income — Self-Employed") | `contributions` (D2) **and** `registration` (`Discovery/Registration/Self-Employed Requirements/FORM_C100F1A_CS_R0.pdf` per registry) | **OPEN — for Weaver.** Auditor confirms it is a single instrument by unique official code + identical title + identical revision date (October, 2019) — genuinely the same form, not a coincidental code collision. The registration-side PDF did not independently surface in Auditor search, so a byte-level compare was not completed. Not merged here; Weaver reconciles to one canonical `C100F1A CS R0`. |

## 6. Regulation text not available within this capability's own sources

| Item | Issue | Status |
|---|---|---|
| R-1 (NIS & Social Security Regulations) and R-2 (Self-employed Regulations) | Both forms name the governing Regulations but cite no specific section/clause; the Regulations' own text is a cross-cutting source (`cross-cutting/01_asis.md` D12), not in this slice. Deadlines/penalties (BR-4/5/6) are attested from the forms, not cross-verified to statute. | **OPEN.** Auditor confirms R-1/R-2 are attested *references only* (`tier: auto` as references). The underlying statutory thresholds/deadlines remain to be cross-checked against cross-cutting D12 during SME certification of BR-5/BR-6. |

## 7. Arithmetic/derivation not stated as an explicit formula

| Item | Issue | Status |
|---|---|---|
| Form CS3 (F-1), box 8 "Amount Payable $" | Layout implies Amount Payable = sum of box 6.7 + box 7.5 totals, but no explicit formula text on the form. Logged as inferred, not added as a stated BusinessRule. | **OPEN.** Auditor confirms no formula text exists on the form (box 8 present, no instruction). Correctly kept out of the certified rule set. Needs SME confirmation if the roll-up rule is to be asserted. |

## 8. Excluded from this pass by design (not gaps — recorded for completeness)

| Item | Reason |
|---|---|
| `00 - Planning/FPD/Feature Modules/Contributions/*` (feature notes; suffix-less copies of FORM_CS3 and FORM_C100F1A_CS_R0) | Registry mode = `intent`; Planning-folder exclusion. Any as-is-looking form copies are exact duplicates of D1/D2. (Auditor used the suffix-less C100F1A copy only to re-verify the *same instrument's* field content — the same-code/same-title/same-revision-date form.) |
| Approval Matrix / Screen Flow / TO-BE Self-Declaration / Voluntary Contributor Onboarding | Registry mode = `intent` (forward-looking design). Out of scope for as-is; belongs to Listener/Benchmarker. |

---

## Auditor pass — new / changed items

| # | Item | Detail | Status |
|---|---|---|---|
| 9 | **BR-9 mismatch** (re-enters extraction) | `01_asis.md` BR-9 claims "52 distinct dated occasions" (actual **56** rows) and "ceiling and both standard rates move together" (contradicted — the ceiling changes far more often than the standard rates). Quarantined in `02_certified.md`; corrected residual **BR-9′** offered as `tier: review`. | **NEW (Auditor).** Correction flows backward via the decision log; if the Arbiter accepts BR-9′, the corrected text supersedes BR-9. |
| 10 | **DE-14 descriptor** | `01_asis.md` describes DE-14 as a "52-row table"; actual **56 rows**. Values themselves verified correct. | **NEW (Auditor).** Descriptor corrected in `02_certified.md`; DE-14 carried `tier: review` + NEEDS SME CERTIFICATION. |
| 11 | **Node-count reconciliation** | Excavator GATE says "7 System/Actor/Regulation nodes … 39 nodes"; true count is **8** S/A/R and **40** total nodes. | **NEW (Auditor).** Non-material; certified tally uses 40. |
| 12 | **BR-1/BR-7 annotation** | Excavator note "only the penalty percentage changed between the 01-JAN-2020 and 01-JUL-2021 rows" is unsupported — the two rows are identical across all 10 printed D3 columns; the period break is driven by a non-printed `TB_CONTRIB` field. | **NEW (Auditor).** Does not affect the certified ceiling/rate facts; noted for accuracy. |

**Total distinct open/confirmed-open gap items: 8** (items 1, 2×2, 4×2, 5, 6, 7) — with item 3
**closed** and 4 Auditor-originated correction items (9–12) added.

## GATE — AWAITING HUMAN REVIEW

Item 3 is closed (duplicate location confirmed). Items 1, 2, 4, 5, 6, 7 remain open for their
respective closure paths (Librarian re-run for the Sage Accpac CSV; SME/field-spec for the inferred
layouts and the box-8 formula; Librarian re-tag decision for the two capability-boundary files;
Weaver for the cross-capability C100F1A duplicate; cross-cutting D12 cross-check for R-1/R-2).
Items 9–12 are Auditor corrections that re-enter via the decision log. No item is closed by
assumption. STOP for review.
