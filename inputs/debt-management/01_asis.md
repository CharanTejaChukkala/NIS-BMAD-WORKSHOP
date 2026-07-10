# 01 — As-Is Extraction (Excavator) — Debt Management

Capability: **debt-management**. Extracted from every SharePoint source tagged
`capability: debt-management, mode: as-is` in `outputs/00_source_registry.md` — five documents,
all under `NIS - External/Discovery/Debt Management/`. No BRD/Blue Prints/BMAD-output folder was
opened. No file in this pass required OCR (all five are text-native `.docx`/`.pptx`); embedded
screenshot images within the `.docx` files ("Appendix N" placeholders) could not be read by the
`read_resource` extraction and are logged as a gap, not guessed.

## Scope-adequacy check (required before extraction — see report to orchestrator)

Before extracting, a targeted SharePoint search was run for `debt management`, `arrears`, and
`court action employer` across the **whole** corpus (not just the registry's debt-management rows)
to test the Librarian's own flag that this capability's 5-file count likely under-represents it.
Findings are summarized in the "Scope-adequacy findings" section below and reported in full to the
orchestrator. **No file outside the 5 registry-tagged `debt-management`/`as-is` rows was extracted
into the graph below** — cross-capability and BRD-only material is cited only in that section, not
in the nodes/edges.

## Sources used (as-is, debt-management)

| ID | File | Path | Notes |
|---|---|---|---|
| D1 | Debt Management Overview.pptx | `NIS - External/Discovery/Debt Management/Debt Management Overview.pptx` | Presentation by the Debt Recovery Manager (Ms Louise Bryan), dated 19 June 2026. Full deck read. Locators below cite the slide's own heading text (the extraction tool did not return slide numbers). |
| D2 | Entering Emp. Agreement Cases in Module.docx | `NIS - External/Discovery/Debt Management/Entering Emp. Agreement Cases in Module.docx` | Step-by-step NIMS data-entry procedure for employer installment-agreement cases. Full text read; referenced "Appendix 29–35" screenshots not extracted (gap). |
| D3 | ENTERING EMPLOYER CASES INTO THE DEBT MANAGEMENT MODULE.docx | `NIS - External/Discovery/Debt Management/ENTERING EMPLOYER CASES INTO THE DEBT MANAGEMENT MODULE.docx` | Step-by-step NIMS procedure for entering an employer non-payment/underpayment case. Full text read; "Appendix 1–14" screenshots not extracted (gap). |
| D4 | ENTERING SELF-EMPLOYED CASES.docx | `NIS - External/Discovery/Debt Management/ENTERING SELF-EMPLOYED CASES.docx` (document's own internal title: "ENTERING SELF-EMPLOYED CASES INTO THE DEBT MANAGEMENT MODULE") | Same procedure as D3, for self-employed cases. Full text read; "Appendix 14–28" screenshots not extracted (gap). |
| D5 | Steps for Court Action.docx | `NIS - External/Discovery/Debt Management/Steps for Court Action.docx` | Seven-stage legal-recovery procedure (pre-filing investigation through enforcement of judgment). Full text read; no appendices/images in this file. |

All five files were confirmed byte-identical to their mirror copies under
`BMAD-NIS-Repo/Client Documents/Debt Management/*` (the corpus-wide duplicate flagged by the
Librarian); per the Librarian's Human Gate Decision #2, the `NIS - External/Discovery/*` copies
above are cited as canonical.

## Scope-adequacy findings (for the orchestrator, not part of the as-is graph)

A corpus-wide search surfaced substantial debt/arrears content **outside** the 5 tagged files.
None of it was extracted into the graph below; it is reported here so the human can judge whether
this capability's 5-file scope is adequate before the Auditor runs.

1. **The richest debt-computation source is locked inside an excluded BRD folder — correctly
   excluded, not a misclassification, but the real reason this capability looks "thin."**
   `NIS_Compliance_Appeals_BRD_v1.0/v1.1/v1.2(+ "Reviewed with comments")` — filed under
   `08 - Project Management/BRD/BRD Client Copy/Complaince, Appeals and Debt Management/` and
   mirrored under `NIS - External/Blue Prints Documents for NIS Review/BRDs/` and
   `02 - Analysis and Design/Phase-1 Discovery Blueprint Docs/BP_BRDs/` — contains an entire
   section (search snippet: *"Debt Management Unit – Debt Computation & Recovery … 7.5.1 Debt
   Computation … 7.5.2 …"*) with debt interest-formula, notice-trigger, and escalation detail. This
   is correctly out of scope under the corpus-wide BRD guardrail (never opened, not cited here) —
   but it means the *as-is* corpus for debt-management, as tagged, documents only how staff key
   cases into the legacy module (D2–D4) and the recovery/legal steps (D1, D5), not a from-scratch
   computation spec. D1 (Debt Management Overview.pptx) does independently supply the interest
   formula and legal citations (see BR-13/BR-14 below), so the core rule is not missing — but the
   human should know the BRD is where a fuller "debt computation & recovery rules" writeup exists,
   should this graph later need cross-checking against it (never by opening the BRD directly).

2. **Arrears/debt content in `contributions`-tagged, `intent`-mode material — correctly classified,
   not a misclassification, but relevant to this capability's Listener stage.**
   `02 - Analysis and Design/Functional Analysis/Contribution/NIS_Contributions_Approval_Matrix.docx`
   (registry: `capability: contributions, mode: intent`) contains an "Arrears Management &
   Escalation" approval-matrix section (search snippet: *"arrears dashboard (delinquent
   employers) Compliance Inspector / NIS Compliance Officers"*). This is TO-BE/approval-workflow
   content, correctly tagged `intent`/`contributions`, not `as-is`/`debt-management` — not
   extracted here, but flagged as a candidate input for this capability's future Listener pass.

3. **A meeting transcript already names the Debt Management Unit's discovery scope —
   correctly classified as cross-cutting/intent.**
   `NIS - External/Discovery/Meeting Minutes/MoM/MoM_Discovery_Session14_NIS_June12_2026.docx`
   (registry: `cross-cutting, intent`) opens with *"Discovery Session 14 … Agenda 1. Debt
   Management Unit (DMU) – discovery: debt computation, interest, notices, escalation"* and later
   *"DMU computes the amounts owed"*. Correctly out of as-is scope; flagged for the Listener.

4. **A shared cross-cutting reference table contains a debt-relevant code, correctly classified.**
   `tb_remarks.TXT` (appears identically in `10 - Client Documents/June 29 2026/`, `NIS -
   External/Discovery/Reference Files/Updated/`, and the disregarded `Reference Files/Old -
   Disregard/`; registry: `cross-cutting, as-is, data-model`) includes an `ARREARS PAYMENT` remark
   code among generic legacy transaction-remark codes. This is a shared, cross-capability lookup
   table correctly classified `cross-cutting`, not `debt-management` — not extracted here; flagged
   for the Weaver's eventual cross-capability entity reconciliation.

5. **A genuinely new, un-registered source outside the classified corpus tree — recommend a
   scoped Librarian re-run, not a silent pull.** A file named `arrears & demand notice.docx` (inside
   `Workshop Transcripts.zip`) was found in a **personal OneDrive location**
   (`ksquaregroup-my.sharepoint.com/personal/manasa_masanam_.../Microsoft Teams Chat Files/` and a
   second copy under `.../manaskanth_jammula_.../`), **not** under the `NIS Guyana` SharePoint site
   root (`ksquaregroup.sharepoint.com/sites/ValueStreamManagement/...`) that the Librarian actually
   walked. Its own snippet is a July 7, 2026 call transcript: *"Call with Charan and 6
   others‑20260707_142451‑Meeting Recording … check on every month on the [arrears]…"* — dated
   **after** the Librarian's 2026‑07‑08 classification pass, on debt/arrears specifically. This was
   **not opened or extracted** (out of the classified corpus, and its own filename suggests
   transcript/`intent` content in any case, not as-is) — but its existence and topic are reported
   because it is new discovery input on exactly this capability that the Librarian never saw. **This
   is the one finding that should trigger a scoped Librarian re-run** (per the CLAUDE.md gap-closure
   loop) before this capability's slice is considered fully scoped, rather than assuming the
   5-file `NIS - External/Discovery/Debt Management/` folder is the complete as-is picture.

**Net assessment:** the 5 files actually tagged `debt-management`/`as-is` are genuine, internally
consistent, high-confidence operational process documents (how DMU staff use the legacy NIMS Debt
Management module, and how court action proceeds) — they are not a misclassification artifact.
The capability nonetheless *is* under-represented relative to the full debt/arrears domain, for
three distinct, already-understood reasons: (a) the deepest computation/escalation spec sits in an
excluded BRD (by design, not fixable without a human decision to reopen that guardrail); (b) some
arrears content is intent-mode material properly sitting under `contributions`; and (c) at least one
brand-new, unregistered source on this exact topic exists outside the classified tree. None of (a)–(c)
were pulled into the graph below.

## Nodes

### Systems

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| SYS-1 | System | NIMS | National Insurance Management System — legacy mainframe/4GL system; Master Menu option 14 = Debt Management Menu; option 1 = Enquiry Menu | as-is | attested | {D1, "Some Important Screens on NIMS"}; {D2, step 1}; {D3, "BEFORE ENTERING THE CASE INTO THE MODULE", step 7}; {D4, step 7 (implicit, "master menu")} |

### Actors

| id | type | name | mode | attested? | citation |
|---|---|---|---|---|---|
| ACT-1 | Actor | Debt Recovery Manager | as-is | attested | {D1, title slide "Presented by: Debt Recovery Manager – Ms Louise Bryan"} |
| ACT-2 | Actor | Debt Analyst | as-is | attested | {D1, slide "4 Debt recovery mechanisms…", item on defaulter visits}; {D5, step 1.b} |
| ACT-3 | Actor | Senior Debt Analyst | as-is | attested | {D5, step 1.a} |
| ACT-4 | Actor | Compliance Department | as-is | attested | {D1, slide "Responsibility of the Debt Management Department — Workflow from the Compliance Department to the Debt Management Department"} |
| ACT-5 | Actor | Debt Management Department / Debt Management Unit (DMU) | as-is | attested | {D1, slide "Responsibility of the Debt Management Department"} |
| ACT-6 | Actor | Inspector(s) | as-is | attested | {D1, slide "1. Establishing Debt Owed…"}; {D3, "BEFORE ENTERING…", step 3 "Inspector's Memo"} |
| ACT-7 | Actor | Agreement Committee | as-is | attested | {D1, slide "F. Enter into an Agreement to pay by Installments"} |
| ACT-8 | Actor | Finance Controller | as-is | attested | {D1, slide "#2 Cont. CALCULATION OF INTEREST ON LATE PAID CONTRIBUTION"} |
| ACT-9 | Actor | Chairman, National Insurance Board | as-is | attested | {D1, slide "#2 Cont. CALCULATION OF INTEREST ON LATE PAID CONTRIBUTION"} |
| ACT-10 | Actor | Subcommittee (interest-waiver review, ≤ $250,000) | as-is | attested | {D1, slide "#2 Cont. CALCULATION OF INTEREST ON LATE PAID CONTRIBUTION"} |
| ACT-11 | Actor | General Manager | as-is | attested | {D1, slide "#2 Cont…", "…paid… to the General Manager, on the appropriate form…"}; {D5, step 2 "submitted through the General Manager"} |
| ACT-12 | Actor | Legal Advisor | as-is | attested | {D5, step 2 "following the Legal Advisor's precedent"} |
| ACT-13 | Actor | Clerk of Court | as-is | attested | {D5, step 2 "the Clerk of Court records the case and assigns it to a magistrate"} |
| ACT-14 | Actor | Magistrate | as-is | attested | {D5, step 4, step 5} |
| ACT-15 | Actor | Court Bailiff | as-is | attested | {D5, step 3, step 7} |
| ACT-16 | Actor | Employer | as-is | attested | {D1, slide "3. To monitor…"}; {D3, throughout} |
| ACT-17 | Actor | Self-Employed Person | as-is | attested | {D1, slide "3. To monitor…"}; {D4, throughout} |
| ACT-18 | Actor | Cashier | as-is | attested | {D1, slide "Receipts used"}; {D3, "Actions to Enhance Operational Efficiency", bullet 1} |
| ACT-19 | Actor | Defaulter / Defendant | as-is | attested | {D5, throughout, e.g. step 1.b "Debt Analyst visits the Defaulter"; step 3 "identify the Defendant"} |
| ACT-20 | Actor | Police | as-is | attested | {D5, step 7 "Plaintiff, Court Bailiff, and Police coordinate the seizure"} |

### Processes

| id | type | name | mode | attested? | citation |
|---|---|---|---|---|---|
| PROC-1 | Process | Debt establishment & interest-accrual handoff (Compliance → DMU) | as-is | attested | {D1, slide "Responsibility of the Debt Management Department" (workflow paragraph)} |
| PROC-2 | Process | Presumptive Debt Report generation & Inspector investigation | as-is | attested | {D1, slide "1. Establishing Debt Owed by Employers and Self-Employed Individuals"} |
| PROC-3 | Process | Real Debt calculation (contribution + interest) | as-is | attested | {D1, slide "2. Calculate the Real Debt (Contribution and Interest)"} |
| PROC-4 | Process | Debt monitoring & categorization/reporting | as-is | attested | {D1, slide "3. To monitor… and report on the Debt Management processes"} |
| PROC-5 | Process | Debt recovery escalation sequence (Demand Notice → Reminder → Final Demand → defaulter visit → compliance campaign) | as-is | attested | {D1, slide "4 Debt recovery mechanisms"} |
| PROC-6 | Process | Installment Agreement negotiation & approval (Agreement Committee) | as-is | attested | {D1, slide "F. Enter into an Agreement to pay by Installments"} |
| PROC-7 | Process | Court Action process (pre-filing investigation → judgment → enforcement) | as-is | attested | {D1, slide "C. Court Cases Filed"}; {D5, sections 1–7 in full} |
| PROC-8 | Process | Enter Employer non-payment/underpayment case into NIMS Debt Management Module | as-is | attested | {D3, "BEFORE ENTERING THE CASE…" steps 1–8, and "ENTERING EMPLOYER CASES…" steps 1–21} |
| PROC-9 | Process | Enter Self-Employed non-payment/underpayment case into NIMS Debt Management Module | as-is | attested | {D4, "BEFORE ENTERING THE CASE…" steps 1–7, and "ENTERING SELF-EMPLOYED CASES…" steps 1–20} |
| PROC-10 | Process | Enter Employer installment Agreement case into NIMS Debt Management Module | as-is | attested | {D2, steps 1–23} |
| PROC-11 | Process | Approve debt / agreement case in NIMS (verify arrears, mark Approved, print Demand Notice) | as-is | attested | {D2, "APPROVING AGREEMENT CASES", steps 1–3}; {D3, "APPROVING DEBT CASES", steps 1–5}; {D4, "APPROVING DEBT CASES", steps 1–4} |

### Regulations

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| REG-1 | Regulation | Cap. 36:01 | National Insurance and Social Security Act, Chapter 36:01, Laws of Guyana | as-is | attested | {D1, slide "#2 Cont. CALCULATION OF INTEREST ON LATE PAID CONTRIBUTION", "A contribution payable under the National Insurance and Social Security Act, Chapter 36:01…"} |
| REG-2 | Regulation | Cap. 36:01, Collection of Contributions Regulations, Reg. 19 | Payment-due-date rule for contributions | as-is | attested | {D1, slide "#2 Cont…", quoted regulation text} |
| REG-3 | Regulation | Cap. 36:01, s.41(1) | Interest on sums due to the Fund | as-is | attested | {D1, slide "#2 Cont…", quoted section text} |
| REG-4 | Regulation | Cap. 36:01, s.44(4) | Board's discretion to waive/redetermine interest | as-is | attested | {D1, slide "#2 Cont…", quoted section text} |

### DataEntities — case records, generated documents, NIMS screens

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| DE-1 | DataEntity | NPGLE + seq. | Employer Non-Payment/Underpayment case number | as-is | attested | {D3, step 12 "NP number is generated (NPGLE.........)"} |
| DE-2 | DataEntity | NPGLS + seq. | Self-Employed Non-Payment/Underpayment case number | as-is | attested | {D4, step 12 "NP number is generated (NPGLS.....)"} |
| DE-3 | DataEntity | AGLE + seq. | Employer Debt Agreement number | as-is | attested | {D2, step 17 "Agreement number is generated (AGLE.........)"} |
| DE-4 | DataEntity | — (no code given in source) | Demand Notice | as-is | attested | {D1, slide "4 Debt recovery mechanisms", item A}; {D3, "APPROVING DEBT CASES", step 4 "print the Demand Notice"}; {D4, "APPROVING DEBT CASES", step 4} |
| DE-5 | DataEntity | — (no code given in source) | Reminder Notice | as-is | attested | {D1, slide "4 Debt recovery mechanisms", item B} |
| DE-6 | DataEntity | — (no code given in source) | Final Demand Notice | as-is | attested | {D1, slide "4 Debt recovery mechanisms", item C}; {D5, step 1.a-b} |
| DE-7 | DataEntity | — (no code given in source) | Promissory Note (installment agreement document) | as-is | attested | {D1, slide "C. Court Cases Filed", "not submitted a Promissory Note"}; {D2, step 10 "This can be found in the Promissory Note Document"} |
| DE-8 | DataEntity | — (no code given in source) | Inspector's Memo | as-is | attested | {D3, "BEFORE ENTERING…", step 3; "ENTERING EMPLOYER CASES…" step 7}; {D4, "BEFORE ENTERING…", step 3} |
| DE-9 | DataEntity | — (no code given in source) | Plaint (court filing) | as-is | attested | {D5, step 2, in full} |
| DE-10 | DataEntity | — (no code given in source) | Summons | as-is | attested | {D5, step 3} |
| DE-11 | DataEntity | — (no code given in source) | Writ of Execution | as-is | attested | {D5, step 7} |
| DE-12 | DataEntity | — (no code given in source) | Without Prejudice Receipt | as-is | attested | {D1, slide "Receipts used"} |
| DE-13 | DataEntity | — (no code given in source) | Presumptive Debt Report | as-is | attested | {D1, slide "1. Establishing Debt Owed…"} |
| DE-14 | DataEntity | EQ_1031 | NIMS Enquiry screen 31 — Registration / Business Address (Employer & Self-Employed) | as-is | attested | {D1, slide "Some Important Screens on NIMS" (A, B, C sections)}; {D3, step 4 "Screen (EQ_2031)" [sic, see gap ledger]}; {D4, step 4 "print the screen (EQ_1031)"} |
| DE-15 | DataEntity | EQ_1036 / IP_1036 | NIMS screen 36 — Self-Employed Assessed Income / Business Address | as-is | attested | {D1, slide "Some Important Screens on NIMS", item C}; {D4, step 5 "screen (EQ_1036)"} |
| DE-16 | DataEntity | EQ_2036 | NIMS screen 36 — Notes (Employer) | as-is | attested | {D1, slide "Some Important Screens on NIMS", items A & B} |
| DE-17 | DataEntity | EQ_1035 | NIMS screen 35 — Notes (Self-Employed) | as-is | attested | {D1, slide "Some Important Screens on NIMS", item C} |
| DE-18 | DataEntity | CN_4700 | NIMS screen — Non/Under Payments Agreements (Maintain Debt Agreements) | as-is | attested | {D2, step 4 "the Non / Under Payments Agreements screen will pop up (CN_4700)"} |
| DE-19 | DataEntity | CN_4327A | NIMS screen — Arrears (contribution due / months late / interest due, auto-calculated) | as-is | attested | {D3, step 14 "(CN_4327A)"} |
| DE-20 | DataEntity | CN_4327B | NIMS screen — Documents (document code, copy count, original/copy flag) | as-is | attested | {D3, step 16 "(CN_4327B)"} |
| DE-21 | DataEntity | CN_7327 | NIMS screen — Debt Maintenance Non/Under Payment Screen | as-is | attested | {D3, step 20 "(CN_7327)"}; {D4, step 19 "(CN_7327)"} |
| DE-22 | DataEntity | EQ_1046 / EQ_1051 | NIMS screens — verify no existing payment for period (Self-Employed) | as-is | attested | {D4, "BEFORE ENTERING…", step 6} |

### BusinessRules

| id | type | name | mode | attested? | citation |
|---|---|---|---|---|---|
| BR-1 | BusinessRule | Contributions are due on or before the 15th of the month following the contribution month; unpaid after that date is late | as-is | attested | {D1, slide "Responsibility…" workflow para}; {REG-2 quoted text, same slide} |
| BR-2 | BusinessRule | Interest accrues monthly on outstanding amounts from the 16th; if the 16th falls on a holiday/weekend, accrual begins the next working day | as-is | attested | {D1, slide "Responsibility…" workflow para} |
| BR-3 | BusinessRule | "Current year" contribution-collection period = December of the previous year through November of the current year, administered by Compliance; DMU manages debts predating that window (and any impounded current-year schedules) | as-is | attested | {D1, slide "Responsibility…" workflow para} |
| BR-4 | BusinessRule | Presumptive Debt Report is prepared by DMU and sent to Compliance for Inspector review/investigation before a debt case is established | as-is | attested | {D1, slide "1. Establishing Debt Owed…"} |
| BR-5 | BusinessRule | Monthly interest is calculated on the outstanding period from Inspector investigative reports and impounded wage records; "real debt" = total contributions + interest owed | as-is | attested | {D1, slide "2. Calculate the Real Debt…"} |
| BR-6 | BusinessRule | Once DMU determines the real debt amount, interest is frozen at that point; the defaulter pays only the established sum regardless of how long repayment takes | as-is | attested | {D1, slide "2. Calculate the Real Debt…"} |
| BR-7 | BusinessRule | Total real debt for an office = sum of all individual real debts at that office | as-is | attested | {D1, slide "2. Calculate the Real Debt…"} |
| BR-8 | BusinessRule | Interest formula: Interest = Contribution × Interest Rate × Number of months late | as-is | attested | {D1, slide "#2 Cont. CALCULATION OF INTEREST ON LATE PAID CONTRIBUTION"} |
| BR-9 | BusinessRule | Statutory interest rate = the rate charged by commercial banks on overdrafts (or such other rate/date as prescribed), per Cap. 36:01 s.41(1); the Finance Controller supplies the applicable rate figure as needed (exact current rate value not stated in source — see gap ledger) | as-is | attested | {D1, slide "#2 Cont…"; REG-3} |
| BR-10 | BusinessRule | The Board may waive chargeable interest, or set/redetermine the rate, if the delay in paying contributions was caused by error and was not a deliberate act by the employer (Cap. 36:01 s.44(4)) | as-is | attested | {D1, slide "#2 Cont…"; REG-4} |
| BR-11 | BusinessRule | Interest-waiver requests are addressed to the Chairman of the National Insurance Board; if the amount is $250,000.00 or less, a subcommittee reviews and decides | as-is | attested | {D1, slide "#2 Cont…"} |
| BR-12 | BusinessRule | Debt is monitored/categorized along: Contribution & Interest; Employer vs Self-Employed; single vs multiple debt cases per defaulter; large vs small; current vs prior years; underpayment vs non-payment; government vs private employer; over-60 self-employed defaulters; defunct employers; untraceable ("cannot be located") defaulters | as-is | attested | {D1, slide "3. To monitor…"} |
| BR-13 | BusinessRule | Definitions: "Underpayment" = contributions paid at an incorrect (lower) amount; "Non-payment" = no contributions paid to NIS for certain weeks/months actually worked | as-is | attested | {D1, slide "3. To monitor…"} |
| BR-14 | BusinessRule | Debt recovery escalation order: (A) Demand Notice issued → (B) Reminder Notice served → (C) Final Demand Notice issued (states legal action may follow if unpaid) → Debt Analyst visits defaulter → (E) Compliance campaigns (group visits targeting defaulter categories/areas) | as-is | attested | {D1, slide "4 Debt recovery mechanisms"} |
| BR-15 | BusinessRule | Employer/self-employed contribution rates referenced by DMU for debt calculation: employer scheme total 14% (5.6% employee / 8.4% employer); self-employed 12.5% of actual wages, subject to a ceiling | as-is | attested | {D1, slide "Things that can contribute to Queries"} |
| BR-16 | BusinessRule | Insurable earnings ceiling, effective 1 January 2020: monthly from $256,800 to $280,000; weekly from $59,262 to $64,615; source states these rates "remain in effect as of June 2026" | as-is | attested | {D1, slide "Things that can contribute to Queries"} |
| BR-17 | BusinessRule | Agreement Committee determines whether a debt period is classified "inactive," drawing on Debt Recovery Manager input, Inspector reports, debtor-supplied evidence, or NIS records | as-is | attested | {D1, slide "F. Enter into an Agreement to pay by Installments"} |
| BR-18 | BusinessRule | Agreement Committee offers the debtor two repayment options: (1) full payment of outstanding debt, or (2) repayment by installments; terms (method, timeline) are negotiated | as-is | attested | {D1, slide "F. Enter into an Agreement…"} |
| BR-19 | BusinessRule | Employers/self-employed persons who do not settle through full payment or an installment agreement face legal action | as-is | attested | {D1, slide "F. Enter into an Agreement…"} |
| BR-20 | BusinessRule | Court action is triggered when: contributions remain unpaid for periods with seized (impounded) wage records; no Promissory Note was submitted for installment payments; or the debtor has not complied with an existing payment agreement | as-is | attested | {D1, slide "C. Court Cases Filed"} |
| BR-21 | BusinessRule | Court action prevents a debtor from using current-period payments to offset previously established debt | as-is | attested | {D1, slide "C. Court Cases Filed"} |
| BR-22 | BusinessRule | Direct-payment receipts (Printed NIMS receipt) are used for direct payments; a "Without Prejudice Receipt" is used for payments against Non/Under-payment cases | as-is | attested | {D1, slide "Receipts used"} |
| BR-23 | BusinessRule | Payments for a non-payment case already entered in the Module are immediately assigned to the employer's/self-employed person's record; payments for a case not yet entered are recorded as "other payment" against the owed period until the case is entered, the debt paid off, and the case closed | as-is | attested | {D1, slide "Receipts used"} |
| BR-24 | BusinessRule | Before entering a new debt case, staff must verify the employer's/self-employed person's registration number and address against the Inspector's Memo/schedules, confirm the employer status is Active, and confirm no payment already exists for the period being processed | as-is | attested | {D3, "BEFORE ENTERING THE CASE…", steps 1–6}; {D4, "BEFORE ENTERING THE CASE…", steps 1–6} |
| BR-25 | BusinessRule | New debt cases are entered by switching NIMS mode from F (Find) to E (Enter); the case-type category code "NP" is used for non-payment; received date must match the Inspector's Memo debt-management stamp; process date should equal received date | as-is | attested | {D3, "ENTERING EMPLOYER CASES…", steps 1–9}; {D4, "ENTERING SELF-EMPLOYED CASES…", steps 1–9} |
| BR-26 | BusinessRule | Arrears-screen figures (contribution due, months late, interest due) are auto-calculated by NIMS once year/month/insurable-earnings are entered | as-is | attested | {D3, step 14}; {D4, step 13} |
| BR-27 | BusinessRule | Approving a debt or agreement case requires comparing the arrears-screen figures against source schedules, then entering "A" (Approve) and "US" (Update-Stay) to save; the Demand Notice is then printed from the module | as-is | attested | {D2, "APPROVING AGREEMENT CASES"}; {D3, "APPROVING DEBT CASES"}; {D4, "APPROVING DEBT CASES"} |
| BR-28 | BusinessRule | Entering an installment-agreement case requires the debt period, agreement amount (from the Promissory Note), installment period (first/last installment dates), installment amount, and any adjustment amount already paid under the agreement; an agreement's status is Active or Closed | as-is | attested | {D2, steps 9–15} |
| BR-29 | BusinessRule | The Non/Under-Payment number tied to an agreement case records: initial sum owed, initial payment (applicable only to underpayments, where arrears were partly paid), and total owed (= initial owed − initial payment) | as-is | attested | {D2, step 19} |
| BR-30 | BusinessRule | Pre-filing investigation must establish sufficient legal standing/evidence before court action proceeds; a Senior Debt Analyst supervises preparation of the Final Demand Notice and Reminder Letter; a Debt Analyst serves both in person, requests business-registration proof plus receipts/payment schedules for reconciliation, and encourages payment or an installment agreement before litigation | as-is | attested | {D5, step 1.a–b} |
| BR-31 | BusinessRule | NIS, as Plaintiff, drafts and files a Plaint (without oath, following Legal Advisor precedent, submitted through the General Manager) with the relevant Magistrate's Court and pays the filing fee; the Plaint states the debtor's category (Employer/Self-Employed), total owed, relevant period, and contributions/interest due | as-is | attested | {D5, step 2} |
| BR-32 | BusinessRule | The Plaint and Summons must be served per legal requirements; a Debt Analyst accompanies the Court Bailiff to identify the Defendant; improper or non-service may invalidate proceedings or cause delays | as-is | attested | {D5, step 3} |
| BR-33 | BusinessRule | If, after service, the Defendant settles the debt before the hearing and does not attend, the Plaintiff notifies the Court and withdraws the case; if the Defendant neither settles nor attends after proper service, the matter may proceed in the Defendant's absence | as-is | attested | {D5, step 4} |
| BR-34 | BusinessRule | If no settlement is reached, the case proceeds to trial before the Magistrate, who issues judgment after hearing both sides; either party may appeal to the Full Court of the High Court | as-is | attested | {D5, step 5–6} |
| BR-35 | BusinessRule | If the Defendant does not voluntarily pay after judgment, the Plaintiff may file for a Writ of Execution to seize the Defendant's property up to the value of the debt (excluding tools/implements of trade), coordinated peacefully among Plaintiff, Court Bailiff, and Police; if the Defendant pays after levy proceedings begin, they must also cover the associated costs | as-is | attested | {D5, step 7} |

## Edges

| from | relation | to | mode | attested? | citation |
|---|---|---|---|---|---|
| ACT-4 (Compliance Dept) | hands_off_debt_to | ACT-5 (DMU) | as-is | attested | {D1, slide "Responsibility…" workflow para} |
| PROC-1 | governed_by | BR-1 | as-is | attested | {D1, slide "Responsibility…"} |
| PROC-1 | governed_by | BR-2 | as-is | attested | {D1, slide "Responsibility…"} |
| PROC-1 | governed_by | BR-3 | as-is | attested | {D1, slide "Responsibility…"} |
| ACT-6 (Inspector) | performs | PROC-2 | as-is | attested | {D1, slide "1. Establishing Debt Owed…"} |
| PROC-2 | produces | DE-13 (Presumptive Debt Report) | as-is | attested | {D1, slide "1. Establishing Debt Owed…"} |
| ACT-5 (DMU) | performs | PROC-3 | as-is | attested | {D1, slide "2. Calculate the Real Debt…"} |
| PROC-3 | governed_by | BR-5 | as-is | attested | {D1, slide "2. Calculate the Real Debt…"} |
| PROC-3 | governed_by | BR-6 | as-is | attested | {D1, slide "2. Calculate the Real Debt…"} |
| PROC-3 | governed_by | BR-7 | as-is | attested | {D1, slide "2. Calculate the Real Debt…"} |
| BR-8 | governed_by | REG-1 | as-is | attested | {D1, slide "#2 Cont…"} |
| BR-9 | cites | REG-2 | as-is | attested | {D1, slide "#2 Cont…"} |
| BR-9 | cites | REG-3 | as-is | attested | {D1, slide "#2 Cont…"} |
| BR-10 | cites | REG-4 | as-is | attested | {D1, slide "#2 Cont…"} |
| ACT-8 (Finance Controller) | supplies_rate_to | PROC-3 | as-is | attested | {D1, slide "#2 Cont…"} |
| ACT-19 (Defaulter) | requests | ACT-9 (Chairman) | as-is | attested | {D1, slide "#2 Cont…"} (interest waiver request) |
| ACT-9 (Chairman) | delegates_to | ACT-10 (Subcommittee) | as-is | attested | {D1, slide "#2 Cont…", "if the waiver amount is $250,000.00 or less"} |
| ACT-5 (DMU) | performs | PROC-4 | as-is | attested | {D1, slide "3. To monitor…"} |
| PROC-4 | governed_by | BR-12 | as-is | attested | {D1, slide "3. To monitor…"} |
| PROC-4 | governed_by | BR-13 | as-is | attested | {D1, slide "3. To monitor…"} |
| ACT-5 (DMU) | performs | PROC-5 | as-is | attested | {D1, slide "4 Debt recovery mechanisms"} |
| PROC-5 | produces | DE-4 (Demand Notice) | as-is | attested | {D1, slide "4 Debt recovery mechanisms", item A} |
| PROC-5 | produces | DE-5 (Reminder Notice) | as-is | attested | {D1, slide "4 Debt recovery mechanisms", item B} |
| PROC-5 | produces | DE-6 (Final Demand Notice) | as-is | attested | {D1, slide "4 Debt recovery mechanisms", item C} |
| PROC-5 | escalates_to | PROC-6 | as-is | attested | {D1, slide "F. Enter into an Agreement…"} |
| PROC-5 | escalates_to | PROC-7 | as-is | attested | {D1, slide "C. Court Cases Filed"} |
| ACT-7 (Agreement Committee) | performs | PROC-6 | as-is | attested | {D1, slide "F. Enter into an Agreement…"} |
| PROC-6 | governed_by | BR-17 | as-is | attested | {D1, slide "F. Enter into an Agreement…"} |
| PROC-6 | governed_by | BR-18 | as-is | attested | {D1, slide "F. Enter into an Agreement…"} |
| PROC-6 | escalates_to | PROC-7 | as-is | attested | {D1, slide "F. Enter into an Agreement…", "can face legal action"} |
| PROC-7 | governed_by | BR-20 | as-is | attested | {D1, slide "C. Court Cases Filed"} |
| PROC-7 | governed_by | BR-21 | as-is | attested | {D1, slide "C. Court Cases Filed"} |
| ACT-3 (Senior Debt Analyst) | performs | PROC-7 | as-is | attested | {D5, step 1.a} |
| ACT-2 (Debt Analyst) | performs | PROC-7 | as-is | attested | {D5, step 1.b, 3, 7} |
| PROC-7 | produces | DE-9 (Plaint) | as-is | attested | {D5, step 2} |
| PROC-7 | produces | DE-10 (Summons) | as-is | attested | {D5, step 3} |
| PROC-7 | produces | DE-11 (Writ of Execution) | as-is | attested | {D5, step 7} |
| ACT-13 (Clerk of Court) | assigns_case_to | ACT-14 (Magistrate) | as-is | attested | {D5, step 2} |
| ACT-15 (Court Bailiff) | serves_with | ACT-2 (Debt Analyst) | as-is | attested | {D5, step 3} |
| ACT-14 (Magistrate) | issues | judgment (see PROC-7) | as-is | attested | {D5, step 5} |
| ACT-15 (Court Bailiff) | coordinates_with | ACT-20 (Police) | as-is | attested | {D5, step 7} |
| ACT-16 (Employer) | is_subject_of | PROC-8 | as-is | attested | {D3, throughout} |
| ACT-17 (Self-Employed Person) | is_subject_of | PROC-9 | as-is | attested | {D4, throughout} |
| PROC-8 | uses | SYS-1 (NIMS) | as-is | attested | {D3, "BEFORE ENTERING…", step 7} |
| PROC-9 | uses | SYS-1 (NIMS) | as-is | attested | {D4, step 7 context} |
| PROC-10 | uses | SYS-1 (NIMS) | as-is | attested | {D2, step 1} |
| PROC-8 | governed_by | BR-24 | as-is | attested | {D3, "BEFORE ENTERING…"} |
| PROC-9 | governed_by | BR-24 | as-is | attested | {D4, "BEFORE ENTERING…"} |
| PROC-8 | governed_by | BR-25 | as-is | attested | {D3, "ENTERING EMPLOYER CASES…"} |
| PROC-9 | governed_by | BR-25 | as-is | attested | {D4, "ENTERING SELF-EMPLOYED CASES…"} |
| PROC-8 | produces | DE-1 (NPGLE case number) | as-is | attested | {D3, step 12} |
| PROC-9 | produces | DE-2 (NPGLS case number) | as-is | attested | {D4, step 12} |
| PROC-10 | produces | DE-3 (AGLE agreement number) | as-is | attested | {D2, step 17} |
| PROC-10 | governed_by | BR-28 | as-is | attested | {D2, steps 9–15} |
| PROC-10 | governed_by | BR-29 | as-is | attested | {D2, step 19} |
| PROC-10 | references | DE-7 (Promissory Note) | as-is | attested | {D2, steps 10–11} |
| PROC-8 | references | DE-8 (Inspector's Memo) | as-is | attested | {D3, "BEFORE ENTERING…", step 3} |
| PROC-9 | references | DE-8 (Inspector's Memo) | as-is | attested | {D4, "BEFORE ENTERING…", step 3} |
| PROC-8 | precedes | PROC-11 | as-is | attested | {D3, "APPROVING DEBT CASES"} |
| PROC-9 | precedes | PROC-11 | as-is | attested | {D4, "APPROVING DEBT CASES"} |
| PROC-10 | precedes | PROC-11 | as-is | attested | {D2, "APPROVING AGREEMENT CASES"} |
| PROC-11 | governed_by | BR-27 | as-is | attested | {D2, D3, D4, "APPROVING…"} |
| PROC-11 | produces | DE-4 (Demand Notice) | as-is | attested | {D3, "APPROVING DEBT CASES", step 4}; {D4, step 4} |
| ACT-18 (Cashier) | performs | (direct-payment receipting, BR-22/BR-23) | as-is | attested | {D1, slide "Receipts used"} |
| PROC-8 | uses_screen | DE-14 (EQ_1031) | as-is | attested | {D3, step 4} |
| PROC-8 | uses_screen | DE-19 (CN_4327A) | as-is | attested | {D3, step 14} |
| PROC-8 | uses_screen | DE-20 (CN_4327B) | as-is | attested | {D3, step 16} |
| PROC-8 | uses_screen | DE-21 (CN_7327) | as-is | attested | {D3, step 20} |
| PROC-9 | uses_screen | DE-14 (EQ_1031) | as-is | attested | {D4, step 4} |
| PROC-9 | uses_screen | DE-15 (EQ_1036/IP_1036) | as-is | attested | {D4, step 5} |
| PROC-9 | uses_screen | DE-22 (EQ_1046/EQ_1051) | as-is | attested | {D4, "BEFORE ENTERING…", step 6} |
| PROC-9 | uses_screen | DE-21 (CN_7327) | as-is | attested | {D4, step 19} |
| PROC-10 | uses_screen | DE-18 (CN_4700) | as-is | attested | {D2, step 4} |

## Contradiction/consistency flags for the Auditor

- **BR-6 (as-is: interest is frozen indefinitely once real debt is determined) vs. the "Action
  Required to Improve Efficiency" statement on the same slide** (*"Update the current system to
  freeze interest on real debt for three months from the date the Demand Notice is served. If the
  debt is not paid within this period, recalculate the amount…"*) — the second statement is a
  forward-looking change request, tagged `intent` and **not** carried into BR-6 above (see the gap
  ledger's "Intent statements" section), but the Auditor should be aware BR-6 as currently practiced
  may already be understood internally as a pain point, not a settled rule NIS wants to keep as-is.
- **D1's own step lettering is internally inconsistent** in the "4 Debt recovery mechanisms" slide
  (A, B, C, then an unlettered "Debt Analysts visit defaulters" line, then E) and reuses letter "C"
  for the next slide's heading ("C. Court Cases Filed", which logically follows "F. Enter into an
  Agreement…"). Extracted faithfully as BR-14/BR-20 above without renumbering; flagged so the
  Auditor does not mistake this for an extraction error.

## GAP LEDGER — see `outputs/debt-management/02_gap_ledger.md`

```json
{
  "capability": "debt-management",
  "nodes": [
    {"id": "SYS-1", "type": "System", "code": "NIMS", "name": "National Insurance Management System (legacy)", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Some Important Screens on NIMS"}, {"file": "D2", "locator": "step 1"}, {"file": "D3", "locator": "BEFORE ENTERING THE CASE INTO THE MODULE, step 7"}]},
    {"id": "ACT-1", "type": "Actor", "name": "Debt Recovery Manager", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "title slide"}]},
    {"id": "ACT-2", "type": "Actor", "name": "Debt Analyst", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 4 Debt recovery mechanisms"}, {"file": "D5", "locator": "step 1.b"}]},
    {"id": "ACT-3", "type": "Actor", "name": "Senior Debt Analyst", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 1.a"}]},
    {"id": "ACT-4", "type": "Actor", "name": "Compliance Department", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Responsibility of the Debt Management Department"}]},
    {"id": "ACT-5", "type": "Actor", "name": "Debt Management Department / Debt Management Unit (DMU)", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Responsibility of the Debt Management Department"}]},
    {"id": "ACT-6", "type": "Actor", "name": "Inspector(s)", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 1. Establishing Debt Owed"}, {"file": "D3", "locator": "step 3"}]},
    {"id": "ACT-7", "type": "Actor", "name": "Agreement Committee", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: F. Enter into an Agreement to pay by Installments"}]},
    {"id": "ACT-8", "type": "Actor", "name": "Finance Controller", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"id": "ACT-9", "type": "Actor", "name": "Chairman, National Insurance Board", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"id": "ACT-10", "type": "Actor", "name": "Subcommittee (interest-waiver review)", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"id": "ACT-11", "type": "Actor", "name": "General Manager", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}, {"file": "D5", "locator": "step 2"}]},
    {"id": "ACT-12", "type": "Actor", "name": "Legal Advisor", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 2"}]},
    {"id": "ACT-13", "type": "Actor", "name": "Clerk of Court", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 2"}]},
    {"id": "ACT-14", "type": "Actor", "name": "Magistrate", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 4"}, {"file": "D5", "locator": "step 5"}]},
    {"id": "ACT-15", "type": "Actor", "name": "Court Bailiff", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 3"}, {"file": "D5", "locator": "step 7"}]},
    {"id": "ACT-16", "type": "Actor", "name": "Employer", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "throughout"}]},
    {"id": "ACT-17", "type": "Actor", "name": "Self-Employed Person", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "throughout"}]},
    {"id": "ACT-18", "type": "Actor", "name": "Cashier", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Receipts used"}]},
    {"id": "ACT-19", "type": "Actor", "name": "Defaulter / Defendant", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 1.b"}, {"file": "D5", "locator": "step 3"}]},
    {"id": "ACT-20", "type": "Actor", "name": "Police", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 7"}]},
    {"id": "PROC-1", "type": "Process", "name": "Debt establishment & interest-accrual handoff (Compliance to DMU)", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Responsibility of the Debt Management Department"}]},
    {"id": "PROC-2", "type": "Process", "name": "Presumptive Debt Report generation & Inspector investigation", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 1. Establishing Debt Owed"}]},
    {"id": "PROC-3", "type": "Process", "name": "Real Debt calculation (contribution + interest)", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 2. Calculate the Real Debt"}]},
    {"id": "PROC-4", "type": "Process", "name": "Debt monitoring & categorization/reporting", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 3. To monitor and report"}]},
    {"id": "PROC-5", "type": "Process", "name": "Debt recovery escalation sequence", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 4 Debt recovery mechanisms"}]},
    {"id": "PROC-6", "type": "Process", "name": "Installment Agreement negotiation & approval", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: F. Enter into an Agreement to pay by Installments"}]},
    {"id": "PROC-7", "type": "Process", "name": "Court Action process", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: C. Court Cases Filed"}, {"file": "D5", "locator": "sections 1-7"}]},
    {"id": "PROC-8", "type": "Process", "name": "Enter Employer non-payment/underpayment case into NIMS Debt Management Module", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "steps 1-21"}]},
    {"id": "PROC-9", "type": "Process", "name": "Enter Self-Employed non-payment/underpayment case into NIMS Debt Management Module", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "steps 1-20"}]},
    {"id": "PROC-10", "type": "Process", "name": "Enter Employer installment Agreement case into NIMS Debt Management Module", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "steps 1-23"}]},
    {"id": "PROC-11", "type": "Process", "name": "Approve debt / agreement case in NIMS", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "Approving Agreement Cases"}, {"file": "D3", "locator": "Approving Debt Cases"}, {"file": "D4", "locator": "Approving Debt Cases"}]},
    {"id": "REG-1", "type": "Regulation", "code": "Cap. 36:01", "name": "National Insurance and Social Security Act, Chapter 36:01, Laws of Guyana", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"id": "REG-2", "type": "Regulation", "code": "Cap. 36:01 Collection of Contributions Reg. 19", "name": "Payment due-date rule for contributions", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"id": "REG-3", "type": "Regulation", "code": "Cap. 36:01 s.41(1)", "name": "Interest on sums due to the Fund", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"id": "REG-4", "type": "Regulation", "code": "Cap. 36:01 s.44(4)", "name": "Board discretion to waive/redetermine interest", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"id": "DE-1", "type": "DataEntity", "code": "NPGLE+seq", "name": "Employer Non-Payment/Underpayment case number", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 12"}]},
    {"id": "DE-2", "type": "DataEntity", "code": "NPGLS+seq", "name": "Self-Employed Non-Payment/Underpayment case number", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "step 12"}]},
    {"id": "DE-3", "type": "DataEntity", "code": "AGLE+seq", "name": "Employer Debt Agreement number", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "step 17"}]},
    {"id": "DE-4", "type": "DataEntity", "name": "Demand Notice", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 4 Debt recovery mechanisms, item A"}, {"file": "D3", "locator": "Approving Debt Cases, step 4"}]},
    {"id": "DE-5", "type": "DataEntity", "name": "Reminder Notice", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 4 Debt recovery mechanisms, item B"}]},
    {"id": "DE-6", "type": "DataEntity", "name": "Final Demand Notice", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 4 Debt recovery mechanisms, item C"}, {"file": "D5", "locator": "step 1.a-b"}]},
    {"id": "DE-7", "type": "DataEntity", "name": "Promissory Note", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: C. Court Cases Filed"}, {"file": "D2", "locator": "steps 10-11"}]},
    {"id": "DE-8", "type": "DataEntity", "name": "Inspector's Memo", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 3, step 7"}, {"file": "D4", "locator": "step 3"}]},
    {"id": "DE-9", "type": "DataEntity", "name": "Plaint", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 2"}]},
    {"id": "DE-10", "type": "DataEntity", "name": "Summons", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 3"}]},
    {"id": "DE-11", "type": "DataEntity", "name": "Writ of Execution", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 7"}]},
    {"id": "DE-12", "type": "DataEntity", "name": "Without Prejudice Receipt", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Receipts used"}]},
    {"id": "DE-13", "type": "DataEntity", "name": "Presumptive Debt Report", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 1. Establishing Debt Owed"}]},
    {"id": "DE-14", "type": "DataEntity", "code": "EQ_1031", "name": "NIMS Enquiry screen 31 - Registration/Business Address", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Some Important Screens on NIMS"}, {"file": "D3", "locator": "step 4"}, {"file": "D4", "locator": "step 4"}]},
    {"id": "DE-15", "type": "DataEntity", "code": "EQ_1036/IP_1036", "name": "NIMS screen 36 - Self-Employed Assessed Income/Business Address", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Some Important Screens on NIMS"}, {"file": "D4", "locator": "step 5"}]},
    {"id": "DE-16", "type": "DataEntity", "code": "EQ_2036", "name": "NIMS screen 36 - Notes (Employer)", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Some Important Screens on NIMS"}]},
    {"id": "DE-17", "type": "DataEntity", "code": "EQ_1035", "name": "NIMS screen 35 - Notes (Self-Employed)", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Some Important Screens on NIMS"}]},
    {"id": "DE-18", "type": "DataEntity", "code": "CN_4700", "name": "NIMS screen - Non/Under Payments Agreements", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "step 4"}]},
    {"id": "DE-19", "type": "DataEntity", "code": "CN_4327A", "name": "NIMS screen - Arrears (auto-calculated)", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 14"}]},
    {"id": "DE-20", "type": "DataEntity", "code": "CN_4327B", "name": "NIMS screen - Documents", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 16"}]},
    {"id": "DE-21", "type": "DataEntity", "code": "CN_7327", "name": "NIMS screen - Debt Maintenance Non/Under Payment Screen", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 20"}, {"file": "D4", "locator": "step 19"}]},
    {"id": "DE-22", "type": "DataEntity", "code": "EQ_1046/EQ_1051", "name": "NIMS screens - verify no existing payment (Self-Employed)", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "BEFORE ENTERING THE CASE, step 6"}]},
    {"id": "BR-1", "type": "BusinessRule", "name": "Contributions due by 15th of following month; late thereafter", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Responsibility of the Debt Management Department"}]},
    {"id": "BR-2", "type": "BusinessRule", "name": "Monthly interest accrues from the 16th; next working day if holiday/weekend", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Responsibility of the Debt Management Department"}]},
    {"id": "BR-3", "type": "BusinessRule", "name": "Current year = Dec (prior year) to Nov (current year), Compliance-managed; DMU manages earlier debts", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Responsibility of the Debt Management Department"}]},
    {"id": "BR-4", "type": "BusinessRule", "name": "Presumptive Debt Report prepared by DMU, sent to Compliance for Inspector review", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 1. Establishing Debt Owed"}]},
    {"id": "BR-5", "type": "BusinessRule", "name": "Monthly interest calculated from investigative reports & impounded wage records; real debt = contributions + interest", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 2. Calculate the Real Debt"}]},
    {"id": "BR-6", "type": "BusinessRule", "name": "Once real debt determined, interest frozen; defaulter pays established sum regardless of repayment period", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 2. Calculate the Real Debt"}]},
    {"id": "BR-7", "type": "BusinessRule", "name": "Office total real debt = sum of individual real debts", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 2. Calculate the Real Debt"}]},
    {"id": "BR-8", "type": "BusinessRule", "name": "Interest = Contribution x Interest Rate x Number of months late", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"id": "BR-9", "type": "BusinessRule", "name": "Statutory interest rate = commercial bank overdraft rate (or as prescribed); exact current figure not stated", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"id": "BR-10", "type": "BusinessRule", "name": "Board may waive/redetermine interest for non-deliberate employer error (s.44(4))", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"id": "BR-11", "type": "BusinessRule", "name": "Waiver requests to Board Chairman; subcommittee decides if amount <= $250,000", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"id": "BR-12", "type": "BusinessRule", "name": "Debt categorization dimensions (contribution/interest, employer/SE, single/multiple, large/small, current/prior, under/non-payment, govt/private, over-60 SE, defunct, untraceable)", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 3. To monitor"}]},
    {"id": "BR-13", "type": "BusinessRule", "name": "Definitions: Underpayment vs Non-payment", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 3. To monitor"}]},
    {"id": "BR-14", "type": "BusinessRule", "name": "Escalation order: Demand Notice -> Reminder -> Final Demand -> visit -> Compliance campaigns", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 4 Debt recovery mechanisms"}]},
    {"id": "BR-15", "type": "BusinessRule", "name": "Contribution rates used in DMU debt calc: 14% employer total (5.6/8.4), 12.5% self-employed", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Things that can contribute to Queries"}]},
    {"id": "BR-16", "type": "BusinessRule", "name": "Insurable earnings ceiling effective 1 Jan 2020: monthly 256,800->280,000; weekly 59,262->64,615; in effect as of June 2026", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Things that can contribute to Queries"}]},
    {"id": "BR-17", "type": "BusinessRule", "name": "Agreement Committee determines inactive classification of debt period", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: F. Enter into an Agreement"}]},
    {"id": "BR-18", "type": "BusinessRule", "name": "Agreement Committee offers full payment or installment repayment options", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: F. Enter into an Agreement"}]},
    {"id": "BR-19", "type": "BusinessRule", "name": "Non-settlement via either option leads to legal action", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: F. Enter into an Agreement"}]},
    {"id": "BR-20", "type": "BusinessRule", "name": "Court action triggers: seized-record non-payment, no Promissory Note, agreement non-compliance", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: C. Court Cases Filed"}]},
    {"id": "BR-21", "type": "BusinessRule", "name": "Court action prevents offsetting current payments against prior debt", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: C. Court Cases Filed"}]},
    {"id": "BR-22", "type": "BusinessRule", "name": "Direct-payment receipt vs Without Prejudice Receipt usage", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Receipts used"}]},
    {"id": "BR-23", "type": "BusinessRule", "name": "Payment assignment rule: immediate if case entered, else 'other payment' until case closed", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Receipts used"}]},
    {"id": "BR-24", "type": "BusinessRule", "name": "Pre-entry verification: registration/address match, employer Active status, no existing payment for period", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "BEFORE ENTERING THE CASE, steps 1-6"}, {"file": "D4", "locator": "BEFORE ENTERING THE CASE, steps 1-6"}]},
    {"id": "BR-25", "type": "BusinessRule", "name": "Case entry: mode F->E, category NP, received date matches Inspector's Memo stamp, process date = received date", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "steps 1-9"}, {"file": "D4", "locator": "steps 1-9"}]},
    {"id": "BR-26", "type": "BusinessRule", "name": "Arrears screen auto-calculates contribution due, months late, interest due", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 14"}, {"file": "D4", "locator": "step 13"}]},
    {"id": "BR-27", "type": "BusinessRule", "name": "Approval requires arrears verification against schedules, then A + US, then Demand Notice print", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "Approving Agreement Cases"}, {"file": "D3", "locator": "Approving Debt Cases"}, {"file": "D4", "locator": "Approving Debt Cases"}]},
    {"id": "BR-28", "type": "BusinessRule", "name": "Agreement case fields: debt period, agreement amount, installment period/amount, adjustment amount, status", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "steps 9-15"}]},
    {"id": "BR-29", "type": "BusinessRule", "name": "Agreement NP linkage fields: initial sum owed, initial payment, total owed", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "step 19"}]},
    {"id": "BR-30", "type": "BusinessRule", "name": "Pre-filing investigation and in-person service of Final Demand Notice/Reminder by Debt Analyst", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 1.a-b"}]},
    {"id": "BR-31", "type": "BusinessRule", "name": "NIS as Plaintiff files Plaint via General Manager, pays filing fee; Plaint content requirements", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 2"}]},
    {"id": "BR-32", "type": "BusinessRule", "name": "Service requirements for Plaint/Summons; Debt Analyst accompanies Bailiff", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 3"}]},
    {"id": "BR-33", "type": "BusinessRule", "name": "Settlement-before-hearing withdrawal rule; default-judgment-in-absence rule", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 4"}]},
    {"id": "BR-34", "type": "BusinessRule", "name": "Trial and appeal-to-Full-Court rule", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 5-6"}]},
    {"id": "BR-35", "type": "BusinessRule", "name": "Writ of Execution enforcement rule (excludes tools/implements of trade); levy-cost rule", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 7"}]}
  ],
  "edges": [
    {"from": "ACT-4", "relation": "hands_off_debt_to", "to": "ACT-5", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Responsibility of the Debt Management Department"}]},
    {"from": "PROC-1", "relation": "governed_by", "to": "BR-1", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Responsibility of the Debt Management Department"}]},
    {"from": "PROC-1", "relation": "governed_by", "to": "BR-2", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Responsibility of the Debt Management Department"}]},
    {"from": "PROC-1", "relation": "governed_by", "to": "BR-3", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Responsibility of the Debt Management Department"}]},
    {"from": "ACT-6", "relation": "performs", "to": "PROC-2", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 1. Establishing Debt Owed"}]},
    {"from": "PROC-2", "relation": "produces", "to": "DE-13", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 1. Establishing Debt Owed"}]},
    {"from": "ACT-5", "relation": "performs", "to": "PROC-3", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 2. Calculate the Real Debt"}]},
    {"from": "PROC-3", "relation": "governed_by", "to": "BR-5", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 2. Calculate the Real Debt"}]},
    {"from": "PROC-3", "relation": "governed_by", "to": "BR-6", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 2. Calculate the Real Debt"}]},
    {"from": "PROC-3", "relation": "governed_by", "to": "BR-7", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 2. Calculate the Real Debt"}]},
    {"from": "BR-8", "relation": "governed_by", "to": "REG-1", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"from": "BR-9", "relation": "cites", "to": "REG-2", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"from": "BR-9", "relation": "cites", "to": "REG-3", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"from": "BR-10", "relation": "cites", "to": "REG-4", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"from": "ACT-8", "relation": "supplies_rate_to", "to": "PROC-3", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"from": "ACT-9", "relation": "delegates_to", "to": "ACT-10", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: #2 Cont. CALCULATION OF INTEREST"}]},
    {"from": "ACT-5", "relation": "performs", "to": "PROC-4", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 3. To monitor"}]},
    {"from": "PROC-4", "relation": "governed_by", "to": "BR-12", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 3. To monitor"}]},
    {"from": "PROC-4", "relation": "governed_by", "to": "BR-13", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 3. To monitor"}]},
    {"from": "ACT-5", "relation": "performs", "to": "PROC-5", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 4 Debt recovery mechanisms"}]},
    {"from": "PROC-5", "relation": "produces", "to": "DE-4", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 4 Debt recovery mechanisms"}]},
    {"from": "PROC-5", "relation": "produces", "to": "DE-5", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 4 Debt recovery mechanisms"}]},
    {"from": "PROC-5", "relation": "produces", "to": "DE-6", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: 4 Debt recovery mechanisms"}]},
    {"from": "PROC-5", "relation": "escalates_to", "to": "PROC-6", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: F. Enter into an Agreement"}]},
    {"from": "PROC-5", "relation": "escalates_to", "to": "PROC-7", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: C. Court Cases Filed"}]},
    {"from": "ACT-7", "relation": "performs", "to": "PROC-6", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: F. Enter into an Agreement"}]},
    {"from": "PROC-6", "relation": "governed_by", "to": "BR-17", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: F. Enter into an Agreement"}]},
    {"from": "PROC-6", "relation": "governed_by", "to": "BR-18", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: F. Enter into an Agreement"}]},
    {"from": "PROC-6", "relation": "escalates_to", "to": "PROC-7", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: F. Enter into an Agreement"}]},
    {"from": "PROC-7", "relation": "governed_by", "to": "BR-20", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: C. Court Cases Filed"}]},
    {"from": "PROC-7", "relation": "governed_by", "to": "BR-21", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: C. Court Cases Filed"}]},
    {"from": "ACT-3", "relation": "performs", "to": "PROC-7", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 1.a"}]},
    {"from": "ACT-2", "relation": "performs", "to": "PROC-7", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 1.b"}]},
    {"from": "PROC-7", "relation": "produces", "to": "DE-9", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 2"}]},
    {"from": "PROC-7", "relation": "produces", "to": "DE-10", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 3"}]},
    {"from": "PROC-7", "relation": "produces", "to": "DE-11", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 7"}]},
    {"from": "ACT-13", "relation": "assigns_case_to", "to": "ACT-14", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 2"}]},
    {"from": "ACT-15", "relation": "serves_with", "to": "ACT-2", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 3"}]},
    {"from": "ACT-15", "relation": "coordinates_with", "to": "ACT-20", "mode": "as-is", "attested": true, "citations": [{"file": "D5", "locator": "step 7"}]},
    {"from": "ACT-16", "relation": "is_subject_of", "to": "PROC-8", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "throughout"}]},
    {"from": "ACT-17", "relation": "is_subject_of", "to": "PROC-9", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "throughout"}]},
    {"from": "PROC-8", "relation": "uses", "to": "SYS-1", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "BEFORE ENTERING THE CASE, step 7"}]},
    {"from": "PROC-9", "relation": "uses", "to": "SYS-1", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "step 7"}]},
    {"from": "PROC-10", "relation": "uses", "to": "SYS-1", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "step 1"}]},
    {"from": "PROC-8", "relation": "governed_by", "to": "BR-24", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "BEFORE ENTERING THE CASE"}]},
    {"from": "PROC-9", "relation": "governed_by", "to": "BR-24", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "BEFORE ENTERING THE CASE"}]},
    {"from": "PROC-8", "relation": "governed_by", "to": "BR-25", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "ENTERING EMPLOYER CASES"}]},
    {"from": "PROC-9", "relation": "governed_by", "to": "BR-25", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "ENTERING SELF-EMPLOYED CASES"}]},
    {"from": "PROC-8", "relation": "produces", "to": "DE-1", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 12"}]},
    {"from": "PROC-9", "relation": "produces", "to": "DE-2", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "step 12"}]},
    {"from": "PROC-10", "relation": "produces", "to": "DE-3", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "step 17"}]},
    {"from": "PROC-10", "relation": "governed_by", "to": "BR-28", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "steps 9-15"}]},
    {"from": "PROC-10", "relation": "governed_by", "to": "BR-29", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "step 19"}]},
    {"from": "PROC-10", "relation": "references", "to": "DE-7", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "steps 10-11"}]},
    {"from": "PROC-8", "relation": "references", "to": "DE-8", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 3"}]},
    {"from": "PROC-9", "relation": "references", "to": "DE-8", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "step 3"}]},
    {"from": "PROC-8", "relation": "precedes", "to": "PROC-11", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "Approving Debt Cases"}]},
    {"from": "PROC-9", "relation": "precedes", "to": "PROC-11", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "Approving Debt Cases"}]},
    {"from": "PROC-10", "relation": "precedes", "to": "PROC-11", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "Approving Agreement Cases"}]},
    {"from": "PROC-11", "relation": "governed_by", "to": "BR-27", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "Approving Agreement Cases"}, {"file": "D3", "locator": "Approving Debt Cases"}, {"file": "D4", "locator": "Approving Debt Cases"}]},
    {"from": "PROC-11", "relation": "produces", "to": "DE-4", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 4"}, {"file": "D4", "locator": "step 4"}]},
    {"from": "ACT-18", "relation": "performs", "to": "BR-22", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "slide: Receipts used"}]},
    {"from": "PROC-8", "relation": "uses_screen", "to": "DE-14", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 4"}]},
    {"from": "PROC-8", "relation": "uses_screen", "to": "DE-19", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 14"}]},
    {"from": "PROC-8", "relation": "uses_screen", "to": "DE-20", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 16"}]},
    {"from": "PROC-8", "relation": "uses_screen", "to": "DE-21", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "step 20"}]},
    {"from": "PROC-9", "relation": "uses_screen", "to": "DE-14", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "step 4"}]},
    {"from": "PROC-9", "relation": "uses_screen", "to": "DE-15", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "step 5"}]},
    {"from": "PROC-9", "relation": "uses_screen", "to": "DE-22", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "BEFORE ENTERING THE CASE, step 6"}]},
    {"from": "PROC-9", "relation": "uses_screen", "to": "DE-21", "mode": "as-is", "attested": true, "citations": [{"file": "D4", "locator": "step 19"}]},
    {"from": "PROC-10", "relation": "uses_screen", "to": "DE-18", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "step 4"}]}
  ]
}
```

## GATE — AWAITING HUMAN REVIEW

**Inferred items:** none — every node and edge above is tagged `attested` (directly quoted or
closely paraphrased from one of the 5 source documents, all first-person process descriptions by
NIS staff with no inference/interpolation required beyond ordinary paraphrase).

**Gaps logged (see `02_gap_ledger.md` for full detail):** 8 items, principally (1) embedded
screenshot "Appendix" images in D2/D3/D4 not extractable by this tool, (2) the exact numeric
current interest rate (BR-9) not stated anywhere in-source, (3) an apparent source-internal
inconsistency in one NIMS screen code citation (D3 says "EQ_2031" once vs. "EQ_1031" elsewhere for
what appears to be the same screen), and (4) the six "Action Required"/"Recommended Actions to
Enhance Operational Efficiency" passages embedded in these as-is documents — routed as intent/
Listener-handoff items per the mode-is-per-assertion rule, not carried into the as-is graph above.

**Scope-adequacy flag for the human (see "Scope-adequacy findings" section above, in full):** the
5-file registry scope for this capability is genuine and internally consistent, but is
under-represented relative to the full debt/arrears domain for three specific, already-diagnosed
reasons — a richer debt-computation write-up sits inside a correctly-excluded BRD; some arrears
content correctly lives under `contributions`/`intent`; and one **brand-new, unregistered** source
(`arrears & demand notice.docx`, a 7-July-2026 call transcript found in a personal OneDrive location
outside the classified SharePoint tree) surfaced during this pass. **Recommend a scoped Librarian
re-run to register and classify that file (and check for siblings in the same personal-drive
locations) before treating this capability's as-is scope as closed** — this is exactly the
gap-closure loop CLAUDE.md anticipates, not a request to expand this Excavator run unilaterally.

No BRD, Blue Prints, or BMAD-output file was opened at any point in this pass. No `GATE: APPROVED`
marker is present — this file is not yet human-reviewed. Do not run the Auditor until this gate is
cleared.
