# 02 — Gap Ledger (Excavator) — Debt Management

Logged during extraction of `outputs/debt-management/01_asis.md`. Nothing below was invented or
guessed; each item is either (a) content that could not be read/cited, (b) a forward-looking
statement embedded in an as-is document that must not be recorded as as-is fact, or (c) a
source-internal inconsistency flagged rather than silently resolved.

## A. Unreadable / inaccessible content (never guessed)

1. **Embedded screenshot images ("Appendix N") in D2, D3, D4 — not extracted.**
   `Entering Emp. Agreement Cases in Module.docx` (D2) references Appendices 29–35;
   `ENTERING EMPLOYER CASES INTO THE DEBT MANAGEMENT MODULE.docx` (D3) references Appendices 1–14;
   `ENTERING SELF-EMPLOYED CASES.docx` (D4) references Appendices 14–28. All three are inline
   screenshots of actual NIMS screens embedded in the `.docx` files. The `read_resource` extraction
   returned only placeholder markers ("Appendix N") with no visible/OCR'd text or image content —
   this tool call could not download a local copy of the `.docx` for `Bash`/`tesseract` OCR (no
   file-download primitive was exposed to this session; SharePoint content came back as extracted
   text only, not a binary file on disk). **No field-level screen layout, button label, or menu
   text from these appendices was inferred or fabricated.** If the human wants field-level NIMS
   screen detail (e.g., exact field labels on the Non/Under Payments Agreements screen CN_4700), a
   human-in-the-loop download-and-OCR pass on these three `.docx` files is needed — flag for
   `defer — needs SME/tooling` per the CLAUDE.md gap-closure loop.

2. **Steps for Court Action.docx (D5)** contains no images/appendices — fully read, no gap.

3. **Debt Management Overview.pptx (D5) [sic — D1]** — full deck read via `read_resource`; slide
   numbers were not returned by the tool, only slide-heading text and body content in reading
   order. Locators throughout `01_asis.md` cite the slide's own heading text rather than a slide
   number — **flag for the Auditor**: if a downstream stage needs exact slide numbers (e.g. for a
   PPT-native review), the deck should be re-opened directly in PowerPoint/SharePoint UI to confirm
   ordinal slide numbers; this was not verifiable from the extraction tool's output alone.

## B. Numeric / parameter gaps (rule exists, exact value not stated in source)

4. **BR-9 — exact current interest rate value not stated.** D1 states the applicable interest rate
   equals "the rate charged by commercial banks on overdrafts... or such other rate... as may be
   prescribed" (Cap. 36:01 s.41(1)) and that "The Finance Controller will provide the applicable
   interest rate as needed" (D1, slide "#2 Cont. CALCULATION OF INTEREST ON LATE PAID
   CONTRIBUTION"). **No numeric percentage is given anywhere in the 5 debt-management source
   documents.** This is a high-stakes gap (it is a direct input to the debt/interest calculation the
   whole capability exists to perform) — recommend `defer — needs SME` (Finance Controller or Debt
   Recovery Manager) at the Arbiter stage, not an inferred figure.

## C. Source-internal inconsistencies (flagged, not silently resolved)

5. **NIMS screen-code citation mismatch for "Business Address" screen.** D3 step 4 reads: *"Enter
   Number 31 to go into the Basic Registration Details to show the Business Address and print the
   Screen (EQ_2031)"* — but every other reference to the same conceptual screen across D1
   ("Some Important Screens on NIMS", items A/B/C) and D4 (step 4, "print the screen (EQ_1031)")
   uses **EQ_1031**, not EQ_2031. This looks like a typo in D3 (transposed digits) rather than a
   genuinely distinct screen, but this Excavator pass did not silently correct it — DE-14 in
   `01_asis.md` cites D3's literal "EQ_2031" text alongside D1/D4's "EQ_1031" without merging the
   codes. **Recommend the Auditor/human confirm which code is correct** (or whether both exist and
   serve different sub-views) before the Composer treats DE-14 as a single canonical screen entity.

6. **D1's step-lettering in "4 Debt recovery mechanisms" is internally inconsistent** — items A, B,
   C are labeled, followed by an unlettered paragraph ("Debt Analysts visit defaulters"), then item
   E (skipping D), and the very next slide reuses letter "C" for "Court Cases Filed" (logically the
   continuation after "F. Enter into an Agreement..."). Extracted faithfully in BR-14/BR-20 without
   renumbering or inventing a missing "D" label — flagged in `01_asis.md`'s "Contradiction/
   consistency flags" section so the Auditor does not mistake this for an Excavator transcription
   error.

## D. Intent-mode statements found inside as-is documents (routed to the Listener, not recorded as as-is fact)

Per CLAUDE.md's "mode is per-assertion, not per-document" rule, the following forward-looking
statements appear inside the five otherwise-as-is source documents and were **not** carried into
the as-is graph in `01_asis.md`. They are handed off here for the Listener stage (stakeholder
intent) to pick up when it runs for this capability.

7. **D1, slide "Action Required to enhance efficiency" (following "1. Establishing Debt Owed…"):**
   *"Currently, NIMS codes are not updated in all cases because payment is required before entry in
   NIMS. Action is needed to allow nil codes to be entered regardless of payment status."* — intent
   (proposed system change), not as-is.

8. **D1, slide "Action Required to enhance efficiency" (following the Compliance→DMU workflow
   paragraph):** *"Currently, the Debt Management Department reports only on debts from impounded
   records for current or prior arrears... the Debt Management Department should report all prior
   arrears payments in two categories: established non-payment or underpayment, and direct
   payments..."* — intent (proposed reporting-category change), not as-is.

9. **D1, slide "2. Calculate the Real Debt", "Action Required to Improve Efficiency":** *"Update
   the current system to freeze interest on real debt for three months from the date the Demand
   Notice is served. If the debt is not paid within this period, recalculate the amount on the
   payment date. Repeat this process after each payment until the debt is fully settled."* — intent
   (proposed change to the interest-freeze rule). **Note for the Auditor:** this directly conflicts
   in spirit with BR-6 (current as-is practice: interest is frozen indefinitely once determined) —
   the conflict itself is a useful signal that BR-6 may be a known internal pain point, not a rule
   NIS wants preserved unchanged, but that determination belongs to the Listener/Arbiter, not this
   Excavator pass.

10. **D1, slide "Things that can contribute to Queries", "Required Action to Improve Efficiency":**
    *"If a payment is about to be entered for a period already paid by direct payment, or if the
    period appears in another non-payment or underpayment case, the cashier should receive a
    pop-up notification and be asked whether to proceed."* — intent (proposed UI/validation
    feature), not as-is.

11. **D3, "Actions to Enhance Operational Efficiency" (two bullets):** recommends (a) allowing
    partial record updates per paid month/portion instead of waiting for full settlement, and
    (b) updating the Module to handle non-payment cases with breaks in the period (currently the
    Demand Notice only reflects continuous first-to-last-month periods). Both are intent (proposed
    system changes), not as-is.

12. **D4, "Recommended Actions to Enhance Operational Efficiency" (two bullets):** identical in
    substance to item 11 above, restated for the self-employed case-entry procedure. Intent, not
    as-is.

## E. Entity-key observations (not fixable by this Excavator, noted for the Composer/Weaver)

13. **No official form/document code found in source for several generated documents.** Unlike
    Registration/Benefits forms (which carry codes such as `R400F4A`, `C100F1A`), none of the five
    debt-management source documents states a code for the Demand Notice, Reminder Notice, Final
    Demand Notice, Promissory Note, Plaint, Summons, or Writ of Execution (DE-4 through DE-11 in
    `01_asis.md`). These are keyed by name only, with `code: —` and an explicit note in each row.
    If such codes exist in the legacy system (they plausibly do, given the ISO 9001:2015
    controlled-form-numbering practice the Scout briefing notes for NIS generally), they were not
    stated in the debt-management as-is corpus read for this pass — flag as `defer — needs source`
    if a code-level match to another capability's form catalog is later required.

## F. Scope-adequacy items (see `01_asis.md`'s "Scope-adequacy findings" section for full detail — summarized here for the ledger)

14. `NIS_Compliance_Appeals_BRD_v1.0/v1.1/v1.2` (+ "Reviewed with comments") — contains a "Debt
    Management Unit – Debt Computation & Recovery" section with more detail than this capability's
    as-is corpus. Correctly excluded under the BRD guardrail; not a gap in this Excavator's own
    process, but a standing limitation on how deep the as-is graph can go without a human decision
    to reopen that guardrail (not recommended here — just noted).

15. `arrears & demand notice.docx` (inside `Workshop Transcripts.zip`, personal OneDrive location,
    dated 7 July 2026 call) — a genuinely new, unregistered discovery artifact on this exact topic,
    outside the SharePoint tree the Librarian classified. **Recommend `defer — needs source`
    treatment: a scoped Librarian re-run to register this file (and check for other files in the
    same personal-drive locations) before this capability's as-is scope is considered closed.**

---

**Total gaps logged: 15** (2 unreadable-content items, 1 numeric-parameter gap, 2 source-internal
inconsistencies, 6 intent-mode handoff items, 1 entity-key observation, 3 scope-adequacy items — one
of which recommends a scoped Librarian re-run).

---

# AUDITOR ADDENDUM (verification pass over `01_asis.md`)

The Auditor re-opened and read all five sources in full and re-examined every Excavator gap. Results
below. Two new gaps added (16–17); existing items dispositioned. **New total: 17 gaps.**

## Disposition of Excavator gaps

- **Item 4 (interest rate) — CONFIRMED genuine.** After a complete re-read of D1–D5, no numeric
  interest rate appears anywhere; D1 references it as the commercial-bank overdraft rate "as
  prescribed," with "the Finance Controller will provide the applicable interest rate as needed,"
  and BR-2 says interest accrues "at the current rate." **Keep `defer — needs SME`; do not guess a
  figure.** HIGH-STAKES — feeds BR-8/BR-9 and the whole debt calc. (Task item 2 satisfied.)
- **Item 5 (EQ_2031) — RESOLVED to a confirmed source-typo cluster, escalated.** D3 step 4 actually
  contains **two** non-standard variants — `EQ_2031` *and* `EQ_31` — in the same sentence, against
  `EQ_1031` used consistently 3× in D1 and once in D4. Near-certain mis-keying; **not silently
  corrected** — recorded as contradiction **C-1**, DE-14 tiered `review`, confirm with NIMS/SME.
  (Task item 5a satisfied.)
- **Item 6 (lettering) — CONFIRMED source-internal, not an extraction error.** Verified in the D1
  deck exactly as flagged (A,B,C,—,E; "C" reused). Recorded as **C-4**. Low-stakes. (Task item 5b
  satisfied.)
- **Items 7–12 (six "Action Required / Recommended Actions" statements) — CONFIRMED all six present
  in-source and correctly excluded from the as-is graph.** Each is forward-looking ("Action is
  needed…", "should report…", "Update the current system…", "should receive a pop-up…", "It is
  recommended to modify…", "The Module should be updated…") and is correctly mode-tagged `intent`
  and routed to the Listener, per CLAUDE.md's per-assertion mode rule. **None leaked into as-is
  fact.** Item 9 additionally logged as cross-mode tension **C-3** with BR-6. (Task item 3
  satisfied.)
- **Item 13 (entity-key gap) — CONFIRMED a genuine as-is characteristic, not an extraction miss.**
  Re-read confirms none of the five docs assigns a code to the Demand/Reminder/Final-Demand Notices,
  Promissory Note, Plaint, Summons, or Writ of Execution. This is expected: the notices are
  NIMS-printed outputs and the Plaint/Summons/Writ are **court-issued legal instruments**, not
  NIS-controlled numbered forms like `R400F4A`. Keep `code: —`; do **not** invent codes. Escalate to
  `defer — needs source` only if a later cross-capability form-catalog match is required. (Task item
  4 satisfied.)
- **Items 14–15 (scope-adequacy) — unchanged.** Item 15 (`arrears & demand notice.docx`, new
  unregistered 7-Jul-2026 transcript) remains the standing recommendation for a scoped Librarian
  re-run before this slice's as-is scope is closed. Not actioned by the Auditor.

## New gaps found by the Auditor

16. **NIMS screen-36 (Self-Employed) code inconsistency — NEW.** D1 "Some Important Screens" section
    C uses **IP_1036** for the assessed-income/business-address screen; D4 step 5 uses **EQ_1036**
    for the same screen. The Excavator captured both in DE-15's code field but did not flag the
    disagreement. Recorded as contradiction **C-2**; DE-15 tiered `review`. `defer — needs SME`
    (NIMS confirmation). Low-stakes.

17. **Possible un-extracted "amnesty on contribution interest" content in D1 — NEW, verify source.**
    The SharePoint search snippet for `Debt Management Overview.pptx` opens with *"amnesty on
    contribution interest"*, but the full `read_resource` deck extraction contains **no** amnesty
    slide or body text (it may be a title-slide subtitle, speaker note, or slide the text extractor
    dropped). An interest-amnesty programme would bear directly on interest owed (money). **`defer —
    needs source`: re-open the D1 deck natively in PowerPoint/SharePoint to confirm whether an
    interest-amnesty provision exists and was missed.** Not fabricated in either direction — logged
    for a human check.

## Non-gap corrections carried forward (see `02_certified.md`)

- **BR-24 scope correction:** "confirm employer status is Active" is attested in D3 (employer) step 4
  only; D4 (self-employed) has no such check. The rule over-generalizes to self-employed. Tiered
  `review`; the Composer must scope the Active-status clause to the employer path. Not a new gap
  (source is complete for each persona) — a citation-precision correction.
- **ACT-18 (Cashier) provenance:** named in-source only inside intent-adjacent efficiency narration,
  not on the pure as-is "Receipts used" slide. Tiered `review`. Not a gap; a strength-of-attestation
  flag.
- **Markdown/JSON edge drift in `01_asis.md`:** two prose-table edges (`ACT-19 requests ACT-9`;
  `ACT-14 issues judgment`) are absent from the JSON contract and therefore not carried. Housekeeping
  note for the Composer; not a source gap.

**New total gaps logged: 17.**

## GATE — AWAITING HUMAN REVIEW

This ledger has been updated by the Auditor. No `GATE: APPROVED` marker is present. Items requiring
human/SME disposition at the appropriate gate:
- Item 4 (interest rate) — `defer — needs SME`, HIGH-STAKES, do not guess.
- Items 5 / 16 (screen-code inconsistencies C-1/C-2) — `defer — needs SME` (NIMS), low-stakes.
- Item 15 (new unregistered `arrears & demand notice.docx`) — `defer — needs source` (scoped
  Librarian re-run).
- Item 17 (possible amnesty content in D1) — `defer — needs source` (native re-open of the deck).
Do not proceed to Listener/Benchmarker/Arbiter until this gate is signed off.
