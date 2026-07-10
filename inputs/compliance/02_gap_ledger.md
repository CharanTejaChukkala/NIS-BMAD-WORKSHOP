# 02 — Gap Ledger — Compliance

Companion to `01_asis.md`. Logs everything that could not be cited as an as-is fact: unreadable
sources, missing procedural detail, and items requiring human/SME closure. Per CLAUDE.md's gap
closure loop, these items re-enter at the Librarian/Excavator as a scoped re-run once the
underlying source is found, made readable, or an SME is interviewed.

## 1. Unreadable scanned-image PDFs (no OCR performed — no field guessed)

| Gap ID | File | Path | Issue | Attempted mitigation |
|---|---|---|---|---|
| G-1 | Disapproval of Compliance Certificate - Employer.pdf | `NIS - External/Discovery/Compliance/Disapproval of Compliance Certificate - Employer.pdf` | `read_resource` returned empty content (no extractable text — scanned image). No `downloadUrl` was exposed by the SharePoint search tool for this item, and no other download/fetch tool is available in this environment to pull the binary for local OCR (`tesseract`/`pdftotext`) via Bash, per the guardrail "Bash is only for OCR of downloaded copies" — there was no copy to download. | Confirmed the master procedure document (D3, `C100- Issuance of Compliance Certificates.pdf`) reproduces a generic specimen of this exact form under form code **C100F78 R0** in its Appendix VII (D3, p.21-22), fully transcribed in `01_asis.md` as F-7 / BR-31 / BR-32. That specimen is generic (not employer-specific) — it does **not** confirm whether this standalone Employer-variant file differs in any field. Not asserted as identical; logged as an open gap. |
| G-2 | Disapproval of Compliance Certificate - Self employed.pdf | `NIS - External/Discovery/Compliance/Disapproval of Compliance Certificate - Self employed.pdf` | Same as G-1. | Same as G-1 — no self-employed-specific variant of F-7's fields confirmed. |
| G-3 | Temporaty compliance certificate - Employer.pdf | `NIS - External/Discovery/Compliance/Temporaty compliance certificate - Employer.pdf` | Same as G-1 (scanned image, empty `read_resource` result). | The master procedure document's Appendix IV reproduces a generic Temporary Compliance Certificate specimen under form code **C100F88 R0** (D3, p.18), transcribed as F-4 in `01_asis.md`. Employer-specific variant fields not confirmed. |
| G-4 | Temporary compliance certificate - Self employed.pdf | `NIS - External/Discovery/Compliance/Temporary compliance certificate - Self employed.pdf` | Same as G-1. | Same as G-3 — self-employed-specific variant fields not confirmed. |

**Recommended closure path:** re-run a scoped Excavator pass on these 4 files once either (a) a
text-extractable copy is supplied, or (b) a human with access to the SharePoint tenant can export/
screenshot the pages for manual OCR and field-by-field human certification (per the "PDFs → OCR →
human field certification" guardrail). Until then, no field from these 4 files is present anywhere
in `01_asis.md`.

## 2. Missing procedural documentation

| Gap ID | Item | Issue |
|---|---|---|
| G-5 | Non-Liability Determination process (P-2) | All 14 Non-Liability Letter templates (D8–D21) are **output artifacts** — none of the compliance-tagged sources describe the *process* that produces them: who investigates a non-liability claim, what evidence is required, what approval chain exists (contrast with the fully-documented C100 procedure, which specifies Clerk → Inspector → Chief Inspector → Head Office Manager/Area Manager approval chains for certificates). P-2 is recorded as `mode: as-is`, `attested: false` (inferred) in `01_asis.md` solely from the consistent shape of the 14 letters. |
| G-6 | Non-Liability Letter document control number | Every other form in this capability carries an official code (`C100F72 R1`, `C100F78 R0`, etc.). No equivalent code, revision date, or control number appears anywhere on any of the 14 Non-Liability Letter templates. `01_asis.md` keys this form family as F-9 with `code: null` rather than inventing one. |
| G-7 | D12 (Student.docx) content mismatch | This template is filed in the "Non-Liability Templates" folder alongside 13 letters that each state a specific non-liability/exemption finding. D12 instead confirms an *active* employed registration under a named employer. Either (a) this is a mislabeled/misfiled template, (b) there is an undocumented non-liability nuance specific to student-employees that this Excavator does not have enough context to state correctly, or (c) the folder name is imprecise and this document belongs to a different category. Extracted verbatim as BR-44/F-9 in `01_asis.md` but flagged for SME confirmation before the Auditor certifies it as an as-is non-liability rule. |

## 3. Cross-capability boundary note (not a gap in this capability, but not resolved here)

| Item | Note |
|---|---|
| Disapproval grounds (a) and (f) (D3, Appendix VII) | Reference "contributions... due owing and payable" and "failed to honour your agreement with the National Insurance Board in liquidating your indebtedness" — these concepts (debt status, Board-sanctioned agreements) are owned/produced by the `debt-management` capability's own sources (`Debt Management Overview.pptx`, `Entering Emp. Agreement Cases in Module.docx`, `ENTERING EMPLOYER CASES INTO THE DEBT MANAGEMENT MODULE.docx`, `Steps for Court Action.docx`). No merge attempted here — flagged for the Weaver's cross-capability entity-resolution pass, since compliance and debt-management were run as separate capability slices per the pipeline's golden rule. |

## 4. Documents seen during search but correctly excluded (not gaps — logged for transparency)

The following were repeatedly surfaced by SharePoint search while locating the compliance sources
above, and were **not opened for content**, per the BRD/Blue Prints/BMAD-output guardrail:
- `NIS_Compliance_Appeals_BRD_v1.0.docx`, `v1.1.docx`, `v1.2.docx`, `v1_0_Reviewed with comments.docx`
  (multiple copies under `08 - Project Management/BRD/BRD Client Copy/Complaince, Appeals and Debt
  Management/`, `NIS - External/Blue Prints Documents for NIS Review/BRDs/`, and `02 - Analysis and
  Design/Phase-1 Discovery Blueprint Docs/BP_BRDs/`)
- `NIS_Compliance_Appeals_Module_FRD_v1_0.docx` (under `02 - Analysis and Design/Phase-1 Discovery
  Blueprint Docs/BP_FRDs/` and `NIS - External/Blue Prints Documents for NIS Review/FRDs/`)

These are excluded corpus-wide per `00_source_registry.md` and were not read by this Excavator
pass, consistent with every other capability slice run so far.

---

## 5. AUDITOR ADDENDUM (verification pass — 2026-07-09)

The Auditor re-opened D1, D2, all 23 pages of D3, and all 14 Non-Liability templates (D8–D21)
against their cited spans. Updates to the gaps above:

| Gap ID | Auditor finding | Status |
|---|---|---|
| G-1..G-4 | Still unreadable in this environment. **Re-confirmed** that no field from D4–D7 appears in `01_asis.md` and that the C100F78 R0 / C100F88 R0 specimens (from D3) are **not** asserted to be identical to the missing employer/self-employed variants. No content guessed. | OPEN — unchanged |
| G-5 (P-2 inferred) | **Confirmed genuinely undocumented.** Read all 23 pages of D3 (covers only Temporary/Standard/Trusted-Traders certificate processes) and searched the corpus for a non-liability determination SOP — none exists. P-2 correctly stays `attested: false` / inferred; certified at `tier: review`, cannot pass to Composer as attested until an SOP is sourced or an SME is interviewed. | OPEN — confirmed; needs source **or** SME |
| G-6 (no control number) | **Confirmed genuine as-is characteristic.** All 14 templates read in full; none carries a `C100F##` code or revision number — only a `GLO/L/YY/MM/NNNN` case reference. This is not a numbering scheme the Excavator missed. | OPEN — confirmed characteristic |
| G-7 (Student.docx) | **Mislabeling CONFIRMED.** D12 is a registration/employment-status confirmation ("is registered … as an employed person … is a student"), not a non-liability determination. **Correction to this ledger's earlier wording:** D12 is **not** the source of BR-44 (BR-44 = D18, over-60-not-registered). D12 underpins **only** the structural rules BR-36/BR-47/BR-48 (true of all 14 letters, verified) and the F-9 family node — it is **not** the basis of any substantive non-liability ground (BR-37..BR-46). No fabricated fact to quarantine; the anomaly is flagged `NEEDS SME CERTIFICATION`. | OPEN — confirmed; needs SME classification |
| Debt cross-ref | **Confirmed** as a Weaver-level cross-capability touchpoint. Verified in D3 App. VII (grounds a, f) and D1 FOR OFFICIAL USE (Board-sanctioned agreement). Not merged or resolved here. | Weaver hand-off — unchanged |

**New items raised by the verification pass** (detail in `02_contradictions.md`):

| Gap/Conflict ID | Item | Status |
|---|---|---|
| C-1 | Disapproval-letter signatory conflict inside D3 (p.11 "Head Office Manager/Area Manager/Office Manager/Local Office Supervisor" vs Appendix VII p.22 "General Manager"). | OPEN — SME to confirm authoritative signatory |
| C-2 | Application-form revision-metadata conflict (`C100F72`/`C100F72A`: R0 vs R1; Oct 2019 vs Oct 2022) across D3 Records table, D3 intro, D3 Appendix II, and standalone D1/D2. Affects official-code entity keys of F-1/F-2. | OPEN — SME/document-owner to confirm current revision |

## GATE — AWAITING HUMAN REVIEW

7 original gap items (4 unreadable source PDFs, 2 missing-documentation items, 1 content-mismatch
flag) + 1 cross-capability boundary note, now joined by **2 contradictions** (C-1, C-2) raised
during the Auditor's verification pass. None blocks the *facts that were extracted and verified*,
but the following need human/SME closure before those touchpoints reach the Composer:

1. G-1..G-4 — pursue OCR/export access for the 4 scanned PDFs (before or after decision gate).
2. G-5 (P-2) — source a non-liability SOP **or** schedule an SME interview; P-2 stays inferred.
3. G-6 — confirm the 14 templates legitimately carry no form-control number (as-is characteristic).
4. G-7 (Student.docx) — SME to classify: misfiled, distinct category, or imprecise folder name.
5. C-1 — SME to confirm who signs the C100F78 R0 disapproval letter.
6. C-2 — document-owner to confirm the current revision/date of C100F72 / C100F72A.
7. Debt cross-ref — carry to the Weaver's canonical-entity pass; do not resolve in this slice.
