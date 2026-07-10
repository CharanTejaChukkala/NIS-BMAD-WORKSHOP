# 01 — As-Is Extraction (Excavator) — Contributions

Capability: **contributions**. Extracted from SharePoint sources tagged `capability: contributions`,
`mode: as-is` in `outputs/00_source_registry.md`. BRDs, Blue Prints, and BMAD-output folders were not
opened, per the golden guardrail. `00 - Planning/*` items (e.g. `Feature Modules/Contributions/*`) and
every `mode: intent` row (Approval Matrix, Screen Flow, TO-BE Self-Employed Self-Declaration, Voluntary
Contributor Onboarding) were **not** extracted here — they are discovery/design artifacts, out of scope
for the as-is pass, and belong to the Listener/Benchmarker stages instead.

## Sources used (as-is, contributions)

| ID | File | Path used for extraction | Notes |
|---|---|---|---|
| D1 | FORM_CS3_updated_1.pdf (form code **CS3**) | `NIS - External/Discovery/Contributions/FORM_CS3_updated_1.pdf` | Full text-extractable, all fields read. Byte-identical duplicates also present at `10 - Client Documents/June 29 2026/FORM_CS3_updated_1.pdf`, `00 - Planning/FPD/Feature Modules/Contributions/FORM_CS3_updated_1.pdf` (intent-tagged folder), and `BMAD-NIS-Repo/Client Documents/Contributions/FORM_CS3_updated_1.pdf` (excluded mirror per Librarian). NIS-External/Discovery copy treated as canonical. |
| D2 | FORM_C100F1A_CS_R0_Statement_of_Income_Self_Employed (1).pdf (form code **C100F1A CS R0**) | `10 - Client Documents/June 29 2026/FORM_C100F1A_CS_R0_Statement_of_Income_Self_Employed (1).pdf` | Full text-extractable, all fields read. A near-identically-named form (`FORM_C100F1A_CS_R0_Statement_of_Income_Self_Employed.pdf`, no "(1)") also sits in `00 - Planning/FPD/Feature Modules/Contributions/` (intent-tagged folder, not used). **Cross-capability duplicate flag:** the *same form code* `C100F1A_CS_R0` also appears in the registry under the **registration** capability at `Discovery/Registration/Self-Employed Requirements/FORM_C100F1A_CS_R0.pdf` — same instrument filed under two capability tags. Not merged here per the "resolve entities within one mode/capability only" guardrail; flagged for the Auditor/Weaver. |
| D3 | LIST_OF_CONTRIBUTION_VALUES.TXT | `NIS - External/Discovery/Contributions/LIST_OF_CONTRIBUTION_VALUES.TXT` | Full table read: 52 dated rows, 01-JAN-1978 through the current open-ended row 01-JUL-2021–31-DEC-2026. Byte-identical duplicates at `10 - Client Documents/June 29 2026/LIST_OF_CONTRIBUTION_VALUES.TXT` and `BMAD-NIS-Repo/Client Documents/Contributions/LIST_OF_CONTRIBUTION_VALUES.TXT` (excluded mirror). NIS-External/Discovery copy treated as canonical. |
| D4 | CONTRIBUTION_DATABASE_SCHEMAS.txt | `NIS - External/Discovery/Database Schemas/Contributions/CONTRIBUTION_DATABASE_SCHEMAS.txt` | Full file read: 19 legacy 4GL/COBOL-style table definitions under the file's own header "REFERENCE FILES FOR CONTRIBUTION". Duplicate at `BMAD-NIS-Repo/Client Documents/Database Schemas/Contributions/` (excluded mirror). |
| D5 | Control file for number generation.txt | `10 - Client Documents/June 29 2026/Control file for number generation.txt` | Full file read (single table, 1 field). Duplicates at `NIS - External/Discovery/Reference Files/Updated/`, `NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/`, and two `BMAD-NIS-Repo/Client Documents/` mirrors. **Capability-boundary flag — see Process Note below.** |
| D6 | Electronic lodgement sample file.txt | `10 - Client Documents/June 29 2026/Electronic lodgement sample file.txt` | Full file read (sample records only, not exhaustive — see gap ledger). Duplicate at `NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/` and a `BMAD-NIS-Repo/Client Documents/` mirror. **Capability-boundary flag — see Process Note below.** |
| D7 | contribution schedule CSV sample file.txt | `NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/contribution schedule CSV sample file.txt` | Read (sample records only). The registry (row grouping under `10 - Client Documents/June 29 2026/`) implies a copy also sits there; that exact copy could not be independently confirmed via search in this pass — see gap ledger. Despite sitting in a Benefits/Short-Term folder, content is squarely a contributions artifact (employer schedule electronic-submission data), so it is used here without a capability-boundary flag, only a location/duplication flag. |

**Not located — see gap ledger:** `sample CSV file for Sage Accpac.csv` (registry: as-is, data-model,
contributions, med confidence) could not be found via repeated SharePoint search/read attempts in this
pass. No fact below rests on it.

## Process note — two sources flagged as possibly mis-scoped capability

Per the task's explicit instruction to flag content that reads as debt-management/compliance (or, as
found here, other adjacent capabilities) rather than contribution calculation/collection itself:

- **D5 (Control file for number generation.txt)** contains a single legacy table, `TB_NEXT_NEWNO`, whose
  only field is `NEXT_EMPLOYEE_NO` — a sequence/control record for generating the next employee
  (registration) number. This is a **Registration**-capability concern (NIS number issuance), not a
  contribution-calculation or collection concern. The registry filed it under `capability: contributions`;
  recorded here as instructed, but flagged for a possible capability re-tag rather than folded into the
  contributions rule set as a substantive fact.
- **D6 (Electronic lodgement sample file.txt)** is an Originator/Info/Record (`O`/`I`/`R`) formatted file
  for **direct bank lodgement of pension payments** (e.g. `RB,PENS,GYD,CREDIT` — Records Branch, Pension
  scheme code, currency, credit transaction) — a **Benefits disbursement** mechanism (paying benefits out
  to bank accounts), not a contribution-collection mechanism (money coming in from employers/self-employed).
  The registry filed it under `capability: contributions`; recorded here as instructed, but flagged for a
  possible capability re-tag (or cross-cutting "Payments" designation) rather than treated as core
  contributions-collection substance.

Both items are represented below as DataEntity/Process nodes (so no fact is lost), each explicitly tagged
`flag: capability-boundary` for the Auditor and human gate to resolve, per the run instructions.

## Note for the Auditor — insurable-earnings-ceiling effective date

D3 (`LIST_OF_CONTRIBUTION_VALUES.TXT`) shows the ceiling of $280,000.00/month ($64,615.00/week) has been
continuously effective since **01-JAN-2020** through the table's final, open-ended row (01-JUL-2021 to
31-DEC-2026 — only the penalty percentage changed between those two rows, not the ceiling). This is an
attested as-is corpus fact. It contradicts the Scout's briefing note (`00_context.md`) that NIS's own
public website separately states the ceiling took effect "January 1, 2025" on one page vs. "January 2020"
on another. Not resolved here — flagged for the Auditor's contradiction check, consistent with the Scout's
explicit warning to expect this class of discrepancy.

## Nodes

### System / Actor / Regulation nodes

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| S-1 | System | — | Legacy contribution-records system (CN_*, TB_CONTRIB, ER_*, IP_CONT_SUM tables) | as-is | inferred | {D4, table headers} — the file itself does not name the system "NIMS"; inferred from naming-convention consistency with other corpus files (e.g. `NIMS-Tables.xlsx`) seen outside this capability's own sources. Flagged for confirmation. |
| A-1 | Actor | — | Employer / Business | as-is | attested | {D1, field 1 "Name of Employer/Business"} |
| A-2 | Actor | — | Self-Employed Person | as-is | attested | {D2, "Name of Self-employed Person"} |
| A-3 | Actor | — | N.I. Clerk (Records & Payments Dept) | as-is | attested | {D2, "FOR OFFICIAL USE ONLY ... Signature (N.I. Clerk)"} |
| A-4 | Actor | — | Records & Payments (R&P) Department | as-is | attested | {D1, footer "FORM: CS3 R & P Dept (Revised August, 2015)"} |
| A-5 | Actor | — | Bank (lodgement recipient institution) | as-is | attested | {D6, record `R,30001005,...` bank-routing-coded rows; header "BRICKDAM AND WINTER PLACE"} |
| R-1 | Regulation | — | National Insurance and Social Security Regulations (referenced, not the Act itself) | as-is | attested | {D1, field 9 declaration "...in conformity with the National Insurance and Social Security Regulations"} — specific clause/section not named in D1; cross-reference to cross-cutting D12 (Cap. 36:01 Act text) not verified from within this capability's own sources. |
| R-2 | Regulation | — | Self-employed Regulations (referenced) | as-is | attested | {D2, "in accordance with the Self-employed Regulations"} — specific clause/section not named in D2. |

### Form nodes (fields transcribed in full)

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| F-1 | Form | **CS3** | Contribution Schedule — Electronic Submission | as-is | attested | {D1, full form} |
| F-1 fields | — | — | 1. Name of Employer/Business; 2. Address of Business; 3. Registration Number; 4. Contribution Period (Month / Year); [heading] For Official Use Only; 6. "To be completed for all Employees between 16 and 59 years" — sub-fields 6.1 Earnings Class, 6.2 Number of Employees, 6.3 Actual $ (Total Earnings), 6.4 Insurable $ (Total Earnings), 6.5 Employer 8.4% (Contributions), 6.6 Employee 5.6% (Contributions), 6.7 Total (Contributions) — each broken into Monthly/Weekly/Total rows; 7. "To be completed for all Employees 60 years and over or under 16 years" — sub-fields 7.1 Earnings Class, 7.2 Number of Employees, 7.3 Actual $ (Total Earnings), 7.4 Insurable $ (Total Earnings), 7.5 Employer 1.5% (Contributions) — Monthly/Weekly/Total rows; 8. Amount Payable $; 9. Declaration ("I hereby declare that the payments made are in conformity with the National Insurance and Social Security Regulations") + "The total remittance for the year to date is $________"; 10. "The details of employees are submitted via:" tick-boxes — Diskette (Floppy Disk), Optical Disk (CD/DVD/etc.), Solid State Device (Flash Drives, etc), Other Storage Medium; 11. Signature of Employer (or Representative); 12. Date; 13. Employer's Stamp. Footer: "FORM: CS3 R & P Dept (Revised August, 2015)" | as-is | attested | {D1, full form} |
| F-2 | Form | **C100F1A CS R0** | Statement of Income — Self-Employed | as-is | attested | {D2, full form} |
| F-2 fields | — | — | Name of Self-employed Person; Type of Business; Business Address; Home Address (if different from above); National Insurance Number; Declared Income from Previous Year: $________; Certification statement ("I certify that the above statements are true...") + Signature + Date; FOR OFFICIAL USE ONLY block — Monthly National Insurance Contribution Payable: $________, Signature (N.I. Clerk), Date. Footer: "C100F1A CS R0, Revision Date: October, 2019" | as-is | attested | {D2, full form} |

### DataEntity nodes

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| DE-1 | DataEntity | CN_SCHED_DETL | Contribution schedule line detail (monthly) | as-is | attested | {D4, "CN_SCHED_DETL record definition"} — fields: REGNO(6,num,key), CONTRIBUTION_YEAR(4,num), CONTRIBUTION_MONTH(2,num), SCHEDULE_NUMBER(2,num), SSN(9,char,key), CONT_AMOUNT1/2(num,2dec), WAGES_PAID1-5(num,2dec), WAGES_REPORTED(num,2dec), WEEKS_PAID(num), INS_EARN(num,2dec), AGE(num), CALC_CONT_AMOUNT1/2(num,2dec), WEEKS_CREDITED(num), WAGES_CREDITEDL(num,2dec), POSTING_STATUS(char,1), SCHEDULE_LINE(num) |
| DE-2 | DataEntity | CN_SCHED_ERRORS | Contribution schedule line-level error/exception record | as-is | attested | {D4, "CN_SCHED_ERRORS record definition"} — fields: REGNO, CONTRIBUTION_YEAR, CONTRIBUTION_MONTH, SCHEDULE_NUMBER, FREQUENCY(char,1), SSN(key), FIRST_NAME(15), SURNAME(20,key), ERROR_TYPE_CODE(char,1), DATE_OF_PERIOD1-5(char,8 each), WAGES_PERIOD1-5(char,10 each), EMPLOYEE_CONT_AMOUNT(char,10), EMPLOYER_CONT_AMOUNT(char,10), WKS_PAID(char,1) |
| DE-3 | DataEntity | CN_SCHED_FORTNIGHT_DETL / CN_SCHED_MTH_DETAIL / CN_SCHED_WK_DETAIL | Contribution schedule line detail by pay-frequency (fortnightly / monthly / weekly variants) | as-is | attested | {D4, three record definitions — field lists identical in structure to DE-1 (CN_SCHED_DETL): REGNO, CONTRIBUTION_YEAR, CONTRIBUTION_MONTH, SCHEDULE_NUMBER, SSN, CONT_AMOUNT1/2, WAGES_PAID1-5, WAGES_REPORTED, WEEKS_PAID, INS_EARN, AGE, CALC_CONT_AMOUNT1/2, WEEKS_CREDITED, WAGES_CREDITEDL, POSTING_STATUS, SCHEDULE_LINE} |
| DE-4 | DataEntity | CN_SCHED_FORTNIGHT_HEAD / CN_SCHED_MTH_HEAD / CN_SCHED_WK_HEAD | Contribution schedule header by pay-frequency (fortnightly / monthly / weekly variants) | as-is | attested | {D4, three record definitions} — shared field set: REGNO, CONTRIBUTION_YEAR, CONTRIBUTION_MONTH, SCHEDULE_NUMBER, CONTRIBUTION_AMOUNT, WAGES_REPORTED, WAGES_REPORTED_CALC, WAGES_OTHER, WAGES_OTHER_CALC, STATUS, POSTING_STATUS, NUMBER_EMPLOYED, NUMBER_EMPLOYED_CALC, ENTERED_BY, VERIFIED_BY, DATE_OF_ENTRY, DATE_OF_VERIFICATION, VERIFY_STATUS, DATE_PERIOD_START/END, FREQUENCY, NUMBER_OTHER, NUMBER_OTHER_CALC, INS_EARN, INS_EARN_CALC, INS_OTHER, INS_OTHER_CALC, CONTRIB, CONTRIB_CALC, CONTRIB_OTHER, CONTRIB_OTHER_CALC, WEEK_NUMBER, MODIFIED_BY, DATE_OF_MODIFICATION (plus variant-specific FROM/TO_MONTH_PERIOD, MISC_FIELD1, DATE_OF_WK1-5) |
| DE-5 | DataEntity | CN_WAGE_EQUIV | Contribution wage-equivalence query/adjustment record | as-is | attested | {D4, "CN_WAGE_EQUIV record definition"} — fields: QUERYNO(key), SSN(key), FIRST_NAME(key), SURNAME(key), ALIAS_NAME, MIDDLE_NAME, SEX, ADDRESS(key), ADDRESS_1, REGNO(key), DATE_OF_ENTRY, ENTERED_BY, TIME_STAMP, MODIFIED_BY, VERIFIED_BY, VERIFY_STATUS, DATE_OF_VERIFICATION, DATE_OF_BIRTH, YEAR, GROUP1-11, TOTAL_WEEKS, ANNUAL_EQUIV, DATE_OF_MODIFICATION, UPLOAD_STATUS, REMARKS, EMP_WORKS_NO |
| DE-6 | DataEntity | ER_PMT_HIST | Employer contribution payment history | as-is | attested | {D4, "ER_PMT_HIST record definition"} — fields: REGNO(key), CONTRIBUTION_YEAR(key), CONTRIBUTION_MONTH, CONTRIBUTION_PAYMENT, SCHEME_CODE, DATE_CONT_PAYMENT(key), WAGES_REPORTED, PAYMENT_TYPE, BANK_CODE, CHEQUE_NUMBER_A, RECEIPT_REFERENCE(key), DATE_POSTED, PENALTY_PAYMENT, NIL_CODE, NUMBER_EMPLOYED, INITIALS, REMARK_CODE |
| DE-7 | DataEntity | ER_RECON_STAT | Employer month-by-month reconciliation status flags | as-is | attested | {D4, "ER_RECON_STAT record definition"} — fields: REGNO(key), CONTRIBUTION_YEAR(key), PMT1-12(char,1 each), CONT1-12(char,1 each), RECON(char,1) |
| DE-8 | DataEntity | ER_RECON_SUM | Employer annual contribution/penalty/refund reconciliation summary | as-is | attested | {D4, "ER_RECON_SUM record definition"} — fields: REGNO(key), CONTRIBUTION_YEAR(key), CONTRIBUTION_MONTH, CONTRIBUTION_LIABILITY, CONTRIBUTION_PAYMENT, CONT_RECON_STATUS, DATE_CONT_PAYMENT, PENALTY_LIABILITY, PENALTY_PAYMENT, PEN_RECON_STATUS, DATE_PEN_PAYMENT, REFUND_PAYMENT, DATE_REFUND_PAYMENT, NIL_CODE |
| DE-9 | DataEntity | IP_CONT_SUM | Insured person annual contribution summary | as-is | attested | {D4, "IP_CONT_SUM record definition"} — fields: SSN(key), CONTRIBUTION_YEAR(key), REGNO(key), WEEKS_PAID, WEEKS_CREDITED, ANNUAL_WAGES_PAID, ANNUAL_WAGES_CREDITED, ANNUAL_CONT1/2, ANNUAL_CALC_CONT1/2 |
| DE-10 | DataEntity | OTH_PMT_HIST | Other (non-employer, e.g. voluntary/self-employed) contribution payment history | as-is | attested | {D4, "OTH_PMT_HIST record definition"} — fields: PAYEE_NUMBER(key), CONTRIBUTION_YEAR(key), CONTRIBUTION_MONTH, CONTRIBUTION_PAYMENT, SCHEME_CODE, DATE_CONT_PAYMENT(key), WAGES_REPORTED, PAYMENT_TYPE, BANK_CODE, CHEQUE_NUMBER_A, RECEIPT_REFERENCE(key), DATE_POSTED, PENALTY_PAYMENT, NIL_CODE, INITIALS, REMARK_CODE, NAME, PAY_TYPE(key) |
| DE-11 | DataEntity | TB_CONTRIB | Contribution rate/ceiling/penalty rate table (system lookup) | as-is | attested | {D4, "TB_CONTRIB record definition"} — fields: DATE_START_EFFECTIVE(key), DATE_END_EFFECTIVE, EMPLOYER_PERCENT_STD, EMPLOYEE_PERCENT_STD, EMPLOYER_PERCENT_SPEC, EMPLOYEE_PERCENT_SPEC, CONTRIBUTION_CEILING_MONTHLY, CONTRIBUTION_CEILING_WEEKLY, ROUNDING_AMOUNT, SECTOR_CODE, SE_PERCENT_STD, SE_PERCENT_SPEC, KEY_LINK(key), FIRST_PENALTY_PERCENT, NEXT_PENALTY_PERCENT, SE_CONTRIB_CEILING_MTH, SE_CONTRIB_CEILING_WK. This is the system table that D3 (`LIST_OF_CONTRIBUTION_VALUES.TXT`) is a printed extract of — see BR nodes below. |
| DE-12 | DataEntity | TB_MONTH_WEEKS / TB_WEEKS_IN_MONTH / TB_WEEK_DATES | Calendar/week-numbering reference tables used for weekly contribution period calculation | as-is | attested | {D4, three record definitions} — TB_MONTH_WEEKS: YEAR(key), MONTH, DATE_1-5_MONDAY; TB_WEEKS_IN_MONTH: YEAR(key), MONTH, TOTAL_WEEKS; TB_WEEK_DATES: DATE_WEEK_END(key), MONTH, WEEK_NUMBER |
| DE-13 | DataEntity | TB_WAGE_EQUIV | Wage-equivalence conversion table (old vs. new insurable-earnings bands) | as-is | attested | {D4, "TB_WAGE_EQUIV record definition"} — fields: DATE_PERIOD_START(key), DATE_PERIOD_END, OLD_MTHLY_INSURABLE, OLD_WKLY_INSURABLE, NEW_MTHLY_INSURABLE, NEW_WKLY_INSURABLE |
| DE-14 | DataEntity | — | Historical Contribution Rate & Ceiling Table (printed extract of TB_CONTRIB) | as-is | attested | {D3, full 52-row table, 01-JAN-1978 to 31-DEC-2026} — columns: Date Start Effective, Date End Effective, Contribution Ceiling Monthly, Contribution Ceiling Weekly, Employer Percent Std, Employee Percent Std, First Penalty Percent, Next Penalty Percent, Employer Percent Spec, SE Percent Std |
| DE-15 | DataEntity | TB_NEXT_NEWNO | Next-employee-number sequence/control record | as-is | attested | {D5, full file} — single field NEXT_EMPLOYEE_NO(num). **flag: capability-boundary** — see Process Note above (this is a Registration-capability numbering control, not a contribution-calculation entity). |
| DE-16 | DataEntity | — | Electronic bank lodgement file (O/I/R record format) — pension payment credit file | as-is | attested | {D6, sample records} — Originator record (`O`): originator code, routing/settlement number, organisation name, address lines, country; Info record (`I`): value date, scheme name, benefit type code (e.g. `PENS`), currency (`GYD`), transaction type (`CREDIT`), frequency code (e.g. `OOFF`), sequence number, processing date, free-text description; Receiver/detail record (`R`): bank routing code, beneficiary account number, beneficiary SSN/ID number, payee name, address lines, home country (blank if domestic). **flag: capability-boundary** — see Process Note above (this is a Benefits-disbursement file format, not a contribution-collection one). Exact field widths/boundaries not documented in-file; layout above is a best-effort read of the sample rows, not a data dictionary — logged as inferred structure in the gap ledger. |
| DE-17 | DataEntity | — | Contribution Schedule Electronic Submission data file (fixed-width sample) | as-is | inferred | {D7, sample records} — visually apparent groupings per row: Employer Registration Number (6 digits), Contribution Year+Month (6 digits, YYYYMM), Scheme/Sex code (2 chars, e.g. `MA`/`MB`), SSN (variable-length digits), Employee Surname, Employee First Name, a date (YYYYMMDD), followed by a long run of zero-padded numeric fields (wages/insurable-earnings/contribution amounts per box 6/7 of Form CS3). No data dictionary located for this file — field boundaries are a best-effort visual read, not attested to an exact byte layout; logged as a gap. This is the electronic-submission-media file referenced by F-1 (CS3) field 10 ("submitted via ... Diskette / Optical Disk / Solid State Device / Other Storage Medium"). |

### BusinessRule nodes

| id | type | name | mode | attested? | citation |
|---|---|---|---|---|---|
| BR-1 | BusinessRule | Current employed-person contribution rate (ages 16–59): Employer 8.40% + Employee 5.60% = 14.00% of insurable wages, effective 01-JUL-2021–31-DEC-2026 (latest table row; ceiling/rate unchanged since 01-JAN-2020 except penalty %) | as-is | attested | {D3, last row}; corroborated {D1, fields 6.5/6.6 "Employer 8.4% / Employee 5.6%"} |
| BR-2 | BusinessRule | Employees aged 60+ or under 16: Employer-only contribution at the "special" rate, 1.50% (current), no employee-side contribution | as-is | attested | {D1, field 7.5 "Employer 1.5%"}; corroborated {D3, last row, "Employer Percent Spec" column = 1.50%} |
| BR-3 | BusinessRule | Current self-employed contribution rate ("SE Percent Std"): 12.50% of declared income (current, effective 01-JUN-2013 onward at this value per the table's progression, unchanged through the final row) | as-is | attested | {D3, rows from 01-JUN-2013 onward, last row "SE Percent Std" = 12.50%} — corroborates the Scout's externally-sourced 12.5% figure, independently from the corpus. |
| BR-4 | BusinessRule | Current late-payment penalty rate: First Penalty Percent = Next Penalty Percent = 1.63% (current, effective 01-JUL-2021–31-DEC-2026) | as-is | attested | {D3, last row, "First/Next Penalty Percent" columns} |
| BR-5 | BusinessRule | Employer schedule/remittance submission deadline: not later than the 15th day of the month following the month to which payment relates; failure to submit by that date incurs a surcharge "in keeping with the Regulations" | as-is | attested | {D1, N.B. note at top of form} |
| BR-6 | BusinessRule | Self-employed annual income declaration deadline: statement must be submitted to NIS within 14 days after the end of each calendar year, per the Self-employed Regulations | as-is | attested | {D2, "Note" under form title} |
| BR-7 | BusinessRule | Current insurable earnings ceiling: $280,000.00 per month / $64,615.00 per week, continuously effective 01-JAN-2020 through the table's final row (31-DEC-2026) | as-is | attested | {D3, rows dated 01-JAN-2020 onward} — see Auditor note above re: contradiction with Scout's externally-sourced "effective Jan 2025" claim. |
| BR-8 | BusinessRule | Electronic schedule submission media (legacy channels): employers may submit employee contribution details via Diskette (Floppy Disk), Optical Disk (CD/DVD/etc.), Solid State Device (Flash Drives, etc.), or "Other Storage Medium" | as-is | attested | {D1, field 10} |
| BR-9 | BusinessRule | Contribution rate/ceiling/penalty parameters have changed on 52 distinct dated occasions from 01-JAN-1978 through the current row (01-JUL-2021–31-DEC-2026); ceiling and both standard rates move together historically, but penalty percentages and the "Employer Percent Spec" (out-of-band-age rate) have moved independently and at different dates | as-is | attested | {D3, full 52-row table} |
| BR-10 | BusinessRule | Self-employed monthly contribution amount is calculated and certified by an N.I. Clerk against the declared income, not self-assessed by the self-employed person | as-is | attested | {D2, "FOR OFFICIAL USE ONLY ... Monthly National Insurance Contribution Payable ... Signature (N.I. Clerk)"} |

### Process nodes

| id | type | name | mode | attested? | citation |
|---|---|---|---|---|---|
| P-1 | Process | Employer monthly contribution schedule submission (Form CS3, triplicate, by 15th of following month, via electronic or physical media) | as-is | attested | {D1, full form} |
| P-2 | Process | Self-employed annual statement-of-income declaration and monthly contribution assessment (Form C100F1A CS R0, within 14 days of calendar year end, N.I. Clerk certifies payable amount) | as-is | attested | {D2, full form} |
| P-3 | Process | Bank lodgement of pension payments (O/I/R record file to bank) | as-is | attested | {D6, full sample} — **flag: capability-boundary**, see Process Note above; this is a benefit-disbursement process, retained here only because the registry filed its source under contributions. |

## Edges

- A-1 (Employer) --completes--> F-1 (CS3)
- A-2 (Self-Employed Person) --completes--> F-2 (C100F1A CS R0)
- A-3 (N.I. Clerk) --certifies--> F-2 (C100F1A CS R0), BR-10
- A-4 (R&P Dept) --owns--> F-1 (CS3)
- A-5 (Bank) --receives--> DE-16 (bank lodgement file)
- F-1 (CS3) --governedBy--> R-1 (NIS & SS Regulations)
- F-2 (C100F1A CS R0) --governedBy--> R-2 (Self-employed Regulations)
- F-1 (CS3) --hasRule--> BR-1, BR-2, BR-4, BR-5, BR-8
- F-2 (C100F1A CS R0) --hasRule--> BR-3, BR-6, BR-10
- P-1 --produces--> F-1 (CS3), DE-17 (electronic submission file)
- P-2 --produces--> F-2 (C100F1A CS R0)
- P-3 --produces--> DE-16 (bank lodgement file)
- BR-1/BR-2/BR-3/BR-4/BR-7 --sourcedFrom--> DE-11 (TB_CONTRIB) via DE-14 (printed extract, D3)
- P-1 --recordedIn--> DE-1 (CN_SCHED_DETL), DE-2 (CN_SCHED_ERRORS), DE-3 (frequency-variant detail), DE-4 (frequency-variant header)
- Employer payment history --recordedIn--> DE-6 (ER_PMT_HIST), DE-7 (ER_RECON_STAT), DE-8 (ER_RECON_SUM)
- Self-employed/other payment history --recordedIn--> DE-10 (OTH_PMT_HIST)
- Insured-person annual totals --recordedIn--> DE-9 (IP_CONT_SUM)
- DE-1/DE-3 (schedule detail) --uses--> DE-12 (calendar/week reference tables) for weekly-period calculation
- DE-15 (TB_NEXT_NEWNO) --flag: capability-boundary--> (Registration capability, not contributions)
- DE-16 (bank lodgement file) --flag: capability-boundary--> (Benefits-disbursement capability, not contributions)
- S-1 (legacy contribution system, inferred) --persists--> DE-1..DE-14

```json
{
  "capability": "contributions",
  "generated_by": "Excavator",
  "sources": [
    {"id": "D1", "file": "FORM_CS3_updated_1.pdf", "form_code": "CS3", "path": "NIS - External/Discovery/Contributions/FORM_CS3_updated_1.pdf"},
    {"id": "D2", "file": "FORM_C100F1A_CS_R0_Statement_of_Income_Self_Employed (1).pdf", "form_code": "C100F1A CS R0", "path": "10 - Client Documents/June 29 2026/FORM_C100F1A_CS_R0_Statement_of_Income_Self_Employed (1).pdf", "flag": "same form code also filed under registration capability elsewhere in registry"},
    {"id": "D3", "file": "LIST_OF_CONTRIBUTION_VALUES.TXT", "path": "NIS - External/Discovery/Contributions/LIST_OF_CONTRIBUTION_VALUES.TXT"},
    {"id": "D4", "file": "CONTRIBUTION_DATABASE_SCHEMAS.txt", "path": "NIS - External/Discovery/Database Schemas/Contributions/CONTRIBUTION_DATABASE_SCHEMAS.txt"},
    {"id": "D5", "file": "Control file for number generation.txt", "path": "10 - Client Documents/June 29 2026/Control file for number generation.txt", "flag": "capability-boundary - reads as Registration, not Contributions"},
    {"id": "D6", "file": "Electronic lodgement sample file.txt", "path": "10 - Client Documents/June 29 2026/Electronic lodgement sample file.txt", "flag": "capability-boundary - reads as Benefits disbursement, not Contributions"},
    {"id": "D7", "file": "contribution schedule CSV sample file.txt", "path": "NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/contribution schedule CSV sample file.txt", "flag": "location duplication unconfirmed - see gap ledger"}
  ],
  "nodes": [
    {"id": "S-1", "type": "System", "name": "Legacy contribution-records system (CN_*, TB_CONTRIB, ER_*, IP_CONT_SUM tables)", "mode": "as-is", "attested": false, "citation": {"file": "D4", "locator": "table headers"}},
    {"id": "A-1", "type": "Actor", "name": "Employer / Business", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "field 1"}},
    {"id": "A-2", "type": "Actor", "name": "Self-Employed Person", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "Name of Self-employed Person"}},
    {"id": "A-3", "type": "Actor", "name": "N.I. Clerk", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "Signature (N.I. Clerk)"}},
    {"id": "A-4", "type": "Actor", "name": "Records & Payments (R&P) Department", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "footer"}},
    {"id": "A-5", "type": "Actor", "name": "Bank (lodgement recipient institution)", "mode": "as-is", "attested": true, "citation": {"file": "D6", "locator": "R record rows"}},
    {"id": "R-1", "type": "Regulation", "name": "National Insurance and Social Security Regulations (referenced)", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "field 9 declaration"}},
    {"id": "R-2", "type": "Regulation", "name": "Self-employed Regulations (referenced)", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "Note under title"}},
    {"id": "F-1", "type": "Form", "code": "CS3", "name": "Contribution Schedule - Electronic Submission", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "full form"}},
    {"id": "F-2", "type": "Form", "code": "C100F1A CS R0", "name": "Statement of Income - Self-Employed", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "full form"}},
    {"id": "DE-1", "type": "DataEntity", "code": "CN_SCHED_DETL", "name": "Contribution schedule line detail (monthly)", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "CN_SCHED_DETL"}},
    {"id": "DE-2", "type": "DataEntity", "code": "CN_SCHED_ERRORS", "name": "Contribution schedule line-level error record", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "CN_SCHED_ERRORS"}},
    {"id": "DE-3", "type": "DataEntity", "code": "CN_SCHED_FORTNIGHT_DETL / CN_SCHED_MTH_DETAIL / CN_SCHED_WK_DETAIL", "name": "Contribution schedule detail by pay-frequency", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "three record definitions"}},
    {"id": "DE-4", "type": "DataEntity", "code": "CN_SCHED_FORTNIGHT_HEAD / CN_SCHED_MTH_HEAD / CN_SCHED_WK_HEAD", "name": "Contribution schedule header by pay-frequency", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "three record definitions"}},
    {"id": "DE-5", "type": "DataEntity", "code": "CN_WAGE_EQUIV", "name": "Contribution wage-equivalence query/adjustment record", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "CN_WAGE_EQUIV"}},
    {"id": "DE-6", "type": "DataEntity", "code": "ER_PMT_HIST", "name": "Employer contribution payment history", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "ER_PMT_HIST"}},
    {"id": "DE-7", "type": "DataEntity", "code": "ER_RECON_STAT", "name": "Employer reconciliation status flags", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "ER_RECON_STAT"}},
    {"id": "DE-8", "type": "DataEntity", "code": "ER_RECON_SUM", "name": "Employer annual reconciliation summary", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "ER_RECON_SUM"}},
    {"id": "DE-9", "type": "DataEntity", "code": "IP_CONT_SUM", "name": "Insured person annual contribution summary", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "IP_CONT_SUM"}},
    {"id": "DE-10", "type": "DataEntity", "code": "OTH_PMT_HIST", "name": "Other/self-employed contribution payment history", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "OTH_PMT_HIST"}},
    {"id": "DE-11", "type": "DataEntity", "code": "TB_CONTRIB", "name": "Contribution rate/ceiling/penalty rate table", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "TB_CONTRIB"}},
    {"id": "DE-12", "type": "DataEntity", "code": "TB_MONTH_WEEKS / TB_WEEKS_IN_MONTH / TB_WEEK_DATES", "name": "Calendar/week-numbering reference tables", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "three record definitions"}},
    {"id": "DE-13", "type": "DataEntity", "code": "TB_WAGE_EQUIV", "name": "Wage-equivalence conversion table", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "TB_WAGE_EQUIV"}},
    {"id": "DE-14", "type": "DataEntity", "name": "Historical Contribution Rate & Ceiling Table (printed extract of TB_CONTRIB)", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "full 52-row table"}},
    {"id": "DE-15", "type": "DataEntity", "code": "TB_NEXT_NEWNO", "name": "Next-employee-number sequence/control record", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "full file"}, "flag": "capability-boundary"},
    {"id": "DE-16", "type": "DataEntity", "name": "Electronic bank lodgement file (O/I/R record format)", "mode": "as-is", "attested": true, "citation": {"file": "D6", "locator": "sample records"}, "flag": "capability-boundary"},
    {"id": "DE-17", "type": "DataEntity", "name": "Contribution Schedule Electronic Submission data file (fixed-width sample)", "mode": "as-is", "attested": false, "citation": {"file": "D7", "locator": "sample records"}},
    {"id": "BR-1", "type": "BusinessRule", "name": "Current employed-person rate: 8.40% employer + 5.60% employee = 14.00%, effective 01-JUL-2021-31-DEC-2026", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "last row"}},
    {"id": "BR-2", "type": "BusinessRule", "name": "Ages 60+/under 16: employer-only 'special' rate 1.50%", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "field 7.5"}},
    {"id": "BR-3", "type": "BusinessRule", "name": "Current self-employed standard rate: 12.50%", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "last row, SE Percent Std"}},
    {"id": "BR-4", "type": "BusinessRule", "name": "Current late-payment penalty rate: 1.63% first and next", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "last row"}},
    {"id": "BR-5", "type": "BusinessRule", "name": "Employer schedule/remittance deadline: 15th of following month; surcharge on failure", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "N.B. note"}},
    {"id": "BR-6", "type": "BusinessRule", "name": "Self-employed income declaration deadline: 14 days after calendar year end", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "Note under title"}},
    {"id": "BR-7", "type": "BusinessRule", "name": "Current insurable earnings ceiling: $280,000/month, $64,615/week, effective since 01-JAN-2020", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "rows from 01-JAN-2020"}},
    {"id": "BR-8", "type": "BusinessRule", "name": "Electronic submission media: diskette, optical disk, solid state device, other storage medium", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "field 10"}},
    {"id": "BR-9", "type": "BusinessRule", "name": "52 dated rate/ceiling/penalty changes 1978-2026; ceiling/standard rates move together, penalty/spec rate move independently", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "full table"}},
    {"id": "BR-10", "type": "BusinessRule", "name": "Self-employed monthly contribution calculated/certified by N.I. Clerk, not self-assessed", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "Official Use Only block"}},
    {"id": "P-1", "type": "Process", "name": "Employer monthly contribution schedule submission (CS3)", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "full form"}},
    {"id": "P-2", "type": "Process", "name": "Self-employed annual income declaration and contribution assessment (C100F1A CS R0)", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "full form"}},
    {"id": "P-3", "type": "Process", "name": "Bank lodgement of pension payments (O/I/R record file)", "mode": "as-is", "attested": true, "citation": {"file": "D6", "locator": "full sample"}, "flag": "capability-boundary"}
  ],
  "edges": [
    {"from": "A-1", "to": "F-1", "type": "completes"},
    {"from": "A-2", "to": "F-2", "type": "completes"},
    {"from": "A-3", "to": "F-2", "type": "certifies"},
    {"from": "A-3", "to": "BR-10", "type": "certifies"},
    {"from": "A-4", "to": "F-1", "type": "owns"},
    {"from": "A-5", "to": "DE-16", "type": "receives"},
    {"from": "F-1", "to": "R-1", "type": "governedBy"},
    {"from": "F-2", "to": "R-2", "type": "governedBy"},
    {"from": "F-1", "to": "BR-1", "type": "hasRule"},
    {"from": "F-1", "to": "BR-2", "type": "hasRule"},
    {"from": "F-1", "to": "BR-4", "type": "hasRule"},
    {"from": "F-1", "to": "BR-5", "type": "hasRule"},
    {"from": "F-1", "to": "BR-8", "type": "hasRule"},
    {"from": "F-2", "to": "BR-3", "type": "hasRule"},
    {"from": "F-2", "to": "BR-6", "type": "hasRule"},
    {"from": "F-2", "to": "BR-10", "type": "hasRule"},
    {"from": "P-1", "to": "F-1", "type": "produces"},
    {"from": "P-1", "to": "DE-17", "type": "produces"},
    {"from": "P-2", "to": "F-2", "type": "produces"},
    {"from": "P-3", "to": "DE-16", "type": "produces"},
    {"from": "BR-1", "to": "DE-11", "type": "sourcedFrom", "via": "DE-14"},
    {"from": "BR-7", "to": "DE-11", "type": "sourcedFrom", "via": "DE-14"},
    {"from": "P-1", "to": "DE-1", "type": "recordedIn"},
    {"from": "P-1", "to": "DE-2", "type": "recordedIn"},
    {"from": "P-1", "to": "DE-3", "type": "recordedIn"},
    {"from": "P-1", "to": "DE-4", "type": "recordedIn"},
    {"from": "P-1", "to": "DE-6", "type": "recordedIn"},
    {"from": "P-1", "to": "DE-7", "type": "recordedIn"},
    {"from": "P-1", "to": "DE-8", "type": "recordedIn"},
    {"from": "P-2", "to": "DE-10", "type": "recordedIn"},
    {"from": "P-2", "to": "DE-9", "type": "recordedIn"},
    {"from": "DE-1", "to": "DE-12", "type": "uses"},
    {"from": "S-1", "to": "DE-1", "type": "persists"},
    {"from": "S-1", "to": "DE-14", "type": "persists"}
  ]
}
```

## GATE — AWAITING HUMAN REVIEW

**Inferred / lower-confidence items requiring sign-off before the Auditor runs:**

- **S-1** (legacy system name "NIMS" for the CN_*/TB_*/ER_*/IP_* tables) — `inferred`, not attested within
  this capability's own sources. Needs confirmation before being carried as fact.
- **DE-17** (fixed-width layout of `contribution schedule CSV sample file.txt`) — `inferred` field
  boundaries from visual inspection only; no data dictionary found. High-stakes if this file format is
  still used operationally — flag for SME confirmation.
- **DE-16** (O/I/R bank lodgement file field layout) — attested that the sample exists and its record-type
  structure, but exact byte/field boundaries beyond what the sample rows show are not documented; treat
  field-level detail as best-effort, not a verified spec.

**Capability-boundary items flagged for human/Librarian decision (not treated as failures, per instructions):**

- **D5 / DE-15** (`Control file for number generation.txt` / `TB_NEXT_NEWNO`) — reads as a Registration
  numbering-control artifact, not a contributions-calculation/collection artifact.
- **D6 / DE-16 / P-3** (`Electronic lodgement sample file.txt`) — reads as a Benefits-disbursement
  (pension payment bank lodgement) artifact, not a contributions-collection artifact.

**Cross-capability duplicate flagged for the Weaver (not resolved here, per guardrail):**

- Form code **C100F1A CS R0** ("Statement of Income — Self-Employed") is filed under both `contributions`
  (this document, D2) and `registration` (registry path `Discovery/Registration/Self-Employed
  Requirements/FORM_C100F1A_CS_R0.pdf`). Not merged across capabilities here — flagged for the Weaver's
  canonical-entity-registry pass at the end of the pipeline.

**Gaps:** 1 source not located (`sample CSV file for Sage Accpac.csv`) plus several partial-read/
unconfirmed-duplicate items — see `outputs/contributions/02_gap_ledger.md`, 8 items total.

**Node/edge counts:** 7 System/Actor/Regulation nodes, 2 Form nodes (with full field transcriptions),
17 DataEntity nodes, 10 BusinessRule nodes, 3 Process nodes = **39 nodes**; **31 edges** (24 in the
narrative Edges list + json array; some narrative edges group multiple targets on one line and expand to
more than one json edge — see the `edges` array in the json block for the fully expanded, machine-readable
set).

**Summary:** This pass extracted the contributions capability's as-is facts from 7 readable sources (2
legacy forms — CS3 employer monthly schedule and C100F1A CS R0 self-employed income statement, both with
every field transcribed; 1 historical rate/ceiling/penalty table spanning 1978–2026; 1 legacy database
schema file yielding 17 DataEntity table definitions; and 2 sample data files of uncertain/boundary-case
scope). The core contribution-rate rule set (current 14% employed / 8.4%+5.6% split, 12.5% self-employed,
1.5% employer-only for out-of-band ages, $280,000/$64,615 ceiling since Jan 2020, 1.63% penalty) is
attested directly from the corpus and independently corroborates the Scout's externally-sourced figures,
while also surfacing a genuine contradiction (ceiling effective date) for the Auditor. Two sources were
flagged as likely mis-scoped into the contributions capability by the registry (employee-numbering control
file, pension bank-lodgement file) rather than force-fitted into the contribution-calculation rule set. One
registry-listed source (`sample CSV file for Sage Accpac.csv`) could not be located despite repeated
search attempts and is logged as a gap, not invented. Do not proceed to the Auditor until the human has
reviewed the inferred items, the two capability-boundary flags, and the cross-capability form-code
duplicate noted above.
