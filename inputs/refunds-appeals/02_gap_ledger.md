# 02 — Gap Ledger — Refunds & Appeals

Items known to exist in the `capability: refunds-appeals` / `mode: as-is` slice of
`outputs/00_source_registry.md` that were not readable, not fully readable, or read but raise a
capability-ownership question. Each should be closed by a scoped Excavator re-run (once OCR/IT access
is available) or a human/SME decision, per the pipeline's gap-closure loop, before this capability is
considered fully extracted.

> **This file now carries two passes.** The Excavator's original ledger is unchanged below (§1–§5).
> The Auditor's addendum (§A–§C) is appended at the end with status updates and one **new
> high-priority gap** confirmed during verification.

## 1. Documents identified but unreadable (scanned PDFs, no extractable text)

| Item | Registry path | Why it matters | What was tried |
|---|---|---|---|
| `Report on decision of Appeal Tribunal.pdf` | `NIS - External/Discovery/Refunds and Appeals/Report on decision of Appeal Tribunal.pdf` | This is the only capability-native source that would attest the Appeal Tribunal's actual decision-making process/format for refunds-appeals (as opposed to the statutory description already independently extracted in `outputs/cross-cutting/01_asis.md` `ACT-20`/`PROC-3` from Cap. 36:01). Without it, `A-13` (Appeal Tribunal) in `01_asis.md` is existence-only/inferred. | `read_resource` called against both the canonical (`NIS - External/Discovery/...`) and mirror (`BMAD-NIS-Repo/Client Documents/...`) copies; both returned no content. No `downloadUrl` was exposed by the connector to fetch raw bytes for local `tesseract`/`pdftotext` OCR — this is an MCP/connector limitation, not a decision not to try. |
| `Template of statement for missing or underpaid contributions.pdf` | `NIS - External/Discovery/Refunds and Appeals/Template of statement for missing or underpaid contributions.pdf` | Plausibly the specimen for the "C-19(B)" over/under/non-payment form that `REFUND PROCESSING.docx` (D3) describes by purpose but does not itself lay out field-by-field. If confirmed, this would let `F-4` be upgraded from `inferred`/described-only to `attested`/fully transcribed. | Same as above — no extractable text returned, no download path available. |
| `NOTICE_OF_DISALLOWANCE_VC.pdf` (copy tagged `refunds-appeals`, at `10 - Client Documents/June 29 2026/`) | `10 - Client Documents/June 29 2026/NOTICE_OF_DISALLOWANCE_VC.pdf` | Would let `F-7` be upgraded from existence-only to a fully transcribed Form node, and would resolve the capability-ownership question in §3 below. | Same — no extractable text returned from either the `10 - Client Documents` copy or the `Registration/Voluntary Contributor Requirements` copy. |
| `Refund form.pdf` (copy tagged `refunds-appeals`, at `10 - Client Documents/June 29 2026/`) | `10 - Client Documents/June 29 2026/Refund form.pdf` | Would let `F-8` be upgraded from existence-only to a fully transcribed Form node, and would help confirm/deny whether this is the same instrument as `C100F66CR R0` (CR-66) described in D3. | Same — no extractable text returned from any of the three located copies (refunds-appeals-tagged, cross-cutting-tagged, benefits-tagged). |

**Recommended next step for all four:** a human/IT follow-up to obtain a local, downloadable copy
of each PDF so `tesseract`/`pdftotext` OCR can be run per the CLAUDE.md guardrail ("PDFs → OCR →
human field certification"). This mirrors the precedent already recorded for the Cap. 36:01 Act
(`00_source_registry.md`'s post-hoc registration of a locally-supplied, text-extractable copy `D12`
after the canonical SharePoint copy proved to be a non-OCR'd scan). Until then, no field from these
four documents has been asserted as fact anywhere in `01_asis.md` — only their existence/title.

## 2. Forms referenced by name/purpose but whose own layout was not located as a standalone file

| Item | Reference | What's missing |
|---|---|---|
| `C100F66CR R0` (CR-66) — Application for Refund | Described field-by-field (a-i) in `REFUND PROCESSING.docx` (D3) | The standalone form PDF/template itself (as opposed to a prose description of its fields) was not located under the refunds-appeals-tagged source set in this pass. **Note:** a form of the same code, `C100F66 CR R0` "Application for Refund of Contributions (Overpaid after Age 60)", was independently and fully transcribed (15 fields) by the cross-cutting Excavator from a different source (`NIS_Guyana_Forms_Field_final.xlsx`, sheet `F44_Contribution_Refund`) — see `outputs/cross-cutting/01_asis.md` `FRM-45`. This is very likely the same form and should be cross-checked/reconciled by the Auditor, not merged here (cross-capability entity resolution is the Weaver's job). |
| C-19(B) — "over/under/non-payment form" | Purpose described in `REFUND PROCESSING.docx` (D3): "seeks to inform management of the earnings paid to the applicant, the insurable earnings as set by the scheme, the contributions payable, contributions paid and the difference between what was payable and what was paid to the fund" | D3 explicitly says "(see attached specimen)" twice, but no specimen/attachment was delivered with the extracted text of D3, and `Template of statement for missing or underpaid contributions.pdf` (the only unread, plausibly-matching PDF in this capability's source set) could not be opened (see §1). Field-by-field layout is a gap. |

## 3. Capability-ownership ambiguity (flag, not resolved)

| Item | Ambiguity | Recommendation |
|---|---|---|
| `NOTICE_OF_DISALLOWANCE_VC.pdf` | Registry tags the `10 - Client Documents/June 29 2026/` copy `capability: refunds-appeals`, but an identically-named file also sits under `NIS - External/Discovery/Registration/Voluntary Contributor Requirements/`, tagged `capability: registration`, alongside `FORM_R400F1_VC_R0`, `F7_VC_R0.pdf` — clearly registration-module documents for Voluntary Contributors. "VC" almost certainly means "Voluntary Contributor," and a notice disallowing a Voluntary Contributor application/registration reads as a registration-capability artifact, not a refund or an appeal of a benefit/contribution decision. | Do not force-fit into either capability's graph until OCR'd. If content confirms it is a VC-registration disallowance (not a refund-related disallowance), it belongs in `registration`, and the `refunds-appeals`-tagged copy at `10 - Client Documents/...` should be treated as the same duplicate, not a distinct refunds-appeals fact. Flagged for the human gate to decide registry re-tagging. |
| `Refund form.pdf` | Same filename appears under three different capability tags at three different paths: `refunds-appeals` (`10 - Client Documents/June 29 2026/`), `cross-cutting` (`Discovery/Reference Files/Updated/`), and `benefits` (`Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/`). All three copies are unreadable scans in this pass, so content cannot arbitrate. | Once OCR'd, confirm whether this is a single generic refund-application form (in which case `refunds-appeals` is the natural canonical home, given `REFUND PROCESSING.docx`'s CR-66 process) and treat the other two locations as duplicates, per Librarian Human Gate Decision #2. |

## 4. Cross-capability corroboration available (surfaced for the Auditor, not merged)

`outputs/cross-cutting/01_asis.md` (extracted from the Cap. 36:01 Act and its subsidiary
regulations) independently attests a materially richer and more formal version of the same
refund/appeal cascade found in this capability's own operational sources:

- `ACT-20` (Appeal Tribunal composition), `BR-46`–`BR-48` (appeal filing/composition/escalation
  deadlines), `PROC-3` (full claims-determination-and-appeal cascade through the Commissioner and
  High Court) — corroborates/extends `P-6`, `BR-11`, `BR-12`, `A-13` in this file.
- `BR-31` (5-year error-refund deadline) and `BR-33` (elderly-new-entrant refund rule) — corroborates
  `BR-1`/`R-2` in this file; note the cross-cutting extraction also surfaces a *second*, distinct
  refund basis (reaching age 60 within one year of first becoming insured, 2-year application window)
  that is **not** described anywhere in this capability's own operational sources (D1-D10) and is
  therefore a real gap in the operational process documentation, not just a citation duplicate — a
  scoped follow-up should check whether the Compliance Section's four categories (D3) are a complete
  operational picture of every refund basis the Act/Regulations actually allow, or whether a "young
  elderly-entrant" refund category exists operationally but was simply not captured in `REFUND
  PROCESSING.docx`.
- `FRM-45` (`C100F66 CR R0`, 15 fields) — very likely the same form as this capability's `F-3`
  (`C100F66CR R0`, described via 9 fields in D3's prose). The two accounts partially disagree on
  field count (9 vs 15) — worth reconciling, since D3's list (a-i) may be a summary rather than the
  complete form layout.

None of the above cross-cutting nodes have been copied or merged into `01_asis.md` for this
capability — cross-capability entity resolution is explicitly the Weaver's job per CLAUDE.md. This
section exists purely so the Auditor knows the corroborating/conflicting material exists and where
to find it.

## 5. Excluded on sight (BRD/Blue Prints/BMAD — not opened, listed for transparency only)

The following filenames surfaced repeatedly in SharePoint search results while locating this
capability's canonical as-is sources. **None were opened via `read_resource`; none are cited
anywhere in `01_asis.md`.** Listed here only so a future pass does not re-discover and accidentally
open them:

- `NIS_Refund_Contributions_BRD_v1_0.docx`, `NIS_Refund_Contributions_BRD_v1_1.docx` (multiple
  copies under `08 - Project Management/BRD/BRD Client Copy/Refund Contributions/` and
  `NIS - External/Blue Prints Documents for NIS Review/BRDs/` and
  `02 - Analysis and Design/Phase-1 Discovery Blueprint Docs/BP_BRDs/`)
- `NIS_Refund_Contributions_FRD_v1_1.docx` (under `.../BP_FRDs/`)
- `NIS_Compliance_Appeals_BRD_v1_0.docx`, `v1_0_Reviewed with comments.docx`, `v1.1.docx`,
  `v1.2.docx` (multiple copies under `08 - Project Management/BRD/BRD Client Copy/Complaince,
  Appeals and Debt Management/`, `NIS - External/Blue Prints Documents for NIS Review/BRDs/`, and
  `02 - Analysis and Design/Phase-1 Discovery Blueprint Docs/BP_BRDs/`)
- `NIS_Compliance_Appeals_Module_FRD_v1_0.docx` (under `.../BP_FRDs/` and
  `NIS - External/Blue Prints Documents for NIS Review/FRDs/`)

These match the `08 - Project Management/BRD/`, `NIS - External/Blue Prints Documents for NIS
Review/`, and `02 - Analysis and Design/Phase-1 Discovery Blueprint Docs/` exclusions already
recorded in `00_source_registry.md`'s "Excluded" section.

---

# AUDITOR ADDENDUM (verification pass)

## §A. NEW — HIGH-PRIORITY GAP: legislated elderly-new-entrant refund not operationalised (missing-rule risk)

**Confirmed genuine, not an extraction error.** The refunds-appeals operational source `REFUND
PROCESSING.docx` (D3) was re-read in full: it operationalises **exactly four** refund categories
(Cat.1 dual-employer, Cat.2 over-60, Cat.3 secondary-employer, Cat.4 over-60 employer differential)
and describes **no** elderly-new-entrant refund. The Cap. 36:01 subsidiary legislation independently
attests a **fifth, distinct refund basis**:

- `outputs/cross-cutting/01_asis.md` **`BR-33` (`CONTRIB-REFUND-ELDERLY-ENTRANT`)** — *"An insured
  person who reaches age 60 within one year of first becoming insured is…"* — cited to **Contributions
  Regulations, reg. 11**; Auditor-verified (verified-indirect) and **GATE-APPROVED** in
  `outputs/cross-cutting/02_certified.md`. (Distinct from `BR-31` = the 5-year error-refund deadline,
  which *does* correspond to this capability's R-2/BR-1.)

**Why this matters (per CLAUDE.md):** "A missing eligibility rule is the fatal error." A refund basis
that the Regulations grant but the operational process omits is exactly that class of risk — a
claimant with a valid statutory refund entitlement could be turned away because the operational
process never contemplates their case.

**Closure path (re-enters at Librarian/Excavator):**
1. SME interview with the Compliance Section: is the elderly-new-entrant refund handled operationally
   under an existing category, under a separate un-documented procedure, or not at all?
2. Locate any operational document for it; if none exists, this is an as-is process gap to record for
   the to-be design (not to invent as an as-is fact).
3. Confirm the exact application window (cross-cutting notes a 2-year window; `BR-33`'s full text and
   reg. 11 should be read verbatim to pin the number before any downstream rule relies on it).

Do **not** add this rule to the refunds-appeals as-is graph until sourced operationally or certified by
an SME — it is currently attested only in the *legislation* (cross-cutting mode), not in refunds-appeals
operational practice.

## §B. F-7 ownership — new corroborating evidence found (recommend re-tag to `registration`)

While verifying, a **third, independent pointer** to F-7's true home surfaced:
`02 - Analysis and Design/Functional Analysis/Screen Designs Analysis/Voluntray contributor
onboarding.docx` references `NOTICE_OF_DISALLOWANCE_VC` explicitly under "Document flow for the
Voluntary Contributor." Together with the "VC" filename and the sibling copy in
`Registration/Voluntary Contributor Requirements/`, the evidence now strongly favours **registration
(VC onboarding)** ownership, not refunds-appeals. Content still unreadable (scan). **Recommendation:**
human gate re-tags D9/F-7 to `registration`; F-7 is quarantined from the refunds-appeals to-be graph
in the interim (tiered `review` in `02_certified.md`). Closes/redirects §3 row 1 pending that decision.

## §C. Status updates to §1–§4

- §1 (four unreadable scans): **status unchanged — still unreadable.** Re-attempted `read_resource`
  on D7, D9 (both copies) and D10 (refunds-appeals copy) this pass; all returned no content. Search-
  index body for D9 and every `Refund form.pdf` copy is the filename only (no text layer), consistent
  with scanned images. OCR/IT follow-up still required.
- §1 (`Refund form.pdf` sameness): the three tagged copies have **differing modified timestamps**
  (refunds-appeals 2026-06-15 18:15; cross-cutting 14:51; benefits 14:49) and no exposed size, so
  byte-identity **cannot be confirmed from metadata** — they may not be the same instrument. Treat as
  three separate unread items until OCR arbitrates.
- §2 (CR-66 / C-19(B)): unchanged — standalone CR-66 form and C-19(B) specimen still not located. The
  9-vs-15-field CR-66 discrepancy is now formally logged as contradiction **C-2** (`02_contradictions.md`).
- §4 (cross-capability corroboration): confirmed accurate. `BR-33` located and quoted (§A above);
  A-13↔`ACT-20` corroboration noted in `02_certified.md` (not merged).

---

## GATE — AWAITING HUMAN REVIEW

Open gaps blocking full certification of this capability:
1. **§A high-priority:** legislated elderly-new-entrant refund (cross-cutting `BR-33`, Contributions
   Regs reg. 11) not operationalised in D3 — needs SME interview + scoped re-run. Missing-rule risk.
2. **§1:** four scanned PDFs (D7, D8, D9, D10) unreadable — need OCR/IT follow-up. A-13, F-4, F-7, F-8
   remain existence-/description-only.
3. **§B / §3:** `NOTICE_OF_DISALLOWANCE_VC.pdf` (F-7) — recommend re-tag to `registration`; human gate
   to decide. Do not build into refunds-appeals graph until resolved.
4. **§1 / §3:** `Refund form.pdf` (F-8) triple-tag duplication unresolved and sameness unconfirmable.
5. **§2 / C-2:** standalone CR-66 form and C-19(B) specimen not located; 9-vs-15-field CR-66 discrepancy
   to be reconciled by the Weaver against cross-cutting `FRM-45`.

The Auditor asserted no new domain fact. Verification found **0 fabricated/mismatch citations**. These
gaps re-enter at the Librarian/Excavator once OCR/IT access is available or an SME is interviewed, per
the CLAUDE.md gap-closure loop.
