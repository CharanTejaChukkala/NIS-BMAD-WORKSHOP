# 03 — Expectations (Listener) — Debt Management

Two strictly separated streams: **Intent** (internal discovery transcripts/MoM — primary) and
**External signal** (NIS Guyana's own public channels only — secondary, bounded, `tier: review`).
Neither stream is as-is fact; neither is merged into `02_certified.md`; neither is promoted to a
to-be graph here. This file is an input to the Arbiter, not a decision.

Grounding read before extraction: `02_certified.md` (93 nodes: 64 auto / 29 review, 19 NEEDS SME),
`02_contradictions.md` (C-1..C-4), `02_gap_ledger.md` (17 gaps, including gap 4 — the unresolved
interest-rate value — and gap 15, the unregistered `arrears & demand notice.docx`), and
`00_context.md` (Scout).

---

## Intent

### Sources read for this pass

| ID | File | Path | Mode / class per registry |
|---|---|---|---|
| T1 | `Debt Management Overview.pptx` (D1, as-is doc — six embedded forward-looking passages routed here by the Excavator/Auditor) | `NIS - External/Discovery/Debt Management/` | as-is document; assertions below are the per-assertion `intent` sentences it contains |
| T2 | `ENTERING EMPLOYER CASES INTO THE DEBT MANAGEMENT MODULE.docx` (D3, as-is doc — two embedded intent bullets) | `NIS - External/Discovery/Debt Management/` | as-is document; two `intent` bullets |
| T3 | `ENTERING SELF-EMPLOYED CASES.docx` (D4, as-is doc — two embedded intent bullets, mirrors T2) | `NIS - External/Discovery/Debt Management/` | as-is document; two `intent` bullets |
| T4 | `MoM_Discovery_Session14_NIS_June12_2026.docx` | `NIS - External/Discovery/Meeting Minutes/MoM/` | `intent`, transcript, cross-cutting (Agenda item 1 = "Debt Management Unit (DMU) – discovery") — read in full |
| T5 | `NIS_Contributions_Approval_Matrix.docx` | `02 - Analysis and Design/Functional Analysis/Contribution/` | `intent`, process, contributions — read in full (its own title: "Draft, Partially Confirmed") |

T1–T3 are the six "Action Required to enhance efficiency" / "Recommended Actions to Enhance
Operational Efficiency" statements the Auditor already confirmed (gap-ledger items 7–12) — confirmed
present in-source and correctly excluded from the as-is graph; incorporated below as stakeholder
intent, not treated as new discoveries. T4 and T5 are new Listener-side reads: T4 is the
Excavator-flagged "Debt Management Unit (DMU)" discovery session named in the task brief; T5 is the
`contributions`-tagged approval-matrix the Excavator flagged as "a candidate input for this
capability's future Listener pass." Neither is a BRD/Blue Prints/BMAD-output file. No file under
`NIS_Compliance_Appeals_BRD*`, any `BRD`/`Blue Prints` folder, or `MAD-NIS-Repo/BMAD Output/*` was
opened.

### Expectation items

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| E-1 | Allow "nil" NIMS codes to be entered regardless of payment status — currently blocked because payment is required before entry | Case Entry (NIMS) | attested | {T1, slide "Action Required to enhance efficiency" (following "1. Establishing Debt Owed…")} |
| E-2 | DMU should report all prior-arrears payments in two categories — established non-payment/underpayment, and direct payments — instead of only debts from impounded records | Reporting & Monitoring | attested | {T1, slide "Action Required to enhance efficiency" (following the Compliance→DMU workflow paragraph)} |
| E-3 | Freeze interest on real debt for a defined validity window from the date the Demand Notice is served (three months is the figure given); if unpaid within the window, recalculate at the payment date and repeat after each payment until settled | Interest / Debt Calculation | attested | {T1, slide "2. Calculate the Real Debt", "Action Required to Improve Efficiency"}. **Independently corroborated** — see T4 below, same expectation, same discovery capability, different session. |
| E-4 | When a payment is about to be entered for a period already covered by a direct payment, or that appears in another non-payment/underpayment case, the cashier should get a pop-up and be asked whether to proceed | Payment / Receipting | attested | {T1, slide "Things that can contribute to Queries", "Required Action to Improve Efficiency"}. Corroborated by T4's "Duplicate Detection & Payment Allocation" item (E-10 below). |
| E-5 | Allow partial record updates per paid month/portion instead of requiring full settlement before any update — Employer case entry | Case Entry (NIMS) | attested | {T2, "Actions to Enhance Operational Efficiency", bullet 1} |
| E-6 | Update the module to handle non-payment cases with breaks in the period — today the Demand Notice reflects only continuous first-to-last-month periods — Employer case entry | Case Entry (NIMS) / Notices | attested | {T2, "Actions to Enhance Operational Efficiency", bullet 2} |
| E-7 | Allow partial record updates per paid month/portion — Self-Employed case entry (mirrors E-5) | Case Entry (NIMS) | attested | {T3, "Recommended Actions to Enhance Operational Efficiency", bullet 1} |
| E-8 | Update the module to handle non-payment cases with breaks in the period — Self-Employed case entry (mirrors E-6) | Case Entry (NIMS) / Notices | attested | {T3, "Recommended Actions to Enhance Operational Efficiency", bullet 2} |
| E-9 | The system should automatically update/clear a non-payment case as payments are posted against it — today a case stays open even after payment | Case Lifecycle | attested | {T4, "1. Debt Management Unit (DMU) – Overview & Workflow"; Decisions Taken #5} |
| E-10 | The system should prompt a duplicate check when an incoming non-payment record arrives for a period that already has one (employers submit records piecemeal, so multiple non-payment records can arrive for the same period) | Case Entry (NIMS) | attested | {T4, "1. DMU – Overview & Workflow"; Decisions Taken #5} |
| E-11 | The Demand Notice must be physically served; the system must let DMU enter the served date, which then drives subsequent reminders | Notices & Escalation | attested | {T4, "3. Notices, Triggers & Escalation"; Decisions Taken #4} |
| E-12 | A Compliance-side notification (distinct from DMU's Demand Notice) should auto-send to the employer on the first working day after the 15th expires, monthly, for the unpaid month | Notices & Escalation | attested | {T4, "3. Notices, Triggers & Escalation"; Decisions Taken #4} |
| E-13 | Monthly e-mail reminders for outstanding sums are acceptable (quarterly only if physical printing is required); DMU could also be reminded on the 1st of each month for outstanding sums | Notices & Escalation | attested | {T4, "3. Notices, Triggers & Escalation"} |
| E-14 | The system should record court hearing dates and inspectors' court-visit reporting between plaint and hearing (both the DMU civil path and the Compliance criminal/non-production path) | Court Action | attested | {T4, "3. Notices, Triggers & Escalation"; Decisions Taken #6} |
| E-15 | The delinquent/indebted-employer listing should be auto-generated for the period (respecting blocked inactivity periods) rather than inspectors manually keying date ranges | Reporting & Monitoring | attested | {T4, "8. Reporting & Automation Requests"; Decisions Taken #12} |
| E-16 | The new environment must allow compliance officers to block inactivity periods so they are excluded from debt computation (and from compliance-certificate assessment) | Debt Computation / Compliance Dependency | attested | {T4, "6. Inactivity Periods & Statutory Declarations"; Decisions Taken #9} |
| E-17 | Standard Compliance Certificate issuance should systematically check debt-management-module status (no outstanding DMU debt) and court-case status — an explicit cross-module dependency between Compliance and Debt Management | Compliance Dependency | attested | {T4, "4. Compliance Certificates – Categories, Documents & Process"; Decisions Taken #7} |
| E-18 | Interest-waiver decisions should follow a structured, system-tracked approval workflow: Compliance Inspector / Recovery Manager / recovery unit recommends → NIS Board (or General Manager in the Board's absence, "pending confirmation") gives final approval → the system (case record) enforces recording the decision with a full audit trail | Waivers & Approval | inferred (source document's own header: "Draft, Partially Confirmed"; the GM-in-absence step is explicitly marked "pending confirmation" in-source) | {T5, "1. Interest Waiver Approval"} |
| E-19 | Provide an arrears dashboard for Compliance Inspectors / NIS Compliance Officers to monitor delinquent employers on an ongoing (operational-monitoring) basis, with the Chief Inspector / Chief Compliance Officer holding final/escalated authority on complex compliance cases | Reporting & Monitoring | inferred (same draft document) | {T5, "5. Arrears Management & Escalation"} |
| E-20 | The grace period and the second-escalation-notice period should be configurable (set by NIS Operations) rather than hard-coded | Notices & Escalation | inferred (same draft document) | {T5, "5. Arrears Management & Escalation"} |

### On the interest-rate gap (task-flagged open item)

**Not closed.** No discovery transcript read for this pass states a numeric interest-rate value.
T4 (MoM_Discovery_Session14) does add a clarifying detail not present in D1–D5: Ms. Bryan (Debt
Recovery Manager) describes the rate as *"the Bank of Guyana-derived rate in effect at the time the
debt is calculated — not the rate of the year in which the default occurred (e.g. a 2024 default
calculated in 2026 uses the 2026 rate). The rate varies over time."* This is a **present-tense
description of current practice** (arguably as-is content) embedded inside an `intent`-mode meeting
minutes document — the mirror image of the six intent sentences the Excavator found embedded in the
as-is decks. No number is given, so the high-stakes gap (BR-9 / gap-ledger item 4) is **not**
resolved by this. Flagging for the human/Arbiter: this specific sentence may warrant a scoped
Excavator re-open of T4 for the "as-is" content it contains (per the mode-is-per-assertion rule),
separate from the intent items (E-9 through E-17) drawn from the same document. Not actioned here —
routing only, per this stage's remit.

### Cluster summary (candidate journeys)

- **Case Entry (NIMS)** — E-1, E-5, E-6, E-7, E-8, E-9, E-10
- **Interest / Debt Calculation** — E-3
- **Payment / Receipting** — E-4
- **Notices & Escalation** — E-6 (shared), E-11, E-12, E-13, E-14, E-20
- **Court Action** — E-14
- **Reporting & Monitoring** — E-2, E-15, E-19
- **Debt Computation / Compliance Dependency** — E-16, E-17
- **Waivers & Approval** — E-18

---

## External signal

Scope: NIS Guyana's own public website (`nis.org.gy`) only — its FAQ and contributions-information
pages. `WebSearch` was used only to locate NIS's own pages/forms; every quoted fact below traces to
an `nis.org.gy` URL, fetched via `WebFetch`. No third-party site (news, blog, forum, aggregator, or
another country's NIS, e.g. `nissvg.org`/`nibtt.net`, which surfaced incidentally in search results
and were **not** used) was ingested. Capture date for all items: **2026-07-09**.

| id | signal (current-system issue) | corroborates (intent id, if any) | {url} | capture date |
|---|---|---|---|---|
| S-1 | NIS's own FAQ states: *"Interest shall be chargeable on all contributions paid after the due date. The interest chargeable may be waived by [the] Scheme if the delay in paying contributions was caused by an error and was not a deliberate act..."* — confirms the waiver-for-error rule publicly, but **states no numeric interest rate**, consistent with the corpus gap. | corroborates BR-9/BR-10 (as-is, `02_certified.md`) and the standing interest-rate gap (gap-ledger item 4) — the rate is unpublished on NIS's own public channel too | `{https://www.nis.org.gy/faq}` | 2026-07-09 |
| S-2 | NIS's own compliance-certificate eligibility text: *"The Employer must have no outstanding Court matters or Non-Payment Statement and/or antecedent"* (mirrored for Self-Employed persons); contributions must be "up-to-date" to receive a certificate. | corroborates E-17 (compliance↔debt-management dependency) and, indirectly, BR-20 (court-action trigger) | `{https://www.nis.org.gy/faq}` | 2026-07-09 |
| S-3 | NIS's own FAQ: a company that takes over a defaulting employer's business "will not be given the Compliance Certificate unless the contribution payments are brought up-to-date" — a successor-liability friction point NIS discloses about itself. | no direct intent-id match; relevant background to BR-24 (pre-entry employer-status verification) and E-17 | `{https://www.nis.org.gy/faq}` | 2026-07-09 |
| S-4 | NIS's own FAQ: an employer paying by cheque "will not be issued with a Compliance Certificate if he/she submits faulty cheques. The Compliance Certificate will only be issued after the cheques are cleared" — a payment-processing/reconciliation-timing friction point in NIS's own words. | no direct intent-id match; relevant background to the Cashier/receipting flow (ACT-18, BR-22/BR-23) | `{https://www.nis.org.gy/faq}` | 2026-07-09 |
| S-5 | NIS's main public contributions-information page (`information_on_contributions`) contains **no mention at all** of arrears, debt, interest penalties, or court action for non-payment, despite covering rates and the insurable-earnings ceiling in detail — an absence-signal: the public-facing contributions page does not surface debt/enforcement information that the FAQ page (separately) does. | no direct intent-id match; standalone transparency observation | `{https://www.nis.org.gy/information_on_contributions}` | 2026-07-09 |

No NIS newsletter/bulletin/press-notice channel distinct from the FAQ and informational pages above
was located within this bounded pass (the Scout briefing likewise found no dedicated modernization
roadmap or notice archive beyond the 47th Anniversary Address, already covered in `00_context.md`
and not re-cited here to avoid duplication).

---

## Note on the out-of-scope OneDrive file

`arrears & demand notice.docx` (personal OneDrive location, `Workshop Transcripts.zip`, a 7-July-2026
call transcript) was **not** opened or searched for during this Listener pass, per the task
instruction and the CLAUDE.md guardrail against reading content outside the classified corpus scope
on this agent's own initiative. Its existence and exact location are already recorded in
`02_gap_ledger.md` item 15 (Excavator finding, Auditor-confirmed) and are not re-investigated here.
Whether to trigger a scoped Librarian re-run to register it remains a human decision, not this
stage's to make.

---

## GATE — AWAITING HUMAN REVIEW

**Counts:**
- **Intent:** 20 expectation items (E-1..E-20) — 15 `attested` (drawn from the six Auditor-confirmed
  embedded intent statements in D1/D3/D4, plus the MoM_Discovery_Session14 transcript naming the
  "Debt Management Unit (DMU)" discovery agenda item), 5 `inferred` (drawn from
  `NIS_Contributions_Approval_Matrix.docx`, a document whose own title flags it "Draft, Partially
  Confirmed," with one internal sub-step explicitly marked "pending confirmation").
- **External signal:** 5 signals (S-1..S-5), all `tier: review`, all sourced exclusively from NIS
  Guyana's own public website (`nis.org.gy` FAQ and contributions-information pages), each with a
  2026-07-09 capture date. No third-party source was used; two same-named foreign-NIS domains
  (`nissvg.org`, `nibtt.net`) surfaced in search results and were deliberately excluded.
- **Interest-rate gap:** **not closed.** No transcript read here states a numeric rate. One new
  clarifying detail was found (T4: rate basis is "Bank of Guyana-derived, at time of calculation, not
  year of default") — flagged above as a possible as-is-content-in-an-intent-document finding for
  the human to route, not resolved or merged by this stage.
- **Out-of-scope OneDrive file:** not opened; existence/location only re-noted from the existing gap
  ledger, per instruction.

**Summary:** This pass reconfirmed the six intent statements the Excavator/Auditor already found
embedded in the as-is debt-management documents (E-1, E-2, E-3, E-5, E-6/E-7, E-8), and added two new
internal sources read directly by the Listener — `MoM_Discovery_Session14_NIS_June12_2026.docx`
(the DMU discovery session named in the task brief, yielding E-9 through E-17, and independent
corroboration of E-3/E-4) and `NIS_Contributions_Approval_Matrix.docx` (a draft approval matrix
yielding E-18 through E-20, tagged `inferred` because the source itself is unconfirmed draft
material). External signal is limited to five items from NIS's own FAQ and contributions pages,
none of which state a numeric interest rate — consistent with, and corroborating, the corpus's own
unresolved gap. No expectation or signal has been merged into the as-is graph or promoted to a
to-be graph; all remain inputs for the Arbiter. STOP for sign-off.
