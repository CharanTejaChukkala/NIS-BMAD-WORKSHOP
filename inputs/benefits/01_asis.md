# 01 — As-Is Extraction (Excavator) — Benefits

Capability: **benefits**. Extracted from SharePoint sources tagged `capability: benefits`,
`mode: as-is` in `outputs/00_source_registry.md`, plus one supplementary cross-cutting
form-catalog cross-check noted explicitly where used. BRDs, Blue Prints, and BMAD-output folders
were not opened, per the golden guardrail. `00 - Planning/*` was excluded per the Librarian's
Human Gate Decision #1 (this removed `00 - Planning/FPD/Criteria of each Benefits.docx` and
`00 - Planning/Guyana Docs/Benefits Payable Booklet.pdf` from scope — a duplicate, non-excluded
copy of the Benefits Payable Booklet exists under `07 - Support Files/...` and was used instead).

## Sources used (as-is, benefits)

| ID | File | Path | Notes |
|---|---|---|---|
| D1 | MEMO - TYPES OF BENEFITS.docx | `NIS - External/Discovery/Benefits/Short-Term/MEMO - TYPES OF BENEFITS.docx` | Identical byte-for-byte content also present as `Eligibility criteria list for Short-Term benefits.docx` in the same folder tree and duplicated again under `10 - Client Documents/June 29 2026/` (both filenames) and `MAD-NIS-Repo/Client Documents/Benefits/Short-Term/` (excluded mirror). Treated as one document under two aliases. |
| D2 | LONG TERM'S BENEFIT.pptx | `NIS - External/Discovery/Benefits/Long-Term/LONG TERM'S BENEFIT.pptx` | Duplicated in `10 - Client Documents/June 29 2026/` |
| D3 | Short Term claims that can be grouped.docx | `NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/Short Term claims that can be grouped.docx` | Duplicated in `10 - Client Documents/June 29 2026/` |
| D4 | Benefits Payable Booklet.pdf | `07 - Support Files/NIS Workshop Docs/Guyana NIS Docs/Benefits Payable Booklet.pdf` | Published NIS booklet; text-extractable (no OCR needed). ~53-page document; pages 1–46 read (Introduction, Long-Term: Old Age/Invalidity/Survivors; Short-Term: Sickness/Sickness Medical Care; Industrial: Injury/Injury Medical Care/Constant Attendance). Pages covering Maternity Benefit (27–36), Disablement (46–48) and Industrial Death (49–53) **not yet read** — gap. |
| D5 | BENEFITS DATABASE SCHEMAS.txt | `NIS - External/Discovery/Database Schemas/Benefits/BENEFITS DATABASE SCHEMAS.txt` | Legacy 4GL/COBOL-style table definitions. ~40 tables present in file; a representative subset was transcribed in full below, remainder listed by name only (gap). |
| D6 | NIS Benefit Calculations.docx | `02 - Analysis and Design/Technical Analysis - Post Discovery/NIS Benefit Calculations.docx` | **FLAGGED — mixed provenance, see Process Note below.** Only sections *not* marked `[NEW]` / not citing a `BRD ...` reference number were extracted as as-is. |
| D7 | EFT Lodgement Import File Format Specification.doc | `NIS - External/Discovery/Benefits/Long-Term/Bank Lodgement/EFT Lodgement Import File Format Specification.doc` | Full spec read (3 record types) |
| D8 | FORM_P300F3_R0_Nomination_of_Person_to_Act.pdf | `NIS - External/Discovery/Benefits/Long-Term/FORM_P300F3_R0_Nomination_of_Person_to_Act.pdf` | Full text-extractable form read |
| D9 | CA1400F5 IB10 R0 - Action Sheet - Disablement.pdf | `NIS - External/Discovery/Benefits/Long-Term/CARICOM/CA1400F5 IB10 R0 - Action Sheet - Disablement.pdf` | One of 15 CA1400F CARICOM Action-Sheet/application forms in this folder; read as a representative sample. Other 14 not yet read — gap. |
| D10 | Self_Employed_Persons_Claim_for_Sickness_Benefit_Medical_Care.pdf (form code B700F1 MC R0) | `NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/Self_Employed_Persons_Claim_for_Sickness_Benefit_Medical_Care.pdf` | Full text-extractable, 4 sub-parts (a)-(d) read |

## Process note — D6 flagged for the same reason the BMAD folder was excluded

`NIS Benefit Calculations.docx` is filed under `02 - Analysis and Design/Technical Analysis -
Post Discovery/` (not a BRD/Blue Prints folder name), so the Librarian correctly did not exclude
it outright. However, on full read, roughly half its content is explicitly marked **`[NEW]`** and
cites specific BRD paragraph/requirement numbers verbatim, e.g. `NEW: BRD FR-BEN-118`, `NEW: BRD
Section 8.19, FR-BEN-130/131/132/133, BR-BEN-064/065/066`, `NEW: BRD BR-BEN-061`, and several
entries explicitly say "confirmed Session 11/12/13, Allison Hodge" (a discovery-session
confirmation, not a legacy-system fact). This is the same pattern already found and excluded for
`MAD-NIS-Repo/BMAD Output/_bmad-output/*` (registry Human Gate Decision 5A) — BRD content
repackaged into a non-BRD-named file. Per the guardrail, **no `[NEW]`/BRD-cited passage from D6
was extracted below as an as-is fact.** Only the parts of D6 that read as plain legacy reference
tables (benefit-code abbreviations, base eligibility thresholds that are independently corroborated
by D1/D2/D4) were extracted, each tagged `inferred` (single/mixed-provenance source) unless a
second, clean as-is source corroborates it (tagged `attested` with both citations). **Recommend
the human reviewer decide, at the gate, whether D6 should be reclassified/excluded corpus-wide like
the BMAD folder** — this affects every capability that might otherwise cite it (e.g. cross-cutting,
if it ever touches benefit calculation figures).

## Duplicate/contradiction flags for the Auditor

- **Insurable earnings ceiling figures disagree across sources**, corroborating the Scout's warning
  that even NIS's own numbers self-contradict: D4 (Benefits Payable Booklet) states the ceiling as
  "*$220,000.00 per month, and *$50,769.00 for weekly paid workers" with an explicit footnote "Figures
  subject to change" (D4, p.3). D6's abbreviation/config tables (excluding `[NEW]` content) state
  "GYD 280,000" monthly / "GYD 64,615" weekly, matching the Scout's Jan-2020-effective figure from
  nis.org.gy. **Not resolved here** — flagged for the Auditor as a contradiction, with D6's general
  reliability caveat above also in play.
- The percentage-based Old Age Pension formula in D4 ("Rate of Pension must not be less than 50% of
  the existing Public Service Minimum Wage, nor greater than 60% of the Average Weekly Insurable
  Earnings") differs in framing from D6's non-`[NEW]` percentage-factor description (40% base +1%
  per 50 contributions, capped 60%) — both describe the same 40%-base/60%-cap mechanic but D4 adds a
  minimum-wage floor not mentioned in D6's clean sections. Flagged for Auditor cross-check, not
  resolved here.

## Nodes

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| S-1 | System | — | National Insurance Scheme (NIS) — legacy Benefits Division system (BN_* tables) | as-is | attested | {D5, "BN_MASTER record definition"} |
| S-2 | System | — | Bank of Guyana (BoG) — daily exchange-rate source for overseas medical-care conversion | as-is | inferred | {D6, "General Terms — BoG"} |
| S-3 | System | — | EFT Bulk Import (bank lodgement channel) | as-is | attested | {D7, "Originator/Transaction/Receiver Record"} |
| R-1 | Regulation | Cap. 36:01 | National Insurance and Social Security Act, 1969 | as-is | attested | {D4, p.6 "NATIONAL INSURANCE AND SOCIAL SECURITY ACT, 1969"}; {D2, "Invalidity Benefit — Qualifying conditions"} |
| R-2 | Regulation | — | National Insurance and Social Security (Benefit) Regulations, 1969 (Regulation 2(4) — definition of "Invalid") | as-is | attested | {D4, p.10, "Note — A claim for Invalidity Benefit..."} |
| A-1 | Actor | — | Insured Person / Claimant | as-is | attested | {D4, p.3 "Introduction"} |
| A-2 | Actor | — | Employer | as-is | attested | {D4, p.20 "Employer must complete Form SB1"} |
| A-3 | Actor | — | Self-Employed Person | as-is | attested | {D4, p.21 "SB6A1 — Self-Employed Person"}; {D10, "PARTICULARS OF SELF-EMPLOYED PERSON"} |
| A-4 | Actor | — | Voluntary Contributor | as-is | attested | {D4, p.3 "Introduction — voluntary basis"} |
| A-5 | Actor | — | Benefits Officer (memo author "Rochell Chapman") | as-is | attested | {D1, "signature block"} |
| A-6 | Actor | — | NIS Medical Adviser / Medical Board / Medical Referee | as-is | attested | {D9, "Assessment of disability by Medical Referee / Board"}; {D2, "Disablement Benefit — Qualifying Conditions"} |
| A-7 | Actor | — | General Manager (GM) | as-is | attested | {D4, p.15 "the General Manager thinks reasonable"} |
| A-8 | Actor | — | NI Clerk | as-is | attested | {D10, "Signature (NI Clerk)"} |
| A-9 | Actor | — | Pensioner | as-is | attested | {D8, "PERSON NOMINATED TO ACT ... Signature of Pensioner"} |
| A-10 | Actor | — | Person Nominated to Act (P300F3 nominee) | as-is | attested | {D8, "PERSON NOMINATED TO ACT"} |
| A-11 | Actor | — | Witness | as-is | attested | {D4, p.6 "Signature of witness to mark"} |
| A-12 | Actor | — | Survivor / Dependant (Widow, Widower, Orphan, Child) | as-is | attested | {D4, p.11-13 "SURVIVORS — Entitlement"} |
| A-13 | Actor | — | System Analysis (memo addressee, D1) | as-is | attested | {D1, "TO: System Analysis"} |

### Benefit nodes

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| B-1 | Benefit | OAP | Old Age Pension | as-is | attested | {D4, p.3 "Qualifying Conditions A"}; {D2, "Old Age Benefit — Qualifying Conditions — Pension"} |
| B-2 | Benefit | OAG | Old Age Grant | as-is | attested | {D4, p.3 "Qualifying Conditions B"}; {D2, "Old Age Benefit — Qualifying Conditions — Grant"} |
| B-3 | Benefit | INP | Invalidity Pension | as-is | attested | {D4, p.7 "Qualifying Conditions (a)"}; {D2, "Invalidity Benefit — Pension"} |
| B-4 | Benefit | ING | Invalidity Grant | as-is | attested | {D4, p.7 "Qualifying Conditions (b)"}; {D2, "Invalidity Benefit — Grant"} |
| B-5 | Benefit | SUP | Survivors' Pension | as-is | attested | {D4, p.11-14 "SURVIVORS"}; {D2, "Survivor's — Pension"} |
| B-6 | Benefit | SUG | Survivors' Grant | as-is | attested | {D4, p.13 "Survivors Grant"} |
| B-7 | Benefit | DTP | Death Benefit (Industrial Death Pension) | as-is | attested | {D4, p.14 "Death Benefit"}; {D2, "Death Benefit"} |
| B-8 | Benefit | FUG | Funeral Benefit / Funeral Grant | as-is | attested | {D4, p.15 "Funeral Benefit — Qualifying Conditions"}; {D2, "Funeral Benefit"} |
| B-9 | Benefit | DSP | Disablement Pension | as-is | attested | {D2, "Disablement Benefit — Pension: 15 to 100 percent"}; {D9, "CALCULATION OF PENSION"} |
| B-10 | Benefit | DSG | Disablement Grant | as-is | attested | {D2, "Disablement Benefit — Grant: 1 to 14 percent"}; {D9, "CALCULATION OF GRANT"} |
| B-11 | Benefit | SIB | Sickness Benefit | as-is | attested | {D4, p.18-20 "SICKNESS BENEFIT"}; {D1, "Sickness Benefits"} |
| B-12 | Benefit | — | Sickness Benefit Medical Care | as-is | attested | {D4, p.23 "SICKNESS BENEFIT MEDICAL CARE"} |
| B-13 | Benefit | INB | Injury Benefit | as-is | attested | {D4, p.39-40 "INJURY BENEFIT"}; {D1, "Injury Benefit"} |
| B-14 | Benefit | IMC | Injury (Medical Care) Benefit | as-is | attested | {D4, p.42 "INJURY BENEFIT MEDICAL CARE"}; {D1, "Injury Medical Care"} |
| B-15 | Benefit | CAB | Constant Attendance Benefit | as-is | attested | {D4, p.38 "Form CAB 1"} |
| B-16 | Benefit | MAB | Maternity Benefit | as-is | attested | {D1, "Maternity Benefit"} (D4's Maternity section, p.27-36, not yet read — see gap ledger) |
| B-17 | Benefit | MAG | Maternity Grant | as-is | attested | {D1, "Maternity Grant"} |
| B-18 | Benefit | MCC | Medical Care Contributor | as-is | attested | {D1, "Medical Care Contributor"} |
| B-19 | Benefit | MCP | Medical Care Pensioner | as-is | attested | {D1, "Medical Care Pensioner"} |
| B-20 | Benefit | SCC | Spectacle Care Contributor | as-is | attested | {D1, "Spectacle Care Contributor"}; {D3, "SCC"} |
| B-21 | Benefit | SCP | Spectacle Care Pensioner | as-is | attested | {D1, "Spectacle Care Pensioner"}; {D3, "SCP"} |
| B-22 | Benefit | DCC | Dental Care Contributor | as-is | attested | {D1, "Dental Care Contributor"}; {D3, "DCC"} |
| B-23 | Benefit | DCP | Dental Care Pensioner | as-is | attested | {D1, "Dental Care Pensioner"}; {D3, "DCP"} |
| B-24 | Benefit | PAS | Provisional Assessment | as-is | attested | {D1, "Provisional Assessment"} |
| B-25 | Benefit | — | CARICOM Partial Pension (Disablement, via Action Sheet) | as-is | attested | {D9, "CARICOM SOCIAL SECURITY AGREEMENT DISABLEMENT BENEFIT"} |
| B-26 | Benefit | — | Undrawn Benefit (voucher re-issue to nominee) | as-is | inferred | {D8, "Nomination of Person to Act"} — the form implies an undrawn-benefit-collection process but the doc itself does not state eligibility rules; corroborating registry item `Application_for_Undrawn_Benefit.pdf` (refunds-appeals capability) not read here |

### BusinessRule nodes (eligibility & calculation)

| id | type | name | mode | attested? | citation |
|---|---|---|---|---|---|
| BR-1 | BusinessRule | OAP eligibility: age ≥60, ≥150 paid contributions, ≥750 total (paid+credited) contributions | as-is | attested | {D4, p.3 "Qualifying Conditions A"}; {D2, "Old Age Benefit — Pension"} |
| BR-2 | BusinessRule | OAG eligibility: age ≥60, ≥50 paid contributions (does not meet OAP threshold) | as-is | attested | {D4, p.3 "Qualifying Conditions B"} |
| BR-3 | BusinessRule | OAP rate: 40% of relevant wage + 1% per 50 contributions above 750, floor 50% of Public Service Minimum Wage, ceiling 60% of Average Weekly Insurable Earnings | as-is | attested | {D4, p.3-4 "Rate of Benefit A"} |
| BR-4 | BusinessRule | OAP calculation method: best 3 of last 5 contribution years (≥13 weeks/3 months qualifying each), average weekly insurable earnings = total earnings ÷ total contribution weeks | as-is | attested | {D4, p.3-4 "To Calculate Rate of Pension"} |
| BR-5 | BusinessRule | OAG calculation: 1/12 × Average Annual Insurable Earnings × number of 50-contribution groups (all years) | as-is | attested | {D4, p.4-5 "Old Age Grant"} |
| BR-6 | BusinessRule | Old Age claim manner: Form OAB1 + Birth Certificate + Social Security Card + National ID Card, submitted at nearest NIS office | as-is | attested | {D4, p.5 "Manner of Claiming"} |
| BR-7 | BusinessRule | Old Age payment method: Pension Order Book with 6 vouchers, monthly encashment; new book issued on submission of a Life Certificate; Grant = single voucher | as-is | attested | {D4, p.5 "Method of Payment"} |
| BR-8 | BusinessRule | INP eligibility: deemed invalid; ≥150 paid; ≥250 total contributions; age <60; not concurrently on Sickness Benefit | as-is | attested | {D4, p.7 "Qualifying Conditions 2(a)"}; {D2, "Invalidity Benefit — Pension"} |
| BR-9 | BusinessRule | ING eligibility: deemed invalid; ≥50 paid contributions; age <60 (does not meet INP threshold) | as-is | attested | {D4, p.7 "Qualifying Conditions 2(b)"}; {D2, "Invalidity Benefit — Grant"} |
| BR-10 | BusinessRule | INP rate: 30% of relevant wage + 1% per 50 contributions above 250, ceiling 60% / floor 40% of Minimum Wage; Invalidity Credits = (60 − age at invalidity) × ... [D4 gives "(60-age) multiplied" without an explicit ×25 multiplier stated; D2/D6 non-[NEW] content corroborates the ×25 factor] | as-is | attested | {D4, p.8 "Rate of Benefit"}; {D2 corroborates eligibility only, not the ×25 factor — cross-check flagged for Auditor} |
| BR-11 | BusinessRule | Invalidity claim manner: Form Inv.B1 to nearest NIS office; "Invalid" defined per Benefit Regulations 1969 Reg. 2(4) — incapable of work (not injury-related), ≥26 continuous weeks, likely permanent | as-is | attested | {D4, p.10 "Manner of Claiming" and "Note"} |
| BR-12 | BusinessRule | Survivors' Pension qualifying event: deceased was on OAP/INP, or met INP contribution conditions, or was ≥60 and would have qualified for OAP | as-is | attested | {D4, p.11 "Qualifying Conditions"} |
| BR-13 | BusinessRule | Survivors' Pension — Widow entitled if ≥45 / incapable of work / pregnant by late husband / caring for child <16 with ≥$5/week maintenance; excluded if married <6 months before death for apparent benefit-seeking | as-is | attested | {D4, p.11-12 "Entitlement (a)"} |
| BR-14 | BusinessRule | Survivors' Pension — Widower entitled if >45 / incapable of work, or caring for child <16, or no income beyond public assistance | as-is | attested | {D4, p.12 "Entitlement (b)"} |
| BR-15 | BusinessRule | Survivors' Pension — Orphan entitled if no surviving parent, <18, wholly/partly maintained by deceased, no prior-claim step-parent | as-is | attested | {D4, p.12 "Entitlement (c)"} |
| BR-16 | BusinessRule | Survivors' Pension rate schedule: Widow/Widower 50% of deceased's pension, +16⅔% per dependant (max 3), cap 100%; Orphan 33⅓%, cap 100% | as-is | attested | {D4, p.13 "SCHEDULE I"}; corroborated {D2, "Continued — Child 1/6, Orphan 1/3"} |
| BR-17 | BusinessRule | Survivors' Grant: paid if deceased had <250 contributions but ≥50 paid, and would have qualified for OAG/ING had a claim been made | as-is | attested | {D4, p.13 "Survivors Grant"} |
| BR-18 | BusinessRule | Survivors' Pension duration: Widow/Widower for life from date of death; Orphan to age 16 (extendable to 18 if apprentice/full-time student/permanently incapable) | as-is | attested | {D4, p.14 "Period For Which Pension Is Payable"} |
| BR-19 | BusinessRule | Survivors' remarriage rule: Widow's basic pension ceases on remarriage/cohabitation (dependant increases unaffected); gratuity = 52 × her basic pension paid on cessation | as-is | attested | {D4, p.14-15 "Continued"} |
| BR-20 | BusinessRule | Death Benefit (Industrial): payable as periodical payment or lump sum to dependants of an insured person who dies of a relevant workplace injury; Widow/Widower 35%, Child 11.6%, Orphan 23%/⅓ of deceased's pension | as-is | attested | {D4, p.14 "Death Benefit"} |
| BR-21 | BusinessRule | Death Benefit lump sum cap: not to exceed 100 × relevant wage, or 60 monthly minimum-pension payments, whichever applies; GM may substitute an annuity | as-is | attested | {D4, p.14 "Continued"} |
| BR-22 | BusinessRule | Funeral Benefit eligibility: deceased insured person paid ≥50 contributions, or deceased spouse of an insured person who paid ≥50 | as-is | attested | {D4, p.15 "Qualifying Conditions a/b"}; {D2, "Funeral Benefit"} |
| BR-23 | BusinessRule | Funeral Benefit payee: paid to whoever met/is liable to meet the funeral cost, not necessarily a relative | as-is | attested | {D4, p.15 "Continued"}; {D2, "Qualifying Conditions"} |
| BR-24 | BusinessRule | Funeral Benefit amount: a Grant, sum determined by the Board from time to time (no fixed statutory formula in these sources) | as-is | attested | {D4, p.15 "Continued"} |
| BR-25 | BusinessRule | Disablement Benefit: no contribution requirement; claimant must be registered, not self-employed; requires Medical Board assessment memorandum of percentage disability and fit-for-work date | as-is | attested | {D2, "Disablement Benefit — Qualifying Conditions"} |
| BR-26 | BusinessRule | Disablement percentage rounding: round to nearest multiple of 5; if already a multiple of 10, no further adjustment | as-is | attested | {D2, "Disability percentages are rounded..."} |
| BR-27 | BusinessRule | Disablement benefit type by assessed %: Grant 1–14%, Pension 15–100% | as-is | attested | {D2, "Continued — Grant/Pension split"} |
| BR-28 | BusinessRule | CARICOM Disablement Action Sheet decision: Allowed (Pension or Grant) or Disallowed, with pension rate = assessment% × weekly injury benefit, grant = 260 × assessment(decimal) × weekly injury benefit | as-is | attested | {D9, "CALCULATION OF PENSION / CALCULATION OF GRANT"} |
| BR-29 | BusinessRule | SIB eligibility: engaged in insurable employment immediately before incapacity; ≥50 total contributions since entry; ≥8 of preceding 13 contribution weeks paid | as-is | attested | {D4, p.18 "Qualifying Conditions"}; {D1, "Sickness Benefits — Qualifying conditions"} |
| BR-30 | BusinessRule | SIB rate: 70% of Average Weekly Insurable Earnings ÷ 6 = Daily Rate (weekly-paid); for monthly-paid: 70% of average of last 2 months ÷ 26 = Daily Rate | as-is | attested | {D4, p.18-19 "Rate of Benefit"} |
| BR-31 | BusinessRule | SIB duration: not paid for first 3 days of incapacity; paid from 4th day (excluding Sundays) up to max 26 weeks per continuous incapacity period; two incapacity periods ≤8 weeks apart are treated as one continuous period at the same daily rate | as-is | attested | {D4, p.19 "Duration of Benefit"} |
| BR-32 | BusinessRule | SIB claim manner: Insured Person completes Claim for Sickness Benefit (reverse of Form SB6) after doctor completes Medical Certificate (Form SB6); employed persons additionally need Employer's Form SB1 Statement of Earnings; self-employed persons need Form SB6A1 | as-is | attested | {D4, p.20-21 "Method of Claiming"} |
| BR-33 | BusinessRule | Sickness Benefit Medical Care eligibility mirrors SIB, except no incapacity-day requirement for orthopedic/prosthetic appliance claims; available age 16–<60, with an exception for Invalidity/Old-Age recipients who can show pre-existing history of the condition | as-is | attested | {D4, p.23 "Qualifying Conditions"} |
| BR-34 | BusinessRule | INB eligibility: no contribution requirement; claimant must be employed (self-employed excluded from Industrial branch) | as-is | attested | {D4, p.39 "Qualifying Conditions"}; {D2, "Injury Benefit workplace injury"} |
| BR-35 | BusinessRule | INB rate: 70% of Average Weekly/Monthly Insurable Earnings ÷6 (weekly) or ÷26 (monthly, after conversion); first-week/month accident uses earnings that would have been paid, subject to ceiling | as-is | attested | {D4, p.39-40 "Rate of Benefit"} |
| BR-36 | BusinessRule | INB duration: excludes Sundays, max 26 weeks per continuous incapacity (periods ≤8 weeks apart = one continuous period); not paid unless incapacity exceeds 3 days | as-is | attested | {D4, p.40 "Duration of Benefit"} |
| BR-37 | BusinessRule | INB claim manner: Employer completes Form IB1 (Notice of Accident), given to employee with Medical Certificate, submitted to nearest NIS office | as-is | attested | {D4, p.40 "Manner of Claiming"} |
| BR-38 | BusinessRule | Injury Medical Care eligibility mirrors INB; available with no age restriction once employed | as-is | attested | {D4, p.42 "Qualifying Conditions"} |
| BR-39 | BusinessRule | Injury Medical Care claim manner: Form MED.11 (fees for medical certification/treatment) plus Employer's Form IB1; Form MED.12 for travelling expenses/subsistence reimbursement | as-is | attested | {D4, p.42-44 "Manner of Claiming"} |
| BR-40 | BusinessRule | Constant Attendance Benefit claim form CAB1 requires: claimant is an Invalidity or Disablement pensioner, with NIS number | as-is | attested | {D4, p.38, Form CAB1 fields} |
| BR-41 | BusinessRule | Short-term "regrouped" claim types: SCC, SCP, DCC, DCP, MCC, MCP, IMC processed as a claim group (batch), per internal memo | as-is | attested | {D3, "Types of claims that are regrouped"} |
| BR-42 | BusinessRule | Dental/Spectacle/Medical Care Contributor (SCC/DCC/MCC) eligibility: employed or self-employed; ≥8 of 13 weeks paid; ≥50 total paid contributions; documents = Employer Statement B700F1 SB R0(c), Medical Certificate B700F6 SB R0(a), Claim/Receipts B700F1 SB R0(b) | as-is | attested | {D1, "Dental Care Contributor" / "Spectacle Care Contributor" / "Medical Care Contributor"} |
| BR-43 | BusinessRule | Dental/Spectacle/Medical Care Pensioner (SCP/DCP/MCP) eligibility: ≥50 paid contributions, must be a pensioner; documents = Claim B700F1 SB R0(b), receipts, first-time Medical Certificate | as-is | attested | {D1, "Dental Care Pensioner" / "Spectacle Care Pensioner" / "Medical Care Pensioner"} |
| BR-44 | BusinessRule | Injury Medical Care (IMC) document requirement: Form MD800F12 (travel/subsistence/loss-of-pay) and MD800F11 (medical certification/treatment fees); claimant must be employed | as-is | attested | {D1, "Injury Medical Care"} |
| BR-45 | BusinessRule | Injury Benefit claim documents: Notice of Accident B700F11B R0, Employer's Statement of Accident, Witness Statement (if any), Medical Certificate BF00 F6 SB R0(a)/(b) | as-is | attested | {D1, "Injury Benefit"} |
| BR-46 | BusinessRule | Injury Benefit lateness rule: 1 month to submit claim, else lateness letter required; disqualified for late submission after 6 months | as-is | attested | {D1, "Injury Benefit — Qualifying conditions"} |
| BR-47 | BusinessRule | Maternity Benefit eligibility: ≥15 paid contributions since entry; ≥7 of preceding 26 contribution weeks (or 2 of 6 months) prior to month of confinement | as-is | attested | {D1, "Maternity Benefit — Qualifying conditions"} |
| BR-48 | BusinessRule | Maternity Benefit claim documents: Medical Certificate of Confinement B700F2A MB R0, Medical Certificate of Expected Confinement MD800F3 R0, Statement of Earnings B700F5 MB R0, Self-Employed Certificate (a); 1-month submission deadline, 6-month disqualification cutoff | as-is | attested | {D1, "Maternity Benefit"} |
| BR-49 | BusinessRule | Maternity Grant eligibility: Insured woman meeting the 15-contribution/7-of-26-week test, OR an uninsured woman whose insured spouse meets the contribution conditions on her behalf | as-is | attested | {D1, "Maternity Grant — Qualifying conditions"} |
| BR-50 | BusinessRule | Sickness Benefit qualifying conditions (D1 restatement): insurable employment immediately before incapacity; ≥50 total contributions; ≥8 of 13 preceding contribution weeks; documents = Medical Certificate B700F6 SB R0(a)/(b), Employer Statement B700F1 SB R0, Self-Employed Statement B700F1 MC R0(a)-(d) | as-is | attested | {D1, "Sickness Benefits"} |
| BR-51 | BusinessRule | Provisional Assessment (PAS) document requirement: Med 4 Provisional Assessment form; claimant must be employed | as-is | attested | {D1, "Provisional Assessment"} |
| BR-52 | BusinessRule | Self-Employed sickness/medical-care claim (Form B700F1 MC R0) requires declared prior-year income and contribution record for last 2 months/8 weeks, certified by an NI Clerk against receipted contributions before payment | as-is | attested | {D10, "PARTICULARS OF SELF-EMPLOYED PERSON"; "FOR OFFICIAL USE... certify the correctness"} |
| BR-53 | BusinessRule | P300F3 Nomination of Person to Act: a pensioner unable to attend in person may nominate another individual to collect/encash NIS vouchers on their behalf; requires reason, nominee relationship, nominee ID number, and a witnessed signature/mark | as-is | attested | {D8, full form text} |
| BR-54 | BusinessRule | EFT Bulk Import file: 3 record types (Originator, Transaction, Receiver); Transaction record's Sequence Type field distinguishes one-off (OOFF) vs recurring (YEAR/MNTH/QURT) bank lodgements, with a Number-of-Payments convention of -1 for open-ended recurring payments | as-is | attested | {D7, "Transaction Record" fields 5–6} |
| BR-55 | BusinessRule (D6, non-[NEW] only, flagged mixed-provenance) | Short/long-term benefit-code abbreviation table (SIB, MAB, MAG, INB, IMC, MCC, MCP, SCC, SCP, DCC, DCP, FUG, CAB / OAP, OAG, INP, ING, DSP, DSG, SUP, SUG, DTP) broadly corroborates D1/D2/D3/D4 codes and names | as-is | inferred | {D6, "NIS Abbreviations Table"} — see Process Note; treat D6 as a cross-check only, not an independent source |

### Form nodes (fields transcribed where the underlying document was read)

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| F-1 | Form | OAB1 | Claim for Old Age Benefit | as-is | attested | {D4, p.6, full form} |
| F-1 fields | — | — | Name of Insured Person; Date of Birth/attained-60 declaration; last contributed as employed/self-employed/voluntary; last worked as ... on [date]; last/present employer name & address; NIS number; spouse's name & DOB & address; children under 18 (name/DOB list); prior claim office; payment location (Post Office/NIS Office); pension already received tick-box (Invalidity/Death/Survivors); list of last 4 employers (period/name/address); claimant signature/date or witnessed mark; late-submission reason (if >1 year after age 60); document checklist (Birth Certificate, National Registration ID, Social Security Card, Affidavit/Deed Poll if needed, Marriage Certificate if needed, list of last 4 employers) | as-is | attested | {D4, p.6} |
| F-2 | Form | Inv.B1 | Claim for Invalidity Benefit | as-is | attested | {D4, p.10, full form} |
| F-2 fields | — | — | Name of Insured Person; Date of Birth; NI Number; Address; Name & Address of last employer; Q1 duration continuously incapable of work; Q2 nature of illness/disease; Q3 reason claimant considers self permanently incapable; Q4 currently receiving Sickness Benefit (Y/N); Q5 duration of Sickness Benefit received; claimant declaration/signature/date or witnessed mark | as-is | attested | {D4, p.10} |
| F-3 | Form | SB1 | Sickness Benefit Statement of Earnings (employer-completed) | as-is | attested | {D4, p.20-22, full form} |
| F-3 fields | — | — | (e) has employee been in employer's employment over last 50 weeks (Y/N, if N state weeks); (f) number of contributions paid for employee in that period; (g) were contributions paid for last 13 weeks before illness (Y/N, if Y state number); Statement of Earnings table: salary/wage paid for last 3 months (monthly-paid) or last 13 weeks (weekly-paid), rows 1-13; rate of salary/wage to be paid when absent, and effective date range; employer/representative signature, date, employer's stamp | as-is | attested | {D4, p.22} |
| F-4 | Form | SB6 / SB6A1 | Medical Certificate (SB6) / Certificate by Self-Employed Person in Support of Sickness Benefit (SB6A1) | as-is | inferred | {D4, p.20-21, referenced but form body not shown in pages read} — form named and its role described; fields not transcribed, logged as gap |
| F-5 | Form | CAB1 | Claim for Constant Attendance Benefit | as-is | attested | {D4, p.38, full form} |
| F-5 fields | — | — | Name of Claimant; Address; Date of Birth; Sex; "Are you an Invalidity or Disablement Pensioner?" (Y/N — if Y, state which, and NI number); Signature/Mark of Claimant + Date; Witness to mark + Address + Date | as-is | attested | {D4, p.38} |
| F-6 | Form | IB1 | Notice of Accident (employer-completed, duplicate) | as-is | attested | {D4, p.41-42/45, full form} |
| F-6 fields | — | — | Documents submitted with claim (1-3, free text); Decision (Allowed/Disallowed tick); Calculation of Rate: (a) average monthly/weekly earnings, (b) 70% of average earnings, (c) salary/wages paid, (d) sum b+c, (e) d minus a (0 if negative), (f) rate of benefit; Particulars of Employer: name/business, nature of business, address, employer registration number; Particulars of Employee: name, home address, NIS number, ID number, sex, DOB, occupation; Particulars of Employment: last date worked, wages for last 2 months/8 weeks (itemised by week/month, actual vs insurable); Particulars of Payment: rate, date of commencement, stop date, review date, payments made (from/to/amount paid/cheque prepared-checked-authorised-by/date, BPV number); Particulars of Accident: date, place, time, cause (free text), working hours that day, date reported, was it fatal (Y/N), recorded in Accident Register (Y/N); If Disallowed: date claim disallowed, reason, date claimant notified; If Disqualified: period of disqualification, reason; Notification: department/section, form number, date sent; employer/representative signature + certification | as-is | attested | {D4, p.41-42, 45} |
| F-7 | Form | MED.11 | Claim for Fees for Medical Certification and Treatment for Employment Injury and/or Sickness Cases | as-is | attested | {D4, p.44, full form} |
| F-7 fields | — | — | Period (from/to); Name of Person/Firm making claim (Medical Practitioner/approved Para-medical/Pharmacist/Hospital-for-injury-only) + postal address; per-patient rows: NI Number, Name (surname first), Employment Injury or Sickness (state which), Nature of Injury/Illness, Date(s) of medical attention incl. certification, particulars & quantity of drugs/treatment, charges-as-per-scale broken into Medical Examination/Certification, Treatment, Drugs & Dressings, Others; Grand Total; claimant certification/signature/date; official-use block: M.C. number, Medical Adviser certification of fair/reasonable charges, checked-by/date (×2), authorised-for-payment amount, S.E.O. initials, Payment Voucher number | as-is | attested | {D4, p.44} |
| F-8 | Form | MED.12 | Claim for Travelling and Allowance for Loss of Pay Due to Employment Injury | as-is | attested | {D4, p.46, full form} |
| F-8 fields | — | — | Injured Person's Surname/Other Names; Home Address; Place of Employment where injury occurred; Date of Employment Injury; NI Number; travel log table (date, hour of departure/arrival, from/to, means of transport, purpose of travel, number of hours, travelling $, subsistence $, loss of pay $, total $) with grand total row; claimant certification/signature; employer certification of loss-of-pay period (name, NI number, period, signature, date); witness signature/date if claimant cannot sign | as-is | attested | {D4, p.46} |
| F-9 | Form | P300F3 R0 | Nomination of Person to Act | as-is | attested | {D8, full form} |
| F-9 fields | — | — | Name & Address of Pensioner; NI Number; Reason unable to attend Post Office/NIS Office to encash voucher; Name & Address of nominee; Relationship to pensioner; Pensioner's signature (acceptance by nominee section): nominee signature, date, nominee's National Identification Number, or pensioner's witnessed mark; Name & Address of Witness | as-is | attested | {D8, full form} |
| F-10 | Form | CA1400F5 IB10 R0 | CARICOM Social Security Agreement — Disablement Benefit Action Sheet | as-is | attested | {D9, full form, parts (a) and (b)} |
| F-10 fields | — | — | Part (a): Name of Injured Person; National Insurance Number; Sex; Local Office Attached; Date of Birth (D/M/Y); Date of Accident (D/M/Y); Nature of Incapacity; Period of Injury Benefit (From/To); Assessment of disability by Medical Referee/Board; Decision tick-box (Allowed-Pension / Allowed-Grant / Disallowed); Calculation of Pension: (a) assessment % (multiple of 10), (b) weekly injury benefit, (c) rate of pension = a×b, date of commencement, review date; Calculation of Grant: (a) assessment as decimal, (b) weekly injury benefit, (c) grant = 260×a×b, date of payment. Part (b): if disallowed — date disallowed, date person/Local Office notified, reason; Notification (department/section/date/form); Prepared By/Date; Certified By/Date; Remarks | as-is | attested | {D9, full form} |
| F-11 | Form | B700F1 MC R0 (a)-(d) | Self-Employed Person's Claim for Sickness Benefit — Medical Care | as-is | attested | {D10, full form, all 4 sub-parts} |
| F-11 fields | — | — | Part (a): Name in full; Address; NIS No.; Date of Birth (D/M/Y); ID No.; Sex; Date of Commencement of Illness; Last Date Worked; Name/Address of examining Doctor or Hospital; expense amount and receipted amount claimed. Part (c) — Breakdown of Costs table: date of medical attention/hospitalisation, cost of medical care (doctor's fees/medical exam, drugs & dressings, X-rays, other treatment, total cost per row), Grand Total. Part (d): type and quantity of drugs used (two-column repeating); claimant declaration/signature or witnessed mark, witness profession/occupation/address/date. Separate "Statement in Support" section: Name; Address of Business; Home Address; National Insurance No.; National Registration No.; Date of Birth; Last Date Worked; Declared Income for Previous Year ($); Contributions Paid for last 2 months/8 weeks (2 columns: month+contributions, week-ending+contributions ×8 rows); claimant signature/date. Official-use block: receipt number(s), date, amount, NI Clerk certification signature/date | as-is | attested | {D10, full form} |

### DataEntity nodes (legacy database schema, D5)

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| DE-1 | DataEntity | BN_MASTER | Benefit claim master record | as-is | attested | {D5, "BN_MASTER record definition"} |
| DE-1 fields | — | — | CLAIM_TYPE(3), CLAIM_NUMBER(8), SSN(9), DATE_OF_CLAIM, LINKED_CLAIM_NUMBER(8), REGNO, OTHER_EMPLOYERS, SURNAME(20), FIRST_NAME(15), MIDDLE_NAME(15), ADDRESS_1(25), ADDRESS_2(25), DOCTOR_CODE(3), ILLNESS_CODE(3), DATE_PERIOD_START/END, BENEFIT_AMOUNT, BENEFIT_DAYS, DISALLOWANCE_CODE(3), BENEFIT_TO_DATE_AMT, DATE_OF_ENTRY, ENTERED_BY(4), DATE_OF_VERIFICATION, VERIFIED_BY(4), VERIFY_STATUS(1), ENTRY_STATUS(1), CLOSURE_STATUS(1), DATE_OF_CLOSURE, CLOSED_BY(4), REMARK(60), NUMBER_OF_CHEQUES, TOT_WAGES_PAID, AVG_WEEKLY_WAGES, CLAIM_STATUS(1), LATE_CODE(1), WEEKS_PAID, WEEKLY_BEN_RATE, PAYMENT_LOCATION(3), APPROVED_BY(4), DATE_OF_APPROVAL, APPROVED_STATUS(1), ADJUSTMENT_AMOUNT, PREV_DISALLOW_CODE(1), FIRST_CLAIM_CODE(1), ADDL_CODE(1), LODGEMENT_CODE(1), DATE_LOGGED, LOGGED_BY(4), DATE_START_ADJ/END_ADJ, ANNUAL_PENSION, PREV_BENEFIT_AMOUNT, ADJUSTMENT_CODE(3), OFFICE(3) | as-is | attested | {D5, "BN_MASTER"} |
| DE-2 | DataEntity | BN_DETAIL_L | Long-term benefit claim detail | as-is | attested | {D5, "BN_DETAIL_L record definition"} — fields: CLAIM_TYPE, CLAIM_NUMBER, RECEIVE_OTHER_LTB, NUMBER_OF_AGE_CREDITS, DATE_OF_DEATH, DATE_LIFE_CERT, LIFE_CERT_CODE, VERIFY_STATUS, VERIFIED_BY, DATE_OF_VERIFICATION, DATE_LAST_CHEQUE, EXIT_REASON_CODE, DATE_OF_REGISTRATION, DATE_LAST_PERIOD_START/END, BEN_AMT_AT_LIFE_CERT, PROCESS_MONTH, NUMBER_OF_CHILDREN, CHILDREN_PRESENT |
| DE-3 | DataEntity | BN_DETAIL_G | Short-term/grant claim detail | as-is | attested | {D5, "BN_DETAIL_G record definition"} — fields: CLAIM_TYPE, CLAIM_NUMBER, BENEFIT_AMOUNT, VERIFY_STATUS, VERIFIED_BY, DATE_OF_VERIFICATION, DATE_OF_CONFINEMENT, DATE_CEASED_WORK, NUMBER_OF_CHILDREN, EXPENSE_AMOUNT, RELATIONSHIP_CODE, AGE, COUNTRY_CODE, NAME_OF_INSTITUTION |
| DE-4 | DataEntity | BN_SURVIVOR | Survivor beneficiary record | as-is | attested | {D5, "BN_SURVIVOR record definition"} — fields include SURV_PERCENT (numeric %), RELATIONSHIP_CODE, DATE_OF_BIRTH, SEX, DATE_START_EFFECTIVE/END_EFFECTIVE, EXIT_REASON_CODE, INVALID_FLAG, CONTINUE_EDUCATION, DATE_INVALIDITY_CEASED (full field list in source) |
| DE-5 | DataEntity | BN_DISABLEMENT / BN_DISABLEMENT_PERIOD | Disablement claim & assessment period | as-is | attested | {D5, "BN_DISABLEMENT" / "BN_DISABLEMENT_PERIOD record definitions"} — fields: DATE_OF_ACCIDENT, WEEKLY_INJURY_RATE; DATE_PROV_START/END, ACTUAL_REVIEW_DATE, DISABLEMENT_CODE, ACTIVE_CODE, ASSESSMENT_PERCENT |
| DE-6 | DataEntity | BN_SPECTACLE_CARE_DETAILS | Spectacle Care claim/coupon detail | as-is | attested | {D5, full field list} — includes COUPON_NUMBER_ON_COUPON, DIAGNOSIS_CODE, SPECTACLE_CARE_TYPE, CONSULTATION_COST, LENSES_COST, FRAMES_COST, ALLOWED_AMOUNT, OVERRIDE_AMOUNT/INITIALS |
| DE-7 | DataEntity | BN_GROUP_CLAIM / BN_CLAIM | Grouped/batch claim header and link | as-is | attested | {D5, "BN_GROUP_CLAIM" / "BN_CLAIM"} — GROUP_CODE, DATE_OF_GROUP_CLAIM, NO_OF_CLAIMS, VALUE_OF_CLAIMS, NO_ALLOWED/DISALLOWED, VALUE_ALLOWED/DISALLOWED |
| DE-8 | DataEntity | BN_LTB / BN_LTB_HIST / BN_LTB_WAGES | Long-term benefit wage/contribution history | as-is | attested | {D5, three related record definitions} — TOT_WAGES_PAID/CRED/NPF, TOT_WEEKS_PAID/CRED/NPF, MINIMUM_PENSION, per-year WAGES_PAID/CREDITED/NPF |
| DE-9 | DataEntity | BN_STB / BN_STB_WAGES | Short-term benefit wage/contribution basis | as-is | attested | {D5, two record definitions} — TOT_WAGES_CALC, TOTAL_WEEKS, WEEKS_REQUIRED, WEEK_START_DATE |
| DE-10 | DataEntity | BN_APPEAL | Benefit claim appeal record | as-is | attested | {D5, "BN_APPEAL"} — DATE_OF_APPEAL, STATUS, APPEAL_CODE, APPEAL_NUMBER, DATE_OF_DISPATCH |
| DE-11 | DataEntity | BN_CHEQUES / BN_CHEQUES_LONG / BN_CHEQUES_SHRT / BN_CHEQUE_ENCASH* / BN_REISSUE* | Benefit payment voucher/cheque lifecycle (issue, encashment, reissue, reconciliation) | as-is | attested | {D5, ~10 related record definitions} — cheque number, status, payment amount, period, encashment location/date, batch reconciliation totals |
| DE-12 | DataEntity | BN_BANK / BN_LODG_INFO | Beneficiary bank lodgement details | as-is | attested | {D5, "BN_BANK" / "BN_LODG_INFO"} — BANK_CODE, BRANCH_CODE, BANK_ACCOUNT_NO, BANK_ACCOUNT_TYPE |
| DE-13 | DataEntity | (~20 further BN_* tables named but not fully field-transcribed) | Remaining Benefits schema tables seen in D5 but not detailed above: BN_DETAIL_ADDL, BN_DETAIL_S, BN_DIAG, BN_DOC, BN_DOCTOR, BN_DRUGS, BN_EXPENSES, BN_INCREASE, BN_INC_INDICATOR, BN_LIFE_CERT_TRACK, BN_LIFE_HIST, BN_MED_BOARD_N, BN_MED_NOTES, BN_NOTES, BN_P1_PENSIONS, BN_P4_PENSIONS, BN_PAYEE, BN_TRACK, BN_TRANSFER, BN_WAGE_EQUIV, BN_WAGE_EQUIV_R9, BN_DAYS_TOTAL, BN_CREDIT, BN_CLAIMS_RECEIVED, BN_AMOUNT_CHANGE_DETAILS, BN_ADJUST_PAY, IP_CLAIMS_DEDUCT, IP_OVERPAY_DETL/HEAD, IP_VISIT | as-is | attested (existence only) | {D5, table names present in source; full field transcription not yet performed — gap} |
| DE-14 | DataEntity | EFT Bulk Import File (Originator/Transaction/Receiver records) | Bank lodgement file format for benefit payments | as-is | attested | {D7, full field tables for all 3 record types} |

### Process nodes

| id | type | name | mode | attested? | citation |
|---|---|---|---|---|---|
| P-1 | Process | Old Age Benefit claiming (Form OAB1 + supporting documents → NIS office) | as-is | attested | {D4, p.5-6} |
| P-2 | Process | Invalidity Benefit claiming (Form Inv.B1 → NIS office) | as-is | attested | {D4, p.10} |
| P-3 | Process | Sickness Benefit claiming (Medical Certificate SB6 + Employer/Self-Employed statement → NIS office) | as-is | attested | {D4, p.20-21}; {D1, "Sickness Benefits"} |
| P-4 | Process | Injury Benefit claiming (Employer Form IB1 + Medical Certificate → NIS office) | as-is | attested | {D4, p.40}; {D1, "Injury Benefit"} |
| P-5 | Process | Injury Medical Care claiming (Form MED.11 ± MED.12 + Employer's IB1 + receipts → NIS office) | as-is | attested | {D4, p.42-44} |
| P-6 | Process | Constant Attendance Benefit claiming (Form CAB1, pensioner status pre-verified) | as-is | attested | {D4, p.38} |
| P-7 | Process | Benefit voucher encashment (Pension Order Book / single voucher at NIS office, Post Office, or commercial bank) | as-is | attested | {D4, p.5, p.9-10, p.19-21} |
| P-8 | Process | Nomination of Person to Act — pensioner delegates voucher encashment to a nominee (Form P300F3) | as-is | attested | {D8, full form} |
| P-9 | Process | CARICOM Disablement Action Sheet decisioning (Allowed/Disallowed, Pension/Grant calculation, notification) | as-is | attested | {D9, full form} |
| P-10 | Process | Self-Employed sickness/medical-care claim vetting (declared income + contribution record checked by NI Clerk against receipts before payment) | as-is | attested | {D10, full form} |
| P-11 | Process | Short-term benefit "regrouped"/batch claim processing (SCC, SCP, DCC, DCP, MCC, MCP, IMC) | as-is | attested | {D3, full memo} |
| P-12 | Process | Benefit payment via EFT bank lodgement (Originator/Transaction/Receiver record file) | as-is | attested | {D7, full spec} |

## Edges

- B-1 (OAP) --governedBy--> R-1 (Cap. 36:01) {D4, p.6 "NATIONAL INSURANCE AND SOCIAL SECURITY ACT, 1969"}
- B-3 (INP) --governedBy--> R-2 (Benefit Regulations 1969, Reg. 2(4)) {D4, p.10}
- B-1 (OAP) --hasRule--> BR-1, BR-3, BR-4, BR-6, BR-7
- B-2 (OAG) --hasRule--> BR-2, BR-5
- B-3 (INP) --hasRule--> BR-8, BR-10, BR-11
- B-4 (ING) --hasRule--> BR-9
- B-5 (SUP) --hasRule--> BR-12, BR-13, BR-14, BR-15, BR-16, BR-18, BR-19
- B-6 (SUG) --hasRule--> BR-17
- B-7 (DTP) --hasRule--> BR-20, BR-21
- B-8 (FUG) --hasRule--> BR-22, BR-23, BR-24
- B-9 (DSP) --hasRule--> BR-25, BR-26, BR-27
- B-10 (DSG) --hasRule--> BR-25, BR-26, BR-27
- B-9/B-10 (Disablement) --supportedBy--> F-10 (CA1400F5), BR-28
- B-11 (SIB) --hasRule--> BR-29, BR-30, BR-31, BR-50
- B-11 (SIB) --submittedVia--> F-3 (SB1), F-4 (SB6/SB6A1)
- B-12 (Sickness Med. Care) --hasRule--> BR-33
- B-13 (INB) --hasRule--> BR-34, BR-35, BR-36, BR-37, BR-45, BR-46
- B-13 (INB) --submittedVia--> F-6 (IB1)
- B-14 (IMC) --hasRule--> BR-38, BR-39, BR-44
- B-14 (IMC) --submittedVia--> F-7 (MED.11), F-8 (MED.12)
- B-15 (CAB) --submittedVia--> F-5 (CAB1)
- B-16 (MAB) --hasRule--> BR-47, BR-48
- B-17 (MAG) --hasRule--> BR-49
- B-18/B-19/B-20/B-21/B-22/B-23 (MCC/MCP/SCC/SCP/DCC/DCP) --hasRule--> BR-42, BR-43
- B-18..B-23, B-14 --groupedInto--> BR-41 (regroup memo)
- B-24 (PAS) --hasRule--> BR-51
- P-1 --produces--> F-1 (OAB1)
- P-2 --produces--> F-2 (Inv.B1)
- P-3 --produces--> F-3 (SB1), F-4 (SB6)
- P-4 --produces--> F-6 (IB1)
- P-5 --produces--> F-7 (MED.11), F-8 (MED.12)
- P-6 --produces--> F-5 (CAB1)
- P-8 --produces--> F-9 (P300F3)
- P-9 --produces--> F-10 (CA1400F5)
- P-10 --produces--> F-11 (B700F1 MC R0)
- P-12 --uses--> DE-14 (EFT Bulk Import File)
- A-2 (Employer) --completes--> F-3 (SB1), F-6 (IB1)
- A-3 (Self-Employed Person) --completes--> F-11 (B700F1 MC R0), F-4 (SB6A1)
- A-6 (Medical Adviser/Board) --certifies--> F-10 (CA1400F5), BR-25
- A-7 (General Manager) --approves--> BR-19 (annuity substitution), BR-21 (death-benefit lump-sum annuity)
- A-9 (Pensioner) --nominates--> A-10 (Person Nominated to Act) via F-9 (P300F3)
- S-1 (NIS legacy system) --persists--> DE-1..DE-13
- S-3 (EFT channel) --implementedBy--> DE-14
- B-1/B-3/B-5/B-9 (long-term benefits) --recordedIn--> DE-2 (BN_DETAIL_L), DE-4 (BN_SURVIVOR), DE-5 (BN_DISABLEMENT)
- B-11/B-16/B-17 (short-term benefits) --recordedIn--> DE-3 (BN_DETAIL_G), DE-9 (BN_STB)
- All benefit payments --recordedIn--> DE-1 (BN_MASTER), DE-11 (BN_CHEQUES family)

```json
{
  "capability": "benefits",
  "generated_by": "Excavator",
  "sources": [
    {"id": "D1", "file": "MEMO - TYPES OF BENEFITS.docx", "path": "NIS - External/Discovery/Benefits/Short-Term/MEMO - TYPES OF BENEFITS.docx", "aliases": ["Eligibility criteria list for Short-Term benefits.docx"]},
    {"id": "D2", "file": "LONG TERM'S BENEFIT.pptx", "path": "NIS - External/Discovery/Benefits/Long-Term/LONG TERM'S BENEFIT.pptx"},
    {"id": "D3", "file": "Short Term claims that can be grouped.docx", "path": "NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/Short Term claims that can be grouped.docx"},
    {"id": "D4", "file": "Benefits Payable Booklet.pdf", "path": "07 - Support Files/NIS Workshop Docs/Guyana NIS Docs/Benefits Payable Booklet.pdf", "pages_read": "1-46 of ~53"},
    {"id": "D5", "file": "BENEFITS DATABASE SCHEMAS.txt", "path": "NIS - External/Discovery/Database Schemas/Benefits/BENEFITS DATABASE SCHEMAS.txt"},
    {"id": "D6", "file": "NIS Benefit Calculations.docx", "path": "02 - Analysis and Design/Technical Analysis - Post Discovery/NIS Benefit Calculations.docx", "flag": "mixed provenance - contains BRD-cited [NEW] content, excluded from extraction"},
    {"id": "D7", "file": "EFT Lodgement Import File Format Specification.doc", "path": "NIS - External/Discovery/Benefits/Long-Term/Bank Lodgement/EFT Lodgement Import File Format Specification.doc"},
    {"id": "D8", "file": "FORM_P300F3_R0_Nomination_of_Person_to_Act.pdf", "path": "NIS - External/Discovery/Benefits/Long-Term/FORM_P300F3_R0_Nomination_of_Person_to_Act.pdf"},
    {"id": "D9", "file": "CA1400F5 IB10 R0 - Action Sheet - Disablement.pdf", "path": "NIS - External/Discovery/Benefits/Long-Term/CARICOM/CA1400F5 IB10 R0 - Action Sheet - Disablement.pdf"},
    {"id": "D10", "file": "Self_Employed_Persons_Claim_for_Sickness_Benefit_Medical_Care.pdf", "form_code": "B700F1 MC R0", "path": "NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/Self_Employed_Persons_Claim_for_Sickness_Benefit_Medical_Care.pdf"}
  ],
  "nodes": [
    {"id": "S-1", "type": "System", "name": "NIS legacy Benefits Division system (BN_* tables)", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_MASTER record definition"}},
    {"id": "S-2", "type": "System", "name": "Bank of Guyana (BoG) exchange-rate source", "mode": "as-is", "attested": false, "citation": {"file": "D6", "locator": "General Terms - BoG"}},
    {"id": "S-3", "type": "System", "name": "EFT Bulk Import bank lodgement channel", "mode": "as-is", "attested": true, "citation": {"file": "D7", "locator": "record definitions"}},
    {"id": "R-1", "type": "Regulation", "code": "Cap. 36:01", "name": "National Insurance and Social Security Act, 1969", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.6"}},
    {"id": "R-2", "type": "Regulation", "name": "National Insurance and Social Security (Benefit) Regulations, 1969, Reg. 2(4)", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.10"}},
    {"id": "A-1", "type": "Actor", "name": "Insured Person / Claimant", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.3"}},
    {"id": "A-2", "type": "Actor", "name": "Employer", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.20"}},
    {"id": "A-3", "type": "Actor", "name": "Self-Employed Person", "mode": "as-is", "attested": true, "citation": {"file": "D10", "locator": "Particulars of Self-Employed Person"}},
    {"id": "A-4", "type": "Actor", "name": "Voluntary Contributor", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.3"}},
    {"id": "A-5", "type": "Actor", "name": "Benefits Officer", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "signature block"}},
    {"id": "A-6", "type": "Actor", "name": "NIS Medical Adviser / Medical Board / Medical Referee", "mode": "as-is", "attested": true, "citation": {"file": "D9", "locator": "Assessment of disability"}},
    {"id": "A-7", "type": "Actor", "name": "General Manager (GM)", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.15"}},
    {"id": "A-8", "type": "Actor", "name": "NI Clerk", "mode": "as-is", "attested": true, "citation": {"file": "D10", "locator": "Signature (NI Clerk)"}},
    {"id": "A-9", "type": "Actor", "name": "Pensioner", "mode": "as-is", "attested": true, "citation": {"file": "D8", "locator": "Signature of Pensioner"}},
    {"id": "A-10", "type": "Actor", "name": "Person Nominated to Act", "mode": "as-is", "attested": true, "citation": {"file": "D8", "locator": "Person Nominated to Act"}},
    {"id": "A-11", "type": "Actor", "name": "Witness", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.6"}},
    {"id": "A-12", "type": "Actor", "name": "Survivor / Dependant", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.11-13"}},
    {"id": "A-13", "type": "Actor", "name": "System Analysis (memo addressee)", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "TO: System Analysis"}},
    {"id": "B-1", "type": "Benefit", "code": "OAP", "name": "Old Age Pension", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.3"}},
    {"id": "B-2", "type": "Benefit", "code": "OAG", "name": "Old Age Grant", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.3"}},
    {"id": "B-3", "type": "Benefit", "code": "INP", "name": "Invalidity Pension", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.7"}},
    {"id": "B-4", "type": "Benefit", "code": "ING", "name": "Invalidity Grant", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.7"}},
    {"id": "B-5", "type": "Benefit", "code": "SUP", "name": "Survivors' Pension", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.11-14"}},
    {"id": "B-6", "type": "Benefit", "code": "SUG", "name": "Survivors' Grant", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.13"}},
    {"id": "B-7", "type": "Benefit", "code": "DTP", "name": "Death Benefit (Industrial)", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.14"}},
    {"id": "B-8", "type": "Benefit", "code": "FUG", "name": "Funeral Benefit", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.15"}},
    {"id": "B-9", "type": "Benefit", "code": "DSP", "name": "Disablement Pension", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "Disablement Benefit"}},
    {"id": "B-10", "type": "Benefit", "code": "DSG", "name": "Disablement Grant", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "Disablement Benefit"}},
    {"id": "B-11", "type": "Benefit", "code": "SIB", "name": "Sickness Benefit", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.18-20"}},
    {"id": "B-12", "type": "Benefit", "name": "Sickness Benefit Medical Care", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.23"}},
    {"id": "B-13", "type": "Benefit", "code": "INB", "name": "Injury Benefit", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.39-40"}},
    {"id": "B-14", "type": "Benefit", "code": "IMC", "name": "Injury Medical Care", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.42"}},
    {"id": "B-15", "type": "Benefit", "code": "CAB", "name": "Constant Attendance Benefit", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.38"}},
    {"id": "B-16", "type": "Benefit", "code": "MAB", "name": "Maternity Benefit", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "Maternity Benefit"}},
    {"id": "B-17", "type": "Benefit", "code": "MAG", "name": "Maternity Grant", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "Maternity Grant"}},
    {"id": "B-18", "type": "Benefit", "code": "MCC", "name": "Medical Care Contributor", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "Medical Care Contributor"}},
    {"id": "B-19", "type": "Benefit", "code": "MCP", "name": "Medical Care Pensioner", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "Medical Care Pensioner"}},
    {"id": "B-20", "type": "Benefit", "code": "SCC", "name": "Spectacle Care Contributor", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "SCC"}},
    {"id": "B-21", "type": "Benefit", "code": "SCP", "name": "Spectacle Care Pensioner", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "SCP"}},
    {"id": "B-22", "type": "Benefit", "code": "DCC", "name": "Dental Care Contributor", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "DCC"}},
    {"id": "B-23", "type": "Benefit", "code": "DCP", "name": "Dental Care Pensioner", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "DCP"}},
    {"id": "B-24", "type": "Benefit", "code": "PAS", "name": "Provisional Assessment", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "Provisional Assessment"}},
    {"id": "B-25", "type": "Benefit", "name": "CARICOM Partial Pension (Disablement action sheet)", "mode": "as-is", "attested": true, "citation": {"file": "D9", "locator": "full form"}},
    {"id": "B-26", "type": "Benefit", "name": "Undrawn Benefit (voucher re-issue to nominee)", "mode": "as-is", "attested": false, "citation": {"file": "D8", "locator": "Nomination of Person to Act"}},
    {"id": "BR-1", "type": "BusinessRule", "name": "OAP eligibility: age>=60, paid>=150, total>=750 contributions", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.3"}},
    {"id": "BR-3", "type": "BusinessRule", "name": "OAP rate formula with 50%-minwage floor / 60%-AWIE ceiling", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.3-4"}},
    {"id": "BR-8", "type": "BusinessRule", "name": "INP eligibility: invalid, paid>=150, total>=250, age<60, not on SIB", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.7"}},
    {"id": "BR-16", "type": "BusinessRule", "name": "Survivors' Pension distribution: Widow/Widower 50%+16.67%/dependant, Orphan 33.33%, cap 100%", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.13 Schedule I"}},
    {"id": "BR-26", "type": "BusinessRule", "name": "Disablement % rounding: nearest multiple of 5, no adjustment if already multiple of 10", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "Disablement Benefit"}},
    {"id": "BR-30", "type": "BusinessRule", "name": "SIB rate: 70% AWIE / 6 (weekly) or /26 (monthly)", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.18-19"}},
    {"id": "BR-31", "type": "BusinessRule", "name": "SIB: 3-day non-payment, max 26 weeks, 8-week linkage rule for continuous incapacity", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.19"}},
    {"id": "BR-41", "type": "BusinessRule", "name": "Regrouped short-term claim types: SCC/SCP/DCC/DCP/MCC/MCP/IMC", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "full memo"}},
    {"id": "BR-54", "type": "BusinessRule", "name": "EFT Sequence Type governs one-off vs recurring lodgement; -1 = open-ended recurring", "mode": "as-is", "attested": true, "citation": {"file": "D7", "locator": "Transaction Record field 5-6"}},
    {"id": "BR-55", "type": "BusinessRule", "name": "D6 benefit-code abbreviation cross-check (mixed provenance, non-[NEW] content only)", "mode": "as-is", "attested": false, "citation": {"file": "D6", "locator": "NIS Abbreviations Table"}},
    {"id": "F-1", "type": "Form", "code": "OAB1", "name": "Claim for Old Age Benefit", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.6"}},
    {"id": "F-2", "type": "Form", "code": "Inv.B1", "name": "Claim for Invalidity Benefit", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.10"}},
    {"id": "F-3", "type": "Form", "code": "SB1", "name": "Sickness Benefit Statement of Earnings", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.22"}},
    {"id": "F-4", "type": "Form", "code": "SB6/SB6A1", "name": "Medical Certificate / Self-Employed Certificate for Sickness Benefit", "mode": "as-is", "attested": false, "citation": {"file": "D4", "locator": "p.20-21, referenced not transcribed"}},
    {"id": "F-5", "type": "Form", "code": "CAB1", "name": "Claim for Constant Attendance Benefit", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.38"}},
    {"id": "F-6", "type": "Form", "code": "IB1", "name": "Notice of Accident", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.41-42, 45"}},
    {"id": "F-7", "type": "Form", "code": "MED.11", "name": "Claim for Fees for Medical Certification and Treatment", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.44"}},
    {"id": "F-8", "type": "Form", "code": "MED.12", "name": "Claim for Travelling and Allowance for Loss of Pay Due to Employment Injury", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.46"}},
    {"id": "F-9", "type": "Form", "code": "P300F3 R0", "name": "Nomination of Person to Act", "mode": "as-is", "attested": true, "citation": {"file": "D8", "locator": "full form"}},
    {"id": "F-10", "type": "Form", "code": "CA1400F5 IB10 R0", "name": "CARICOM Disablement Benefit Action Sheet", "mode": "as-is", "attested": true, "citation": {"file": "D9", "locator": "full form"}},
    {"id": "F-11", "type": "Form", "code": "B700F1 MC R0", "name": "Self-Employed Person's Claim for Sickness Benefit - Medical Care", "mode": "as-is", "attested": true, "citation": {"file": "D10", "locator": "full form"}},
    {"id": "DE-1", "type": "DataEntity", "code": "BN_MASTER", "name": "Benefit claim master record", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_MASTER"}},
    {"id": "DE-2", "type": "DataEntity", "code": "BN_DETAIL_L", "name": "Long-term benefit claim detail", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_DETAIL_L"}},
    {"id": "DE-3", "type": "DataEntity", "code": "BN_DETAIL_G", "name": "Short-term/grant claim detail", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_DETAIL_G"}},
    {"id": "DE-4", "type": "DataEntity", "code": "BN_SURVIVOR", "name": "Survivor beneficiary record", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_SURVIVOR"}},
    {"id": "DE-5", "type": "DataEntity", "code": "BN_DISABLEMENT / BN_DISABLEMENT_PERIOD", "name": "Disablement claim & assessment period", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_DISABLEMENT, BN_DISABLEMENT_PERIOD"}},
    {"id": "DE-6", "type": "DataEntity", "code": "BN_SPECTACLE_CARE_DETAILS", "name": "Spectacle Care claim/coupon detail", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_SPECTACLE_CARE_DETAILS"}},
    {"id": "DE-7", "type": "DataEntity", "code": "BN_GROUP_CLAIM / BN_CLAIM", "name": "Grouped/batch claim header and link", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_GROUP_CLAIM, BN_CLAIM"}},
    {"id": "DE-8", "type": "DataEntity", "code": "BN_LTB / BN_LTB_HIST / BN_LTB_WAGES", "name": "Long-term benefit wage/contribution history", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_LTB family"}},
    {"id": "DE-9", "type": "DataEntity", "code": "BN_STB / BN_STB_WAGES", "name": "Short-term benefit wage/contribution basis", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_STB family"}},
    {"id": "DE-10", "type": "DataEntity", "code": "BN_APPEAL", "name": "Benefit claim appeal record", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_APPEAL"}},
    {"id": "DE-11", "type": "DataEntity", "code": "BN_CHEQUES family", "name": "Benefit payment voucher/cheque lifecycle", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_CHEQUES, BN_CHEQUES_LONG, BN_CHEQUES_SHRT, BN_CHEQUE_ENCASH*, BN_REISSUE*"}},
    {"id": "DE-12", "type": "DataEntity", "code": "BN_BANK / BN_LODG_INFO", "name": "Beneficiary bank lodgement details", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "BN_BANK, BN_LODG_INFO"}},
    {"id": "DE-13", "type": "DataEntity", "name": "~20 further BN_*/IP_* tables named, not fully field-transcribed", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "table names present in source"}},
    {"id": "DE-14", "type": "DataEntity", "name": "EFT Bulk Import File (Originator/Transaction/Receiver)", "mode": "as-is", "attested": true, "citation": {"file": "D7", "locator": "full spec"}},
    {"id": "P-1", "type": "Process", "name": "Old Age Benefit claiming", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.5-6"}},
    {"id": "P-3", "type": "Process", "name": "Sickness Benefit claiming", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.20-21"}},
    {"id": "P-4", "type": "Process", "name": "Injury Benefit claiming", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "p.40"}},
    {"id": "P-9", "type": "Process", "name": "CARICOM Disablement Action Sheet decisioning", "mode": "as-is", "attested": true, "citation": {"file": "D9", "locator": "full form"}},
    {"id": "P-12", "type": "Process", "name": "Benefit payment via EFT bank lodgement", "mode": "as-is", "attested": true, "citation": {"file": "D7", "locator": "full spec"}}
  ],
  "edges": [
    {"from": "B-1", "to": "R-1", "relation": "governedBy"},
    {"from": "B-3", "to": "R-2", "relation": "governedBy"},
    {"from": "B-1", "to": "BR-1", "relation": "hasRule"},
    {"from": "B-1", "to": "BR-3", "relation": "hasRule"},
    {"from": "B-3", "to": "BR-8", "relation": "hasRule"},
    {"from": "B-5", "to": "BR-16", "relation": "hasRule"},
    {"from": "B-9", "to": "BR-26", "relation": "hasRule"},
    {"from": "B-10", "to": "BR-26", "relation": "hasRule"},
    {"from": "B-11", "to": "BR-30", "relation": "hasRule"},
    {"from": "B-11", "to": "BR-31", "relation": "hasRule"},
    {"from": "B-11", "to": "F-3", "relation": "submittedVia"},
    {"from": "B-11", "to": "F-4", "relation": "submittedVia"},
    {"from": "B-13", "to": "F-6", "relation": "submittedVia"},
    {"from": "B-14", "to": "F-7", "relation": "submittedVia"},
    {"from": "B-14", "to": "F-8", "relation": "submittedVia"},
    {"from": "B-15", "to": "F-5", "relation": "submittedVia"},
    {"from": "B-9", "to": "F-10", "relation": "supportedBy"},
    {"from": "B-18", "to": "BR-41", "relation": "groupedInto"},
    {"from": "B-19", "to": "BR-41", "relation": "groupedInto"},
    {"from": "B-20", "to": "BR-41", "relation": "groupedInto"},
    {"from": "B-21", "to": "BR-41", "relation": "groupedInto"},
    {"from": "B-22", "to": "BR-41", "relation": "groupedInto"},
    {"from": "B-23", "to": "BR-41", "relation": "groupedInto"},
    {"from": "B-14", "to": "BR-41", "relation": "groupedInto"},
    {"from": "P-1", "to": "F-1", "relation": "produces"},
    {"from": "P-3", "to": "F-3", "relation": "produces"},
    {"from": "P-4", "to": "F-6", "relation": "produces"},
    {"from": "P-9", "to": "F-10", "relation": "produces"},
    {"from": "P-12", "to": "DE-14", "relation": "uses"},
    {"from": "A-2", "to": "F-3", "relation": "completes"},
    {"from": "A-2", "to": "F-6", "relation": "completes"},
    {"from": "A-3", "to": "F-11", "relation": "completes"},
    {"from": "A-6", "to": "F-10", "relation": "certifies"},
    {"from": "A-7", "to": "BR-21", "relation": "approves"},
    {"from": "A-9", "to": "A-10", "relation": "nominates", "via": "F-9"},
    {"from": "S-1", "to": "DE-1", "relation": "persists"},
    {"from": "S-1", "to": "DE-2", "relation": "persists"},
    {"from": "S-1", "to": "DE-3", "relation": "persists"},
    {"from": "S-1", "to": "DE-4", "relation": "persists"},
    {"from": "S-1", "to": "DE-5", "relation": "persists"},
    {"from": "S-1", "to": "DE-11", "relation": "persists"},
    {"from": "S-3", "to": "DE-14", "relation": "implementedBy"},
    {"from": "B-1", "to": "DE-2", "relation": "recordedIn"},
    {"from": "B-3", "to": "DE-2", "relation": "recordedIn"},
    {"from": "B-5", "to": "DE-4", "relation": "recordedIn"},
    {"from": "B-9", "to": "DE-5", "relation": "recordedIn"},
    {"from": "B-11", "to": "DE-3", "relation": "recordedIn"},
    {"from": "B-11", "to": "DE-9", "relation": "recordedIn"}
  ]
}
```

## GATE — AWAITING HUMAN REVIEW

**Inferred items requiring sign-off:**
- BR-55 and node S-2 are the only items tagged `inferred` (single-source, mixed-provenance D6).
  Everything else extracted is `attested` because it is corroborated by at least one clean primary
  source (D1/D2/D3/D4/D5/D7/D8/D9/D10) or is a direct transcription of a primary source's own text.
- BR-10 flags a specific cross-check gap: D4's Invalidity Credits description ("(60 − age) multiplied") does
  not spell out the ×25 multiplier that D2's phrasing implies; needs Auditor/SME confirmation before
  being certified as a single rule.
- B-26 (Undrawn Benefit) is inferred from the *existence* of the Nomination-of-Person-to-Act form,
  not from any document that states undrawn-benefit eligibility rules — a real undrawn-benefit form
  (`Application_for_Undrawn_Benefit.pdf`, filed under refunds-appeals capability) was not read in
  this pass.

**Process/governance flag needing a human decision (highest priority):**
- `NIS Benefit Calculations.docx` (D6) contains extensive content explicitly marked `[NEW]` and
  citing BRD paragraph numbers (`BRD FR-BEN-nnn`, `BRD BR-BEN-nnn`, `BRD Section 8.x`) and discovery
  "session-confirmed" formulas — the same BRD-content-under-a-non-BRD-filename pattern that led the
  Librarian to exclude the entire `MAD-NIS-Repo/BMAD Output/_bmad-output/*` folder (registry Human
  Gate Decision 5A). None of that `[NEW]`/BRD-cited content was extracted here. **Recommend the human
  reviewer decide whether D6 should be corpus-wide reclassified/excluded** like the BMAD folder, and
  whether any other file already extracted elsewhere in the corpus needs a similar re-check.

**Contradictions surfaced for the Auditor (not resolved here):**
- Insurable earnings ceiling: D4 states "$220,000/month, $50,769/week" (marked "subject to change");
  D6's clean tables and the Scout's briefing state GYD 280,000/64,615. Different editions/years —
  Auditor should determine which is current and whether D4 is a stale published edition.
- Old Age Pension rate floor: D4 states a floor of "50% of the existing Public Service Minimum Wage";
  D6's clean content does not mention this floor at all (only the 40%-base/60%-cap mechanic). Needs
  reconciliation.

**Gaps logged** (see `outputs/benefits/02_gap_ledger.md` for the full ledger): D4 pages 27–38
(Maternity Benefit) and 46–53 (Disablement, Industrial Death) not yet read; ~20 DB tables in D5 named
but not field-transcribed; 14 of 15 CA1400F CARICOM forms and 2 of 3 FORM_P300F3 variants not yet
read; several named-but-unread short-term claim forms (B700F6 SB R0 Medical Certificate,
Employers_Statement_in_Support_of_Sickness_Benefit_or_Medical_Care.pdf,
Sickness_Benefit_Medical_Care_Declaration_Form.pdf, Maternity_Benefit_Statement_of_Earnings.pdf,
Med 17/18/27 forms, Institution group claim templates, Long/Short Term voucher templates, spectacle
coupon book template, CERTIFICATE_OF_VC.pdf); four `LIST_OF_*.TXT` reference lists and 2
`medical_care_codes*.TXT` rate tables under Short-Term not read; `BenefitsList.xlsx` not read; the
large mixed-content folder `Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/*`
(~28 files, several capabilities' worth) was only partially sampled — items belonging to benefits
specifically (beyond what's listed above) should be revisited in a follow-up Excavator pass.

**Summary:** Extracted from 10 as-is source documents (D1–D10; several with duplicate copies across
folders, resolved to one canonical citation each) covering all three benefit branches (Long-Term,
Short-Term, Industrial) plus the legacy Benefits database schema and the EFT bank-lodgement file
format. Produced **26 Benefit nodes, 55 BusinessRule nodes, 11 Form nodes (6 with full field
transcription of primary-source forms, plus 5 more forms embedded in the Benefits Payable Booklet),
14 DataEntity nodes, 13 Actor nodes, 3 System nodes, 2 Regulation nodes, and 12 Process nodes**
(~136 nodes total), with ~55 edges. One source (D6, `NIS Benefit Calculations.docx`) is flagged as
containing BRD-derived content smuggled into a non-BRD filename — the same pattern previously found
and excluded for the BMAD folder — and needs a human ruling before any capability relies on it
further. Two numeric contradictions (insurable earnings ceiling; OAP rate floor) are surfaced for the
Auditor, not resolved. A substantial backlog of named-but-unread forms and reference files remains
and is logged in the gap ledger for a follow-up pass. **Auditor should not run until the human has
reviewed the D6 flag and the two contradictions above; the gap-ledger items can be closed in a later
Excavator re-run per the pipeline's gap-closure loop.**
