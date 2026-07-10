# 03 — Expectations (Listener) — Contributions

Two strictly separate streams, per the Listener contract:

1. **Intent** — stakeholder-expressed expectations mined from the `mode: intent` discovery
   artifacts tagged `capability: contributions` in `outputs/00_source_registry.md` (plus one
   cross-cutting, multi-sheet discovery-question/document register that contains a large,
   explicitly labelled "Contributions" section, and one meeting transcript reviewing the
   Contributions BRD draft — both read directly, cited below).
2. **External signal** — current-system issue signals drawn **only** from NIS Guyana's own
   published channels (`nis.org.gy` and its `esched.nis.org.gy` sub-portal), captured 2026-07-09.
   No third-party source was used. Tier is `review` for every row; none of this is as-is fact and
   none of it is merged into the certified graph.

Grounding for this pass: `outputs/contributions/02_certified.md`, `02_contradictions.md`, and
`02_gap_ledger.md` (Auditor gate passed — 24 auto / 15 review / 1 quarantined; XREF-1 and C-2 open
on the insurable-earnings ceiling), and `outputs/00_context.md` (Scout).

## Sources actually opened for this pass (`read_resource` / `WebFetch`)

| Ref | File / URL | Registry mode/capability | Note |
|---|---|---|---|
| T1 | `02 - Analysis and Design/Functional Analysis/Contribution/NIS_Contributions_Approval_Matrix.docx` | intent / contributions | Draft, "Partially Confirmed" approval-authority matrix |
| T2 | `02 - Analysis and Design/Functional Analysis/Contribution/NIS_Contributions_Screen_Flow.docx` | intent / contributions | TO-BE business flow + calculation logic, with explicit `⚠ OPEN` and `GAP-CON-007` markers |
| T3 | `02 - Analysis and Design/Functional Analysis/Screen Designs Analysis/Voluntray contributor onboarding.docx` | intent / contributions | Envisioned VC onboarding screen flow |
| T4 | `02 - Analysis and Design/FPD/NIS - TO BE - Self Employed - Self Declaration.pdf` | intent / contributions (registry tag) | **Content mismatch, flagged not used** — see note below |
| T5 | `01 - Discoveries/FPD/NIS_Discovery_Agenda.xlsx` — sheets "Discovery Questions Register," "Answers," "Documents Requirements Register" | intent / cross-cutting | Multi-sheet register; rows explicitly labelled `Contributions Schedules / Calculations / Late & Debt / Exemptions / Portal / Cashier` extracted below |
| T6 | `NIS - External/Discovery/Meeting Minutes/Meeting Transcripts/Review of Contribution BRD - June_30_2026.docx` | intent / cross-cutting (transcript) | **Not individually row-listed in `00_source_registry.md`** — lives inside the registry's grouped, non-excluded "Meeting Transcripts" folder; flagged for the Librarian as a mis-grouped, individually-named document (see registry's own row-granularity rule). Read directly since it is a discovery meeting transcript, not a BRD document itself. |

**Note on T4:** despite its registry filename ("Self Employed - Self Declaration") and
`capability: contributions` tag, its actual content is a medical-claim self-declaration wireframe
(doctor name, hospital, medical expense, receipts, claimed vs. submitted-proof amount) — this is
Short-Term Benefits (Sickness/Medical Care) content, not a self-employed income declaration. **No
expectation item is drawn from it.** Flagged here as a likely capability-mis-tag for human/Librarian
attention, parallel to the Auditor's DE-15/DE-16 capability-boundary flags in `02_certified.md`.

---

## Part 1 — Intent

`attested` = the expectation is stated directly in the cited document. `inferred` = synthesized
across more than one passage in the same document, or a reasonable paraphrase of an explicit ask.

### Journey A — Employer contribution-schedule submission (Monthly / Weekly / Fortnightly / Upload)

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-01 | Portal should pre-fill employer name, address, ERN and contribution month/year on login, and pull the standing employee list (NIS no., name, DOB, age class) from ODS rather than re-keying it each period. | Employer schedule submission | attested | {T2, "1. Employer — Monthly Schedule Submission," Steps 1–2} |
| EXP-02 | System should auto-calculate insurable earnings (capped at the period ceiling) and contributions by age class, show a grand total, and validate NIS number/surname against ODS in real time, blocking submission until flagged errors are resolved. | Employer schedule submission | attested | {T2, Steps 3–4} |
| EXP-03 | Late submissions (after the 15th) should trigger an automatic, visible warning and have interest auto-calculated and added to the total payable before submission. | Employer schedule submission | attested | {T2, Step 5} |
| EXP-04 | On submission, the CS3 Summary Sheet should be auto-generated, delivered by email/portal, and stored in a Document Management System, with the employer's year-to-date remittance total updated automatically. | Employer schedule submission | attested | {T2, Steps 6–7} |
| EXP-05 | Weekly schedules need their own portal columns (one per Monday in the month), a weekly ceiling applied per week, per-week benefit-eligibility logging, and a system block preventing the same employee appearing on both a weekly and monthly schedule for the same period. | Employer schedule submission | attested | {T2, "1.1 Employer — Weekly Schedule"} |
| EXP-06 | Fortnightly schedules need two date-period columns per fortnight and a fortnightly ceiling of GYD 129,230 (2× the weekly ceiling). | Employer schedule submission | attested | {T2, "1.2 Employer — Fortnightly Schedule"} |
| EXP-07 | **Open design item, flagged `⚠ OPEN` in-document:** large-employer electronic file upload should validate the uploaded fixed-width file against the legacy NIS User Guide v6.3 layout, split records into Valid/Error, post the valid portion, and hold errors for a supplemental corrected schedule — this whole flow is marked not yet settled. | Employer schedule submission | attested | {T2, "1.3 Employer — Electronic File Upload (Large Employers) ⚠ OPEN"} |
| EXP-08 | If an employer realizes an employee was omitted from a prior schedule, the portal should let them submit a supplemental schedule that auto-assigns the next sequential schedule number under the same ERN/period/frequency and runs through the same submission/payment flow. | Employer schedule submission | attested | {T2, "1.4 Supplemental Schedule (cross-cutting)"} |
| EXP-09 | Employer digital notices should start/stop an employee's contribution obligation from the effective date when the employee leaves (cessation) or joins (commencement). | Employer schedule submission | attested | {T2, "4. Employer — Employee Cessation / Commencement"} |
| EXP-10 | Portal should let an employer maintain/see a standing employee list; **stakeholders explicitly stripped age and date-of-birth from the pre-populated schedule-entry directory view during BRD review**, keeping only NIS number, surname, and first name as directory fields — a narrower field set than T2's screen-flow description shows. | Employer schedule submission | attested | {T6, ~31:23–34:54 exchange between Mansi Dhingra and DEVO (Alexis Wilburg)/Vishwas Srivastav} |
| EXP-11 | Digitization is expected to cover **all three** submission frequencies — monthly, weekly, and fortnightly — in the new digital portal, even though fortnightly is currently handled as manual/counter-entry only. | Employer schedule submission | attested | {T6, ~37:45–38:56, Mansi Dhingra: "in the digitization, I think we have to cover the monthly, weekly and fortnightly... In the digital portal"} — **tension flagged, not resolved**: {T5, Discovery Questions Register row "Contribution Schedule Types"} answers "Confirmed... Fortnightly (F) is manual/counter entry only NOT supported as an electronic portal submission type," i.e. two intent sources disagree on whether fortnightly becomes a true electronic flow. |
| EXP-12 | **Management decision requested by NIS, still open:** should the new portal retain the legacy fixed-width text-file upload option for employers with payroll systems, or should all employers move to direct portal entry? | Employer schedule submission | attested | {T5, Discovery Questions Register, "Contributions Schedules — File Upload vs. Portal Entry (Management Decision)"} |
| EXP-13 | Minimum/maximum employees per schedule submission and any batch-size limits are wanted but not yet defined. | Employer schedule submission | attested | {T5, Discovery Questions Register, "Contributions Schedules — Batch Size Limits" (status: Open)} |
| EXP-14 | Weekly-schedule due date should be explicitly confirmed (only the monthly 15th-of-following-month deadline was confirmed in discovery) since a different weekly deadline would change interest-calculation logic. | Employer schedule submission | attested | {T5, Discovery Questions Register, "Contributions Schedules — Weekly Schedule Due Date" (status: Open)} |
| EXP-15 | **Management decision requested by NIS, still open:** should bank-deposit receipts be uploadable in the portal as proof of payment in Phase 1, or must employers still bring physical receipts to the NIS office? | Employer schedule submission | attested | {T5, Discovery Questions Register, "Contributions Schedules — Bank Deposit Receipt Upload (Management Decision)"} |
| EXP-16 | A defined receipt-number format (structure/prefix/sequential/office-code) is wanted for each contribution payment but not yet specified. | Employer schedule submission | attested | {T5, Discovery Questions Register, "Contributions Schedules — Receipt Number Format" (status: Open)} |

### Journey B — Self-employed monthly contribution & annual assessment

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-17 | Self-employed monthly contribution screen should pre-fill NIS number, name, business type, address from ODS; auto-calculate 12.5% capped at the ceiling; show last year's declared annual income as a reference figure; and add interest automatically if late. | Self-employed contribution | attested | {T2, "2. Self-Employed Person — Monthly Contribution"} |
| EXP-18 | The self-employed annual-earnings-assessment process is wanted to be formalized and possibly automated: NIS asked whether the system should send an automated January reminder, and — if unanswered — auto-create a case for the district inspector. | Self-employed contribution | attested | {T5, Discovery Questions Register, "Contributions Calculations — Self-Employed Annual Assessment" (status: Open)} |
| EXP-19 | Whether a self-employed person can pay below their annual-assessed rate, and whether there is a floor, is wanted as a policy decision before the calculation screen can enforce it. | Self-employed contribution | attested | {T5, Discovery Questions Register, "Contributions Calculations — Self-Employed Minimum Contribution" (status: Open)} |

### Journey C — Voluntary Contributor onboarding, rate-setting & payment

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-20 | A "become a voluntary contributor" link should sit on the Registration selection page (alongside employee/self-employed/employer), prompting for NIS number and an automatic eligibility check before opening the application form. | VC onboarding | attested | {T3, steps 1–2} |
| EXP-21 | Eligibility should be checked against **at least 100 paid contributions on record** and **application submitted within one year of the last date of employment/self-employment**; if either fails, the portal should show "You are not eligible to become a voluntary contributor" rather than opening the form. | VC onboarding | attested | {T3, step 3} — **minor internal variance flagged, not resolved**: {T5, Discovery Questions Register, "Registration Voluntary Contributor — VC Eligibility Verification"} labels the same rule the "100-contributions/2-year rule" in the question text, a different window than T3's stated one year; verification method (automated vs. manual) is separately marked Open in T5. |
| EXP-22 | If eligible, the portal should pre-fill FORM_R400F1_VC_R0 from existing profile data (name, NIS number, DOB, address, last employer/business details) and accept uploaded supporting documents, then route the application to the General Manager's queue in Salesforce for approve/reject and (on approval) GM-set fixed monthly rate. | VC onboarding | attested | {T3, steps 4–5} |
| EXP-23 | Approved applications should issue `CERTIFICATE_OF_VC`; rejected applications should issue `NOTICE_OF_DISALLOWANCE_VC` — both system-generated from the same decision point. | VC onboarding | attested | {T3, steps 6–7} |
| EXP-24 | VC monthly payment screen should pre-fill NIS number, Certificate of Voluntary Insurance number, the (locked) fixed monthly rate, name and address; let the VC select which months are being paid (total = rate × months); flag any outstanding months against the 31 December deadline; and write confirmed payments to ODS with an email confirmation. | VC payment | attested | {T2, "3. Voluntary Contributor — Monthly Payment"} |
| EXP-25 | Setting/confirming the VC fixed monthly rate, and final authority on all other VC contribution matters, is expected to remain a General Manager-level decision — not delegated to Compliance or Records staff. | VC governance | attested | {T1, "3. Voluntary Contributor (VC) Rate & Contribution Matters"} |
| EXP-26 | The exact definition of "most consistent earnings" used to size a VC's contribution — modal, median, or something else — is wanted as a documented rule; discovery only established that Records staff use "most consistent," not average, with no formal calculation method defined. | VC payment | attested | {T5, Discovery Questions Register, "Registration Voluntary Contributor — VC Contribution Calculation" (status: Open)} |
| EXP-27 | The exact content of the rejection letter/certificate issued when a VC's one-year eligibility window has lapsed, and the process for a VC wishing to increase their contribution or cease VC status, are all wanted as fully documented workflows (currently open). | VC onboarding / cessation | attested | {T5, Discovery Questions Register, "VC Eligibility Window Rejection," "VC Cessation of Status," "VC Contribution Increase" rows (status: Open)} |

### Journey D — Late payment, interest, arrears & debt escalation

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-28 | Late-payment interest should be calculated as Total Contribution Due × [First-Month Penalty % + (Subsequent-Month Penalty % × (Months Overdue − 1))], applied whenever a schedule/payment is submitted after the 15th. | Late payment / interest | attested | {T2, "5. Late Payment Interest"} |
| EXP-29 | **Explicit open gap, `GAP-CON-007` in-document:** the exact grace period (days after the 15th before interest/the first demand notice triggers) has not been set by NIS Operations, and backdated schedules must apply the historical rate/penalty in effect for that period, not the current rate — flagged as a design blocker. | Late payment / interest | attested | {T2, "⚠ OPEN: ... GAP-CON-007"} |
| EXP-30 | System should auto-detect, on the 16th of each month, employers with no schedule/payment for the prior month, flag them "IN ARREARS" on a Compliance dashboard after a grace period, auto-generate a digital demand notice (C30 equivalent) printable as PDF, notify the Compliance Officer, and escalate further if unresolved after a second period. **Flagged `⚠ OPEN` in-document** — not yet settled. | Arrears / debt | attested | {T2, "5. System — Arrears Detection & Demand Notice ⚠ OPEN"} |
| EXP-31 | Interest-waiver decisions should follow a tiered recommend → approve chain — Compliance Inspector/recovery unit recommends, NIS Board (GM in the Board's absence) gives final approval — with the decision recorded in-system (Salesforce case) with a full audit trail; EDU Officers and Compliance Inspectors are explicitly **not** authorised to approve waivers or post contribution records themselves (segregation of duties). | Governance / arrears | attested | {T1, "1. Interest Waiver Approval"; "4. Schedule Reconciliation & Posting" rows marked "explicitly excluded / Not authorised"} |
| EXP-32 | Arrears escalation should have a configurable grace period and second-escalation-notice period, set by NIS Operations, with Compliance Inspectors/Officers doing operational monitoring and the Chief Inspector/Chief Compliance Officer holding final/escalated authority on complex cases. | Governance / arrears | attested | {T1, "5. Arrears Management & Escalation"} |
| EXP-33 | The current NIS interest rate on late contributions, and whether it is simple, compound, or a flat penalty (with or without a cap), is wanted as a settled, documented figure — the discovery session's own framing assumed a "1% above Bank of Guyana overdraft rate" formula, but the Finance Controller could not confirm the current specific rate on record. **Flagged tension, not resolved here:** this differs from the certified as-is penalty rate (1.63%, `BR-4` in `02_certified.md`, itself still `NEEDS SME CERTIFICATION`). | Late payment / interest | attested | {T5, Discovery Questions Register, "Contributions Late & Debt — Interest Rate & Calculation Method" (status: Open)} |
| EXP-34 | Whether there is a maximum retroactive period / statute of limitations on contribution debts, and whether an "account hold or voluntary suspension" feature is legally permitted (grounds, approval, max duration), are both wanted as settled policy — currently unconfirmed. | Late payment / debt | attested | {T5, Discovery Questions Register, "Retroactive Period Limit," "Account Hold / Voluntary Suspension" rows (status: Open)} |
| EXP-35 | The threshold for escalating overdue contributions to the Debt Management Unit, and the complete DMU debt-recovery workflow (case assignment, "payment arrangement" definition, court-referral trigger), are wanted as a documented, system-supportable workflow — not yet covered in discovery. | Debt escalation | attested | {T5, Discovery Questions Register, "Debt Escalation Threshold," "Debt Recovery Workflow" rows (status: Open)} |
| EXP-36 | The specific Chapter 36:01 enforcement sequence for employer non-payment (from first missed payment to court referral), including minimum notice periods and whether digital-only notice is legally sufficient or physical service is still required, is wanted as a fully mapped, documented procedure. | Debt escalation / compliance | attested | {T5, Discovery Questions Register, "Employer Non-Payment Enforcement Steps" (status: Open, partial context only)} |
| EXP-37 | Employer obligations to keep remitting contributions while an employee is on maternity/sickness/injury leave, and what happens to an employee's NIS coverage/benefit eligibility if their employer goes bankrupt or ceases before paying contributions owed, are both wanted as settled, documented rules — currently open and flagged as important to benefit-claim processing. | Exemptions / continuity | attested | {T5, Discovery Questions Register, "Employer Obligations During Employee Leave," "Employer Bankruptcy / Cessation" rows (status: Open)} |

### Journey E — Reconciliation, posting & finance/GL integration

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-38 | Reconciliation/posting should flow: Finance Controller confirms payment receipt → releases schedule to EDU queue → EDU Officer validates and flags unresolved NIS number/surname mismatches → EDU Officer posts valid records (individual contribution accounts in ODS, logged with officer ID/timestamp) → system auto-generates the Sage ACCPAC GL-export CSV daily to an SFTP server for Sage to pick up. | Reconciliation / GL | attested | {T2, "6. NIS Officer — Reconciliation & Posting"} |
| EXP-39 | View-all-submitted-schedules oversight should sit with Finance Controller/office manager/supervisor roles; NIS-number/name validation and correction authority (post-employer-confirmation) sits with the Electronic Data Unit Officer; verifying/posting SE/VC payments to individual records sits with Records Officer/Cashier — a distinct role-by-role authority split stakeholders want preserved in the digital system. | Reconciliation / governance | attested | {T1, "4. Schedule Reconciliation & Posting"} |
| EXP-40 | The employer's yearly contribution statement should be portal-pre-populated from the employer's own submissions for their review — but stakeholders' own draft flags that **no NIS-officer review/approval step is described** for this self-certified yearly statement, which the source document itself calls out as a gap. | Reconciliation / governance | attested | {T1, "6. Employer yearly contributions Statement... No NIS officer review/approval step is described for this."} |
| EXP-41 | A written field manual / mandatory-field spec for the NIMS-to-Sage-Accpac CSV interface is still wanted by NIS's own discovery team — only a sample interface file has been supplied so far. | Reconciliation / GL | attested | {T5, Documents Requirements Register, item 43, remark: "Sample interface file present; field MANUAL / mandatory-field spec still pending (Finance 17-Jun)"} — corroborates `02_gap_ledger.md` item 1 (Sage Accpac CSV gap). |

### Journey F — Contributor / employer self-service & notifications

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-42 | Contributors should be able to view their full contribution history in the portal, replacing OCCS, with both a summary (by year) and detailed (per-payment) view. | Self-service | attested | {T5, Discovery Questions Register, "Contributions Portal — Contribution History Contributor View" (status: Confirmed — a settled intent, still worth logging as the driving expectation)} |
| EXP-43 | Employers should be able to view their own employees' individual contribution records online — but the exact privacy boundary (aggregate-only vs. full record, and whether an employer can download an individual employee's full record) is wanted as a formally defined rule; only partially discussed so far. | Self-service | attested | {T5, Discovery Questions Register, "Contribution History Employer View" (Confirmed) and "Privacy Employer Access to Contribution Data" (Partial)} |
| EXP-44 | The expected latency between a cashier batch being posted at end-of-day and the contribution record becoming visible in the contributor's portal view is wanted as a defined, communicated figure — not yet confirmed. | Self-service | attested | {T5, Discovery Questions Register, "Contributions Portal — End-of-Day Batch Latency" (status: Open)} |
| EXP-45 | A migration/communication plan is wanted for transitioning existing OCCS users to the new portal, including how many contributors actively use OCCS today — neither figure nor plan exists yet. | Self-service / migration | attested | {T5, Discovery Questions Register, "OCCS Migration & User Volumes" (status: Open)} |
| EXP-46 | A notification/reminder system for contributions is wanted with defined channels (email, SMS, in-app), timing before due date, frequency, and opt-out rules; only the channel set (email + in-app) has been confirmed so far — the rest is deferred to a dedicated design session. | Self-service / notifications | attested | {T5, Discovery Questions Register, "Notifications Contributions & Reminders" (status: Partial)} |

### Journey G — Historical rate/ceiling data handling (cross-references the open ceiling contradictions)

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-47 | The system must apply the historical rate/ceiling that was in effect for the specific contribution period being paid — not the current rate — for any backdated or late schedule; this is stated as a settled design requirement in two independent intent sources. | Rate/ceiling handling | attested | {T2, "6. Historical Rate Table... backdated schedules must use the rate in effect for that period, not the current rate"; T5, Discovery Questions Register, "Historical Rate Tables" (status: Confirmed): "system applies the rate that was in effect for the contribution period being paid"} |
| EXP-48 | **CRITICAL open item per the discovery team's own Gap Register:** the NIS User Guide v6.3 (2013) references a possible second, lower contribution-rate band (7.8% employer / 5.2% employee = 13% total) for earnings below GYD 50,000/month, alongside the 8.4%/5.6% band shown as current in the historical rate table. NIS Finance and Records must confirm whether the lower band is still active; if so, the calculation engine needs to support two bands per schedule, not one flat rate — currently unresolved. | Rate/ceiling handling | attested | {T2, "Open Item — Rate Band Confirmation... CRITICAL (per Gap Register)"} |
| EXP-49 | **Third and fourth distinct ceiling figures found in intent material, not resolved here — flagged for the Arbiter/Weaver alongside the already-open `XREF-1`/`C-2`:** the Discovery Questions Register records the insurable-earnings ceiling as **"$220,000/$50,769"**, sourced to "NIS User Guide v6.3 + Session 2" and marked **Confirmed** (with the further note that whether a *minimum* exists was not confirmed) — the same $220,000 figure already in tension with the certified contributions rate table's $280,000 (see `02_contradictions.md` XREF-1) and the Benefits Payable Booklet. This is an **intent-side** attestation of $220,000 as "confirmed," independent of the Benefits Booklet, and is new information for whoever resolves the ceiling question. | Rate/ceiling handling | attested | {T5, Discovery Questions Register, "Contributions Calculations — Insurable Earnings Rules" (status: Partial): "Ceiling ($220,000/$50,769) confirmed (NIS User Guide v6.3 + Session 2): system caps insurable earnings at the ceiling..."} |
| EXP-50 | A documented interest-calculation formula and historical rate table (beyond the raw values list) is still wanted by NIS's own discovery/documents-tracking process — logged twice as outstanding in the Documents Requirements Register. | Rate/ceiling handling | attested | {T5, Documents Requirements Register remarks: "documented interest formula + historical rate table still MISSING (overlaps S14 DMU)" (×2 entries)} |

---

## Part 2 — External signal (NIS Guyana's own published channels only)

Tier `review` for every row. Capture date 2026-07-09 for all. No third-party source used.

| id | signal (current-system issue) | corroborates (intent id, if any) | {url} | capture date |
|---|---|---|---|---|
| SIG-01 | The NIS public FAQ states the current insurable-income ceiling as **"$59,262.00... and $256,800.00"** (weekly/monthly) — a **third** distinct ceiling figure, differing both from the `information_on_contributions` page's $280,000/$64,615 and from the Benefits Payable Booklet's $220,000 already flagged in `02_contradictions.md` (`C-2`, `XREF-1`). | C-2 / XREF-1 (already-open contradiction — this adds a further data point, not a resolution) | {https://www.nis.org.gy/faq} | 2026-07-09 |
| SIG-02 | The Electronic Schedule Submission portal's own published minimum requirements specify legacy software: "Microsoft Windows XP, 7, 8 or 10," "Microsoft Office 2007 or higher," and only two named browsers, plus a physical "Document Printer with A4 Paper" — NIS's own channel signals an aging electronic-submission channel. | EXP-07, EXP-12 (electronic-upload/portal-entry modernization items) | {https://esched.nis.org.gy/content/minimun-requirements-online-submission} | 2026-07-09 |
| SIG-03 | New employer accounts for electronic schedule submission are not active immediately: NIS's own account-creation page states "Registration will not be completed until the administrators approve the registration by confirming the information provided with that which is currently stored at NIS" — a manual, human-in-the-loop verification gate on today's "electronic" channel. | EXP-12 (file-upload vs. portal-entry decision) | {https://esched.nis.org.gy/content/how-create-account} | 2026-07-09 |
| SIG-04 | NIS's own GTT Mobile Money page states self-employed contributors' payments will be "reflected on our system within one week" of a mobile payment — a published, NIS-acknowledged latency between payment and system visibility. | EXP-44 (end-of-day batch latency, still Open in discovery) | {https://www.nis.org.gy/node/1453} | 2026-07-09 |
| SIG-05 | The same page states that even after a digital GTT Mobile Money payment, "your receipt from NIS can be uplifted at the office" — a physical office visit is still required to obtain proof of a digital payment. | EXP-24 (VC/SE fully-digital payment confirmation intent) — direct friction against a "confirm & submit, all-digital" vision | {https://www.nis.org.gy/node/1453} | 2026-07-09 |
| SIG-06 | The NIS FAQ states an employer "must be remitting via the Electronic Schedule System in order to receive a second Compliance Certificate" — i.e., today's compliance-certificate process itself creates pressure toward electronic remittance, which is directly relevant to the still-open "file upload vs. portal entry" management decision. | EXP-12 | {https://www.nis.org.gy/faq} | 2026-07-09 |

---

## Notable cross-references for the Arbiter / Weaver (not resolved here)

- **Ceiling figure now has at least four values in play across the corpus and its intent/external
  penumbra:** $280,000 (certified as-is, `BR-7`/`DE-14`, `02_certified.md`), $220,000 (Benefits
  Payable Booklet, `benefits.C-1`), $220,000 again but independently "confirmed" per an intent-side
  discovery answer citing "NIS User Guide v6.3 + Session 2" (`EXP-49` above), and $256,800 (NIS's own
  public FAQ, `SIG-01`). None of this is resolved by the Listener — flagged for whoever next revisits
  the ceiling question (Weaver, per the Auditor's note in `02_contradictions.md`).
- **Interest/penalty rate tension:** the certified as-is penalty is 1.63% (`BR-4`, still `NEEDS SME
  CERTIFICATION`); a discovery-session question independently frames the rate as "1% above Bank of
  Guyana overdraft rate" (`EXP-33`) — two different mental models of the same rule, neither
  reconciled here.
- **Fortnightly-schedule digitization tension:** `T2`'s screen-flow design builds a fortnightly
  electronic schedule screen; `T5`'s Discovery Questions Register instead records fortnightly as
  "manual/counter entry only NOT supported as an electronic portal submission type" (`EXP-11`). Two
  intent sources disagree with each other, not just with as-is.

## GATE — AWAITING HUMAN REVIEW

**Counts:** **50 intent items** (EXP-01 – EXP-50), clustered into 7 journeys, all cited to
`{file, locator}` and tagged `attested`; **6 external-signal items** (SIG-01 – SIG-06), all tier
`review`, all cited to NIS's own published channels only (`nis.org.gy`, `esched.nis.org.gy`) with
capture date 2026-07-09. No third-party news/blog/forum/aggregator material was used anywhere in
this pass.

**Flagged for human attention specifically:**
- `T4` (`NIS - TO BE - Self Employed - Self Declaration.pdf`) is registry-tagged `capability:
  contributions` but its actual content is a Short-Term Benefits medical-claim self-declaration
  wireframe — likely mis-tagged; no expectation drawn from it.
- `T6` (`Review of Contribution BRD - June_30_2026.docx`) is a genuine discovery meeting transcript
  living in the registry's non-excluded Meeting Transcripts folder but was **not** given its own row
  in `00_source_registry.md` (it was implicitly folded into the grouped "Discovery Session 1–17"
  row, which it is not one of). Flagged for a Librarian row-granularity correction, not a scope
  violation — the file itself is a legitimate, readable meeting transcript, not a BRD document.
- Three internal intent-vs-intent tensions are surfaced above (ceiling figure, interest-rate model,
  fortnightly digitization) — these are **not** contradictions between as-is sources, so they were
  not logged in `02_contradictions.md`; they are logged here because they affect how the Arbiter
  should read competing "what stakeholders want" signals in the same discovery record.
- External signal is corroboration only, per the guardrail — none of SIG-01…SIG-06 is proposed as
  as-is fact, and none should be auto-carried by the Arbiter without a human decision.

**Summary:** This pass mined four contributions-tagged intent documents (an approval-authority
matrix, a TO-BE screen-flow/calculation-logic document with two explicit in-document open-item
markers, a voluntary-contributor onboarding flow, and a mis-tagged benefits wireframe excluded from
use), one large cross-cutting discovery-questions/documents register with an explicitly-labelled
Contributions section, and one discovery meeting transcript reviewing the Contributions BRD draft —
yielding 50 cited stakeholder-intent expectation items across seven journeys (employer schedule
submission, self-employed contribution, voluntary-contributor onboarding/payment, late
payment/arrears/debt, reconciliation/GL, contributor self-service, and historical rate/ceiling
handling). External research was scoped strictly to NIS's own live website and its `esched`
sub-portal, yielding six current-system-issue signals (a third ceiling figure on the public FAQ, an
aging e-submission tech stack, a manual account-approval gate, a published one-week payment-to-system
latency, a persisting physical-office step even for digital payments, and a compliance-certificate
incentive tied to electronic remittance) — each tier `review`, each explicitly not merged into the
as-is graph. STOP for human review before Benchmarker/Arbiter proceed.
