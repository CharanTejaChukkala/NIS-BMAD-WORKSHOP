# 01 — As-Is Extraction (Excavator) — Refunds & Appeals

Capability: **refunds-appeals**. Extracted from SharePoint sources tagged `capability:
refunds-appeals`, `mode: as-is` in `outputs/00_source_registry.md`. All ten distinct documents
identified for this capability in the registry were located and opened; six were fully
text-extractable and are transcribed in full below; four are scanned PDFs with no
machine-extractable text and could not be OCR'd within this session (no local download path was
available to run `tesseract`/`pdftotext` — the MCP `read_resource` call returned no content, and no
`downloadUrl` was exposed to fetch raw bytes). Those four are logged in
`outputs/refunds-appeals/02_gap_ledger.md`, not guessed. BRDs, Blue Prints, and BMAD-output folders
(`08 - Project Management/BRD/BRD Client Copy/Refund Contributions/*`, `.../Complaince, Appeals and
Debt Management/*`, `NIS - External/Blue Prints Documents for NIS Review/*`,
`02 - Analysis and Design/Phase-1 Discovery Blueprint Docs/BP_BRDs/*` and `BP_FRDs/*`) surfaced
repeatedly in SharePoint search results while locating the canonical files (their filenames were
seen, e.g. `NIS_Refund_Contributions_BRD_v1_1.docx`, `NIS_Compliance_Appeals_BRD_v1.2.docx`,
`NIS_Compliance_Appeals_Module_FRD_v1_0.docx`) but **none were opened via `read_resource` and none
are cited below**, per the golden guardrail.

## Sources used (as-is, refunds-appeals)

| ID | File | Path | Status |
|---|---|---|---|
| D1 | Application_for_Undrawn_Benefit.pdf (form code `B700F1 UB R0`) | `NIS - External/Discovery/Refunds and Appeals/Application_for_Undrawn_Benefit.pdf` | Full text read, both parts (a) and (b). **Closes the `benefits` capability's gap-ledger item for this file (see `outputs/benefits/02_gap_ledger.md` §1) — its real home is this capability, not benefits.** |
| D2 | Notice_of_Appeal.pdf (form code `AP1100 F4 R0`) | `NIS - External/Discovery/Refunds and Appeals/Notice_of_Appeal.pdf` | Full text read |
| D3 | REFUND PROCESSING.docx | `NIS - External/Discovery/Refunds and Appeals/REFUND PROCESSING.docx` | Full text read (6 pages) |
| D4 | Template of notification of refund.docx | `NIS - External/Discovery/Refunds and Appeals/Template of notification of refund.docx` | Full text read. Byte-identical mirror at `BMAD-NIS-Repo/Client Documents/Refunds and Appeals/...` per Librarian Human Gate Decision #2 — not separately cited. |
| D5 | Template for notification of non-refund.docx | `NIS - External/Discovery/Refunds and Appeals/Template for notification of non-refund.docx` | Full text read. Mirror at `BMAD-NIS-Repo/Client Documents/...` not separately cited. |
| D6 | UNDRAWN BENEFIT.pptx | `NIS - External/Discovery/Refunds and Appeals/UNDRAWN BENEFIT.pptx` | Full text read (all slides). Mirror at `BMAD-NIS-Repo/Client Documents/...` not separately cited. |
| D7 | Report on decision of Appeal Tribunal.pdf | `NIS - External/Discovery/Refunds and Appeals/Report on decision of Appeal Tribunal.pdf` | **Unreadable — scanned PDF, no extractable text returned. Gap.** Title only used (see A-13 below). |
| D8 | Template of statement for missing or underpaid contributions.pdf | `NIS - External/Discovery/Refunds and Appeals/Template of statement for missing or underpaid contributions.pdf` | **Unreadable — scanned PDF, no extractable text returned. Gap.** Plausibly the "C-19(B)" specimen referenced in D3 (unconfirmed — filename differs from "C-19(B)" naming used in D3's prose). |
| D9 | NOTICE_OF_DISALLOWANCE_VC.pdf | `10 - Client Documents/June 29 2026/NOTICE_OF_DISALLOWANCE_VC.pdf` | **Unreadable — scanned PDF, no extractable text returned. Gap.** Registry tags this specific copy `capability: refunds-appeals`; an identically-named file also sits under `NIS - External/Discovery/Registration/Voluntary Contributor Requirements/`, tagged `capability: registration`. See capability-ownership flag below. |
| D10 | Refund form.pdf | `10 - Client Documents/June 29 2026/Refund form.pdf` | **Unreadable — scanned PDF, no extractable text returned. Gap.** Same filename also appears tagged `cross-cutting` (`Discovery/Reference Files/Updated/Refund form.pdf`) and `benefits` (`Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/Refund form.pdf`) — see duplication flag below. |

## Capability-ownership / duplication flags for the Auditor and human gate

1. **D9 (`NOTICE_OF_DISALLOWANCE_VC.pdf`) is plausibly mis-scoped to refunds-appeals.** "VC" reads as
   "Voluntary Contributor" and the file sits, in its other location, inside a
   `Voluntary Contributor Requirements` folder alongside `FORM_R400F1_VC_R0`, `F7_VC_R0.pdf` —
   registration-module documents. A "Notice of Disallowance" for a Voluntary Contributor
   registration/application looks like a registration-capability artifact that happens to have been
   filed into the `10 - Client Documents/June 29 2026` bucket next to `Refund form.pdf`, causing the
   Librarian to tag that copy `refunds-appeals` by folder proximity rather than subject matter. Both
   copies are unreadable scans, so this cannot be confirmed from content in this pass. **Recommend
   the human gate decide true ownership once OCR'd**; not force-fit into either graph here — logged
   as a node only under "existence attested, content unread" (F-7 below).
2. **D10 (`Refund form.pdf`) is duplicated across three capability tags** (refunds-appeals,
   cross-cutting, benefits) at three different paths, all unreadable scans. Per Librarian Human Gate
   Decision #2, duplicate resolution is deferred to the Excavator; since content cannot be read in
   any copy this pass, no resolution is possible yet. Recommend OCR-ing the refunds-appeals-tagged
   copy first (most likely true home, given the sibling `NOTICE_OF_DISALLOWANCE_VC.pdf` and the
   process fit with D3's `CR-66` application) and treating the other two as confirmed duplicates once
   read.
3. **D1 (`Application_for_Undrawn_Benefit.pdf`) closes a real gap opened by the `benefits`
   capability.** The benefits Excavator/Auditor pass inferred a placeholder Benefit node (`B-26`,
   "Undrawn Benefit") from a form (`P300F3`) that does not itself state undrawn-benefit eligibility
   rules, and flagged `Application_for_Undrawn_Benefit.pdf` as an unread source filed under
   refunds-appeals. That file has now been read in full here (D1) and corroborated by D6 (`UNDRAWN
   BENEFIT.pptx`). See Benefit node `B-1` and its rules `BR-13`–`BR-18` below. **This does not edit
   `outputs/benefits/01_asis.md`** (capability runs do not reach into each other's files); it is
   surfaced here for the Auditor/Weaver to cross-link `benefits.B-26` to `refunds-appeals.B-1` at the
   appropriate stage.

## Nodes

### Actor nodes

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| A-1 | Actor | — | Insured Person / Applicant / Claimant | as-is | attested | {D1, "Particulars of Applicant"}; {D3, "The insured person is required to complete an application form"} |
| A-2 | Actor | — | Employer (Principal Employer / Secondary Employer) | as-is | attested | {D3, "Name of the employers... Principal Employer... Secondary Employer"}; {D4, "Principal Employer: Office Machines Electronics Laboratory... Secondary Employer: Guyana Defence Force"} |
| A-3 | Actor | — | General Manager (GM), National Insurance | as-is | attested | {D1, "For Official Use — General Manager"}; {D2, "decision of the General Manager"; "To: The General Manager, National Insurance, P.O. Box 101135, Georgetown"} |
| A-4 | Actor | — | Compliance Section, Georgetown Local Office | as-is | attested | {D3, "The Compliance Section of the Georgetown Local Office processes application for refunds"} |
| A-5 | Actor | — | Inspector | as-is | attested | {D3, "the application is then sent to the relevant inspector for processing"} |
| A-6 | Actor | — | Senior Inspector | as-is | attested | {D3, "The supervisor (Senior Inspector) will route all documents..."} |
| A-7 | Actor | — | Chief Inspector | as-is | attested | {D3, "routes to the office of the Chief Inspector"}; {D4, memo signature block, "From: Chief Inspector"} |
| A-8 | Actor | — | Head Clerk | as-is | attested | {D3, "The head clerk prepares an internal memorandum..."}; {D4, "Checked by: Head Clerk"; outgoing letter signed "Head Clerk, Compliance Processing Unit"} |
| A-9 | Actor | — | Clerical Officer | as-is | attested | {D3, internal memo signature order item 1}; {D4, "Prepared by: Clerical Officer"} |
| A-10 | Actor | — | Head Office Manager | as-is | attested | {D3, internal memo signature order item 5} |
| A-11 | Actor | — | Finance Controller | as-is | attested | {D3, "The head clerk prepares an internal memorandum to the Finance Controller"}; {D4, "TO: Finance Controller"} |
| A-12 | Actor | — | Appellant / Representative | as-is | attested | {D2, "Signature of Appellant/Representative"} |
| A-13 | Actor | — | Appeal Tribunal | as-is | inferred | {D7, filename/title only — "Report on decision of Appeal Tribunal.pdf"; document body unreadable, existence and title attested, composition/process not confirmed from this capability's own sources} |
| A-14 | Actor | — | Personal Representative / Administrator / Legatee / Creditor (claim-capacity options for an Undrawn Benefit applicant not related to the deceased) | as-is | attested | {D1, Q12, "If not related, in what capacity are you making claim: Personal Representative, Administrator, Legatee, Creditor"} |

### Regulation nodes

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| R-1 | Regulation | Cap. 36:01 | National Insurance and Social Security Act, 1969 | as-is | attested | {D1, header}; {D2, header}; {D3, "as guided by the National Insurance and Social Security Laws; Chapter 36:01"} |
| R-2 | Regulation | Reg. 5(4) | National Insurance and Social Security (Contributions) Regulation, Chapter 36:01 — refund-of-erroneous-contribution provision: "A person desiring to apply for the return of any contribution paid under an erroneous belief as aforesaid shall make the application within five years from the date the error was made in such form and in such manner as the Board may from time to time determine" | as-is | attested | {D3, verbatim quote, p.1}; {D5, same regulation cited verbatim in the non-refund letter} |

### Process nodes

| id | type | name | mode | attested? | citation |
|---|---|---|---|---|---|
| P-1 | Process | Refund processing — Category 1: dual employer, same/overlapping remittance period | as-is | attested | {D3, "CATEGORY 1 - REFUND BY DUAL EMPLOYER..."} |
| P-2 | Process | Refund processing — Category 2: Over-60 refund (deduction made/remitted after insured person turned 60) | as-is | attested | {D3, "CATEGORY 2 - OVER SIXTY (60) REFUND"} |
| P-3 | Process | Refund processing — Category 3: employer remitted for a secondary/part-time employee already covered by a principal employer | as-is | attested | {D3, "CATEGORY 3 - EMPLOYERS WHO REMIT PAYMENT FOR SECONDARY/PARTTIME EMPLOYEES"} |
| P-4 | Process | Refund processing — Category 4: employer remitted 8.4% for an employee already over 60 (differential refund) | as-is | attested | {D3, "CATEGORY 4 - EMPLOYER WHO REMITS 8.4% PAYMENT FOR PERSONS OVER SIXTY (60)"} |
| P-5 | Process | Refund non-entitlement determination and notification (5-year window lapsed) | as-is | attested | {D3, "NON-ENTITLEMENT OF REFUND - DUAL EMPLOYER"}; {D5, full letter} |
| P-6 | Process | Appeal against a General Manager decision (Notice of Appeal filing, 2-month deadline) | as-is | attested | {D2, full form and note} |
| P-7 | Process | Undrawn Benefit claim (deceased insured person's uncollected benefit) | as-is | attested | {D1, full form}; {D6, full deck} |

### BusinessRule nodes

| id | type | name | mode | attested? | citation |
|---|---|---|---|---|---|
| BR-1 | BusinessRule | Refund application deadline: 5 years from the date the contribution error was made (Reg. 5(4)) | as-is | attested | {D3, p.1, verbatim quote} |
| BR-2 | BusinessRule | Category 1 (dual employer) refund amount: entire employee-share deduction (5.6%) refunded once investigation confirms a deduction was made and remitted to the fund for the same/overlapping period by two employers | as-is | attested | {D3, "CATEGORY 1", "will be refunded the entire sum deducted from his/her earnings (i.e. 5.6%)"} |
| BR-3 | BusinessRule | Category 2 (over-60) refund amount: entire employee-share deduction (5.6%) refunded for contributions deducted and remitted after the insured person attained age 60 | as-is | attested | {D3, "CATEGORY 2", "will be refunded the entire sum deducted from his/her earnings (i.e. 5.6%)... after he/she attained the age of sixty (60)"} |
| BR-4 | BusinessRule | Category 3 (secondary employer) refund amount: employer refunded the entire employer-share (8.4%) remitted in respect of an employee already covered by a principal employer; refund made payable to the employer, not the employee | as-is | attested | {D3, "CATEGORY 3", "refunded the entire sum remitted in respect on the employee, i.e. 8.4%... refund will be prepared and made payable to the employer"} |
| BR-5 | BusinessRule | Category 4 (over-60 employer differential) refund amount: employer refunded the difference between the 8.4% employer rate paid and the 1.5% employer rate payable for an employee already over 60, subject to the same 5-year application window; refund made payable to the employer | as-is | attested | {D3, "CATEGORY 4", "refunded the difference between 8.4% paid and 1.5% payable... provided that the application is made within the five (5) years"} |
| BR-6 | BusinessRule | Refund application (CR-66 / form code `C100F66CR RO`) required fields: Name, Address, Date of application, NIS number, Period of the refund, Telephone number, Name of the employer(s), Address of the employer(s), Signature of applicant | as-is | attested | {D3, "The applicant completes said form with the following information; a.-i."} |
| BR-7 | BusinessRule | Refund evidence requirement: applicant must tender evidence of employment (payslip(s) and/or a job letter or job offer) before the application is routed to an inspector | as-is | attested | {D3, "Once the application form is properly completed and the insured person has tendered evidence of employment such as a payslip(s) and or a job letter or job offer..."} |
| BR-8 | BusinessRule | Refund internal approval/routing chain: Inspector examines entitlement and completes the C-19(B) over/under/non-payment form → submits memorandum + CR-66 + C-19(B) + supporting docs to Senior Inspector → Chief Inspector → Head Clerk (who drafts the memo to the Finance Controller); the memo requires signatures in order — Clerical Officer, Head Clerk, Senior Inspector, Chief Inspector, Head Office Manager | as-is | attested | {D3, "The inspector will submit to their supervisor..."; "must have the following signatures in the following order"}; {D4, memo signature block matches the same order} |
| BR-9 | BusinessRule | Refund notification letter to applicant must state: date, reference number, NIS number, name of applicant, address of applicant, the sum to be refunded, name of employer, period of refund, and instruction on when/where (Finance Department) and what documents to bring | as-is | attested | {D3, "an official letter... clearly stating the following"}; {D4, outgoing letter matches all elements plus "after seven (7) working days on receipt of this letter... valid form of identification and NIS card"} |
| BR-10 | BusinessRule | Refund non-entitlement rule: if the inspector determines the claim period falls outside the 5-year Reg. 5(4) window, a report goes from Inspector → Senior Inspector → Chief Inspector's office, which issues an official non-entitlement letter to the applicant citing Reg. 5(4) verbatim | as-is | attested | {D3, "NON-ENTITLEMENT OF REFUND - DUAL EMPLOYER"}; {D5, full letter, cites Reg. 5(4) verbatim and states "you are not entitled to a Refund of Contribution payment"} |
| BR-11 | BusinessRule | Notice of Appeal filing deadline: must be given within two months after the General Manager's decision; supporting documents must be submitted to the nearest NIS office together with the Notice of Appeal; appellants may attach separate sheets if space is inadequate | as-is | attested | {D2, "NOTE: Notice of Appeal must be given within two months..."} |
| BR-12 | BusinessRule | Notice of Appeal is addressed to the General Manager, National Insurance, P.O. Box 101135, Georgetown, and must state the date of the decision being appealed, the claim it relates to, and the grounds of appeal, each instance signed by the Appellant/Representative | as-is | attested | {D2, full form text} |
| BR-13 | BusinessRule | Undrawn Benefit definition: unpaid amounts a deceased person was eligible to receive but did not collect before death; outstanding/uncashed payment vouchers must be returned to the Scheme, but the entitled undrawn amount may still be claimed | as-is | attested | {D6, "DEFINITION" slide} |
| BR-14 | BusinessRule | Undrawn Benefit entitlement: paid to the person who has met, or is liable to meet, the cost of the deceased's funeral expenses | as-is | attested | {D6, "ENTITLEMENT" slide}; corroborated {D1, Q15, "the person who has paid or is liable to pay the cost of the funeral expenses"} |
| BR-15 | BusinessRule | Undrawn Benefit required documents: completed application claim form, the pensioner's death certificate, the deceased's NIS card (if applicable), burial receipts, a valid form of identification; if the undrawn benefit exceeds $750,000, a letter of administration is additionally required | as-is | attested | {D6, "APPLICATION" slide}; corroborated {D1, "documents listed below should be attached... death certificate, marriage certificate if applicant is wife, uncashed vouchers, copy of Probate if granted"} |
| BR-16 | BusinessRule | Undrawn Benefit calculation convention: benefit period is pro-rated using 26 benefit days per month / 6 benefit days per week, excluding Sundays or other General-Manager-determined rest days from the day count, applied to the deceased's last-approved periodic benefit rate for the unpaid period between last payment and date of death | as-is | attested | {D6, "CALCULATION" slides, both worked examples (Old Age Pension and Invalidity Pension)} |
| BR-17 | BusinessRule | Undrawn Benefit approval: the General Manager examines the claim and attached documents and certifies in writing that the claim is "in order for payment"; Benefits section then records the payment (date, B.P.V. number, type of benefit, amount) once prepared and checked | as-is | attested | {D1, "For Official Use" block and "To be completed by Benefits — Record of Payment" block, full text} |
| BR-18 | BusinessRule (single-example, flagged) | Undrawn Benefit — Old Age Grant example: where a person became eligible for an Old Age Grant but died before receiving the (lump-sum) payment, the full grant amount is payable as the undrawn benefit | as-is | inferred | {D6, "Mr. Paul Henry" example} — only one illustrative example given; not stated as a general rule distinct from BR-16's periodic-benefit pro-ration, so generalising it beyond this example is an inference, flagged for Auditor/SME confirmation |

### Form nodes (fields transcribed where the underlying document was read)

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| F-1 | Form | B700F1 UB R0 (a) | Application for Undrawn Benefit — Particulars of Deceased/Applicant (part a) | as-is | attested | {D1, full form} |
| F-1 fields | — | — | Part (a) — Particulars of Deceased Insured Person: 1. Name of deceased person; 2. National Insurance No.; 3. Address; 4. Date of Birth (D/M/Y); Date of Death (D/M/Y); 5. Cause of Death (free text); 6. Was the deceased in receipt of any benefit? (Y/N); 7. Have you in your possession any uncashed payment vouchers issued in the name of the deceased? (Y/N — if so, return voucher(s) with application). Particulars of Applicant: 8. Name of Applicant; 9. Address; 10. Are you related to the deceased insured person? (Y/N); 11. If you are, in what capacity? (free text); 12. If not related, in what capacity are you making claim: Personal Representative / Administrator, Legatee, Creditor; 13. Did the deceased leave a Will? (Y/N); 14. If Probate/Letters of Administration granted, name(s) and address(es) of Executor(s)/Administrator(s) (up to 3 rows); 15. Name and Address of the person who has paid/is liable to pay the funeral expenses; 16. Declaration statement + Applicant Signature + ID/Passport # + Date. Attachment checklist: copy of death certificate; copy of marriage certificate (if applicant is wife); uncashed payment vouchers; copy of Probate (if granted) | as-is | attested | {D1, full form text} |
| F-1 (b) fields | — | — | Part (b) — For Official Use: General Manager certification block ("I have examined the above claim and the attached documents and hereby certify that the claim submitted by ___ is in order for payment of ___ Benefit for the period ___ to ___. Kindly approve payment."), Prepared by/Signature/Date, Approved by/General Manager/Date. "To be completed by Benefits — Record of Payment": Date, B.P.V. No., Type of Benefit, Amount, Prepared by, Checked by | as-is | attested | {D1, full form text, "(b)" page} |
| F-2 | Form | AP1100 F 4 R0 | Notice of Appeal | as-is | attested | {D2, full form} |
| F-2 fields | — | — | Name of Appellant; National Insurance Number; Address; statement of appeal against a decision of the General Manager made on [day] of [month] 20[__] in respect of a claim for [free text]; Date + Signature of Appellant/Representative (first instance); Grounds of Appeal (free text, multiple lines); Date + Signature of Appellant/Representative (second instance); addressee "To: The General Manager, National Insurance, P.O. Box 101135, Georgetown"; printed note on the 2-month filing deadline, on submitting supporting documents to the nearest NIS office, and on attaching separate sheets if needed | as-is | attested | {D2, full form text} |
| F-3 | Form | C100F66CR R0 (internally "CR-66") | Application for Refund (of contributions) | as-is | attested (fields only, as enumerated by D3; standalone form layout not itself located — see gap ledger) | {D3, "The applicant completes said form with the following information; a.-i."} |
| F-3 fields | — | — | a. Name; b. Address; c. Date of application; d. NIS number; e. Period of the refund; f. Telephone number; g. Name of the employers; h. Address of the employers; i. Signature of applicant | as-is | attested | {D3, list a-i} |
| F-4 | Form | C-19(B) (informal name; "the over/under/non-payment form") | Over/Under/Non-Payment Form | as-is | inferred | {D3, "The inspector will process said application form for refund making sure to complete the over/under/non-payment form commonly known as the C-19(B) (see attached specimen)"} — purpose described (informs management of earnings paid, insurable earnings, contributions payable vs. paid, and the difference) but its own field-by-field layout was not transcribed; the "attached specimen" referenced in D3 was not provided in the text extracted from this document. Logged as a gap. |
| F-5 | Form | — (untitled internal template) | Internal Memorandum (Chief Inspector → Finance Controller) + outgoing Refund Notification Letter | as-is | attested | {D4, full text, both parts} |
| F-5 fields | — | — | Memo: TO (Finance Controller); FROM (Chief Inspector); Ref # (O/S number); DATE; SUBJECT (Refund for Employee: name + NIS number; Principal Employer name + registration number; Secondary Employer name + registration number); body narrative naming the overpaying employer, period, and amount to be refunded, and the payee; reference to an attached C19(B); signature blocks in order — Clerical Officer (Prepared by), Head Clerk (Checked by), Senior Inspector (Submitted by), Chief Inspector, Head Office Manager. Letter: date; O/S reference; NIS#; addressee name & address; body stating refund amount authorised, the overpaying employer, and the period; pickup instructions (Finance Department address, 7 working days after receipt, bring valid ID + NIS card); signed "Head Clerk, Compliance Processing Unit, National Insurance Scheme" | as-is | attested | {D4, full text} |
| F-6 | Form | — (untitled internal template) | Non-Refund Notification Letter | as-is | attested | {D5, full text} |
| F-6 fields | — | — | Date; N.I.S.# (addressee); addressee name & address; body: reference to applicant's application date, the overpaying employer name, and the claimed period; verbatim quotation of Contributions Regulation 5(4); non-entitlement determination naming the specific disallowed period | as-is | attested | {D5, full text} |
| F-7 | Form | — | Notice of Disallowance (Voluntary Contributor) | as-is | inferred | {D9, filename/title only — content unreadable, scanned PDF. Existence attested; fields not transcribed; capability ownership itself flagged as ambiguous, see flag §1 above} |
| F-8 | Form | — | Refund form (generic; possibly the CR-66/`C100F66CR R0` specimen, unconfirmed) | as-is | inferred | {D10, filename/title only — content unreadable, scanned PDF. Existence attested; fields not transcribed} |

### Benefit node

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| B-1 | Benefit | — | Undrawn Benefit (unpaid benefit amounts of a deceased insured person/pensioner, claimable by whoever bore the funeral cost) | as-is | attested | {D1, full form}; {D6, full deck} — see cross-capability note: closes `benefits` capability's placeholder `B-26` (see flag §3 above) |

## Edges

- P-1, P-2, P-3, P-4 --governedBy--> R-2 (Reg. 5(4)), BR-1 (5-year deadline)
- P-1 --hasRule--> BR-2
- P-2 --hasRule--> BR-3
- P-3 --hasRule--> BR-4
- P-4 --hasRule--> BR-5
- P-1..P-4 --requiresForm--> F-3 (CR-66), F-4 (C-19(B))
- P-1..P-4 --hasRule--> BR-6 (required fields), BR-7 (evidence requirement), BR-8 (approval chain), BR-9 (notification letter content)
- P-1..P-4 --producesForm--> F-5 (memo + refund letter)
- A-1 (Applicant) --submits--> F-3 (CR-66)
- A-2 (Employer) --submits--> P-3, P-4 (as claimant in Categories 3/4); --receives--> F-5 (refund payee in Cat. 3/4 per BR-4/BR-5)
- A-4 (Compliance Section) --owns--> P-1..P-5
- A-5 (Inspector) --examines--> F-3; --completes--> F-4
- A-5 --routesTo--> A-6 (Senior Inspector) --routesTo--> A-7 (Chief Inspector) --routesTo--> A-8 (Head Clerk) --draftsMemoTo--> A-11 (Finance Controller)
- A-9 (Clerical Officer), A-8, A-6, A-7, A-10 (Head Office Manager) --sign--> F-5 (memo, in that order per BR-8)
- P-5 --governedBy--> R-2, BR-1
- P-5 --hasRule--> BR-10
- P-5 --producesForm--> F-6
- A-7 (Chief Inspector) --issues--> F-6 (non-entitlement letter)
- P-6 --appealsDecisionOf--> A-3 (General Manager)
- P-6 --hasRule--> BR-11, BR-12
- P-6 --producesForm--> F-2 (Notice of Appeal)
- A-12 (Appellant/Representative) --submits--> F-2
- A-13 (Appeal Tribunal, inferred) --possiblyDecidesAppealFrom--> A-3 (unconfirmed from this capability's own readable sources; see gap ledger)
- P-7 --hasRule--> BR-13, BR-14, BR-15, BR-16, BR-17, BR-18
- P-7 --producesForm--> F-1
- A-3 (General Manager) --approves--> F-1 part (b) (Undrawn Benefit payment)
- A-1/A-14 (Applicant / capacity roles) --submits--> F-1
- B-1 (Undrawn Benefit) --claimedVia--> P-7, F-1
- B-1 --hasRule--> BR-13, BR-14, BR-15, BR-16, BR-17, BR-18
- R-1 (Cap. 36:01) --governs--> R-2, BR-1, BR-11 (statutory basis referenced by all three)

```json
{
  "capability": "refunds-appeals",
  "generated_by": "Excavator",
  "sources": [
    {"id": "D1", "file": "Application_for_Undrawn_Benefit.pdf", "form_code": "B700F1 UB R0", "path": "NIS - External/Discovery/Refunds and Appeals/Application_for_Undrawn_Benefit.pdf", "status": "read_full"},
    {"id": "D2", "file": "Notice_of_Appeal.pdf", "form_code": "AP1100 F 4 R0", "path": "NIS - External/Discovery/Refunds and Appeals/Notice_of_Appeal.pdf", "status": "read_full"},
    {"id": "D3", "file": "REFUND PROCESSING.docx", "path": "NIS - External/Discovery/Refunds and Appeals/REFUND PROCESSING.docx", "status": "read_full"},
    {"id": "D4", "file": "Template of notification of refund.docx", "path": "NIS - External/Discovery/Refunds and Appeals/Template of notification of refund.docx", "status": "read_full"},
    {"id": "D5", "file": "Template for notification of non-refund.docx", "path": "NIS - External/Discovery/Refunds and Appeals/Template for notification of non-refund.docx", "status": "read_full"},
    {"id": "D6", "file": "UNDRAWN BENEFIT.pptx", "path": "NIS - External/Discovery/Refunds and Appeals/UNDRAWN BENEFIT.pptx", "status": "read_full"},
    {"id": "D7", "file": "Report on decision of Appeal Tribunal.pdf", "path": "NIS - External/Discovery/Refunds and Appeals/Report on decision of Appeal Tribunal.pdf", "status": "unreadable_scan"},
    {"id": "D8", "file": "Template of statement for missing or underpaid contributions.pdf", "path": "NIS - External/Discovery/Refunds and Appeals/Template of statement for missing or underpaid contributions.pdf", "status": "unreadable_scan"},
    {"id": "D9", "file": "NOTICE_OF_DISALLOWANCE_VC.pdf", "path": "10 - Client Documents/June 29 2026/NOTICE_OF_DISALLOWANCE_VC.pdf", "status": "unreadable_scan", "flag": "possible capability mis-tag, see flag 1"},
    {"id": "D10", "file": "Refund form.pdf", "path": "10 - Client Documents/June 29 2026/Refund form.pdf", "status": "unreadable_scan", "flag": "duplicated across 3 capability tags, see flag 2"}
  ],
  "nodes": [
    {"id": "A-1", "type": "Actor", "name": "Insured Person / Applicant / Claimant", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "Particulars of Applicant"}},
    {"id": "A-2", "type": "Actor", "name": "Employer (Principal / Secondary)", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "Name/Address of the employers"}},
    {"id": "A-3", "type": "Actor", "name": "General Manager (GM)", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "For Official Use - General Manager"}},
    {"id": "A-4", "type": "Actor", "name": "Compliance Section, Georgetown Local Office", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "opening paragraph"}},
    {"id": "A-5", "type": "Actor", "name": "Inspector", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "relevant inspector for processing"}},
    {"id": "A-6", "type": "Actor", "name": "Senior Inspector", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "supervisor (Senior Inspector)"}},
    {"id": "A-7", "type": "Actor", "name": "Chief Inspector", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "office of the Chief Inspector"}},
    {"id": "A-8", "type": "Actor", "name": "Head Clerk", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "head clerk prepares internal memorandum"}},
    {"id": "A-9", "type": "Actor", "name": "Clerical Officer", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "Prepared by: Clerical Officer"}},
    {"id": "A-10", "type": "Actor", "name": "Head Office Manager", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "signature order item 5"}},
    {"id": "A-11", "type": "Actor", "name": "Finance Controller", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "TO: Finance Controller"}},
    {"id": "A-12", "type": "Actor", "name": "Appellant / Representative", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "Signature of Appellant/Representative"}},
    {"id": "A-13", "type": "Actor", "name": "Appeal Tribunal", "mode": "as-is", "attested": false, "citation": {"file": "D7", "locator": "filename/title only, body unreadable"}},
    {"id": "A-14", "type": "Actor", "name": "Personal Representative / Administrator / Legatee / Creditor", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "Q12"}},
    {"id": "R-1", "type": "Regulation", "code": "Cap. 36:01", "name": "National Insurance and Social Security Act, 1969", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "opening paragraph"}},
    {"id": "R-2", "type": "Regulation", "code": "Reg. 5(4)", "name": "National Insurance and Social Security (Contributions) Regulation - refund of erroneous contribution", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "p.1, verbatim quote"}},
    {"id": "P-1", "type": "Process", "name": "Refund processing - Category 1: dual employer overlapping remittance", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "CATEGORY 1"}},
    {"id": "P-2", "type": "Process", "name": "Refund processing - Category 2: over-60 refund", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "CATEGORY 2"}},
    {"id": "P-3", "type": "Process", "name": "Refund processing - Category 3: secondary/part-time employee employer refund", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "CATEGORY 3"}},
    {"id": "P-4", "type": "Process", "name": "Refund processing - Category 4: over-60 employer differential refund", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "CATEGORY 4"}},
    {"id": "P-5", "type": "Process", "name": "Refund non-entitlement determination and notification", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "NON-ENTITLEMENT OF REFUND"}},
    {"id": "P-6", "type": "Process", "name": "Appeal against a General Manager decision", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "full form and note"}},
    {"id": "P-7", "type": "Process", "name": "Undrawn Benefit claim", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "full form"}},
    {"id": "BR-1", "type": "BusinessRule", "name": "Refund application deadline: 5 years from date of error (Reg. 5(4))", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "p.1"}},
    {"id": "BR-2", "type": "BusinessRule", "name": "Category 1 refund: entire 5.6% employee-share deduction refunded", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "CATEGORY 1"}},
    {"id": "BR-3", "type": "BusinessRule", "name": "Category 2 refund: entire 5.6% employee-share deduction refunded for post-60 deductions", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "CATEGORY 2"}},
    {"id": "BR-4", "type": "BusinessRule", "name": "Category 3 refund: employer refunded entire 8.4% for a secondary employee, payable to employer", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "CATEGORY 3"}},
    {"id": "BR-5", "type": "BusinessRule", "name": "Category 4 refund: employer refunded 8.4% minus 1.5% differential for an over-60 employee", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "CATEGORY 4"}},
    {"id": "BR-6", "type": "BusinessRule", "name": "CR-66 (C100F66CR RO) required fields a-i", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "list a-i"}},
    {"id": "BR-7", "type": "BusinessRule", "name": "Refund evidence requirement: payslip(s) and/or job letter/offer", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "evidence of employment"}},
    {"id": "BR-8", "type": "BusinessRule", "name": "Refund approval/routing chain and memo signature order", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "signatures in the following order"}},
    {"id": "BR-9", "type": "BusinessRule", "name": "Refund notification letter required content", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "official letter... clearly stating"}},
    {"id": "BR-10", "type": "BusinessRule", "name": "Non-entitlement determination and letter issuance rule", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "full letter"}},
    {"id": "BR-11", "type": "BusinessRule", "name": "Notice of Appeal 2-month filing deadline", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "NOTE"}},
    {"id": "BR-12", "type": "BusinessRule", "name": "Notice of Appeal addressee and required content", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "full form text"}},
    {"id": "BR-13", "type": "BusinessRule", "name": "Undrawn Benefit definition", "mode": "as-is", "attested": true, "citation": {"file": "D6", "locator": "DEFINITION slide"}},
    {"id": "BR-14", "type": "BusinessRule", "name": "Undrawn Benefit entitlement: payee who bore funeral cost", "mode": "as-is", "attested": true, "citation": {"file": "D6", "locator": "ENTITLEMENT slide"}},
    {"id": "BR-15", "type": "BusinessRule", "name": "Undrawn Benefit required documents (incl. $750,000 letter-of-administration threshold)", "mode": "as-is", "attested": true, "citation": {"file": "D6", "locator": "APPLICATION slide"}},
    {"id": "BR-16", "type": "BusinessRule", "name": "Undrawn Benefit calculation convention (26 days/month, 6 days/week)", "mode": "as-is", "attested": true, "citation": {"file": "D6", "locator": "CALCULATION slides"}},
    {"id": "BR-17", "type": "BusinessRule", "name": "Undrawn Benefit GM approval and Benefits payment recording", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "For Official Use / Record of Payment"}},
    {"id": "BR-18", "type": "BusinessRule", "name": "Undrawn Benefit - Old Age Grant single-example generalisation (flagged)", "mode": "as-is", "attested": false, "citation": {"file": "D6", "locator": "Mr. Paul Henry example"}},
    {"id": "F-1", "type": "Form", "code": "B700F1 UB R0", "name": "Application for Undrawn Benefit", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "full form, parts (a) and (b)"}},
    {"id": "F-2", "type": "Form", "code": "AP1100 F 4 R0", "name": "Notice of Appeal", "mode": "as-is", "attested": true, "citation": {"file": "D2", "locator": "full form"}},
    {"id": "F-3", "type": "Form", "code": "C100F66CR R0", "name": "Application for Refund (CR-66)", "mode": "as-is", "attested": true, "citation": {"file": "D3", "locator": "list a-i (fields only, standalone layout not located)"}},
    {"id": "F-4", "type": "Form", "code": "C-19(B)", "name": "Over/Under/Non-Payment Form", "mode": "as-is", "attested": false, "citation": {"file": "D3", "locator": "purpose described, specimen not provided"}},
    {"id": "F-5", "type": "Form", "name": "Internal Memorandum + Refund Notification Letter template", "mode": "as-is", "attested": true, "citation": {"file": "D4", "locator": "full text"}},
    {"id": "F-6", "type": "Form", "name": "Non-Refund Notification Letter template", "mode": "as-is", "attested": true, "citation": {"file": "D5", "locator": "full text"}},
    {"id": "F-7", "type": "Form", "name": "Notice of Disallowance (Voluntary Contributor)", "mode": "as-is", "attested": false, "citation": {"file": "D9", "locator": "filename/title only, unreadable"}},
    {"id": "F-8", "type": "Form", "name": "Refund form (generic, unconfirmed)", "mode": "as-is", "attested": false, "citation": {"file": "D10", "locator": "filename/title only, unreadable"}},
    {"id": "B-1", "type": "Benefit", "name": "Undrawn Benefit", "mode": "as-is", "attested": true, "citation": {"file": "D1", "locator": "full form"}, "cross_capability_note": "closes benefits capability's placeholder B-26"}
  ],
  "edges": [
    {"from": "P-1", "to": "R-2", "relation": "governedBy"},
    {"from": "P-2", "to": "R-2", "relation": "governedBy"},
    {"from": "P-3", "to": "R-2", "relation": "governedBy"},
    {"from": "P-4", "to": "R-2", "relation": "governedBy"},
    {"from": "P-1", "to": "BR-2", "relation": "hasRule"},
    {"from": "P-2", "to": "BR-3", "relation": "hasRule"},
    {"from": "P-3", "to": "BR-4", "relation": "hasRule"},
    {"from": "P-4", "to": "BR-5", "relation": "hasRule"},
    {"from": "P-1", "to": "F-3", "relation": "requiresForm"},
    {"from": "P-2", "to": "F-3", "relation": "requiresForm"},
    {"from": "P-3", "to": "F-3", "relation": "requiresForm"},
    {"from": "P-4", "to": "F-3", "relation": "requiresForm"},
    {"from": "P-1", "to": "F-4", "relation": "requiresForm"},
    {"from": "P-1", "to": "F-5", "relation": "producesForm"},
    {"from": "A-1", "to": "F-3", "relation": "submits"},
    {"from": "A-2", "to": "P-3", "relation": "claimsVia"},
    {"from": "A-2", "to": "P-4", "relation": "claimsVia"},
    {"from": "A-4", "to": "P-1", "relation": "owns"},
    {"from": "A-5", "to": "F-3", "relation": "examines"},
    {"from": "A-5", "to": "F-4", "relation": "completes"},
    {"from": "A-5", "to": "A-6", "relation": "routesTo"},
    {"from": "A-6", "to": "A-7", "relation": "routesTo"},
    {"from": "A-7", "to": "A-8", "relation": "routesTo"},
    {"from": "A-8", "to": "A-11", "relation": "draftsMemoTo"},
    {"from": "P-5", "to": "R-2", "relation": "governedBy"},
    {"from": "P-5", "to": "BR-10", "relation": "hasRule"},
    {"from": "P-5", "to": "F-6", "relation": "producesForm"},
    {"from": "A-7", "to": "F-6", "relation": "issues"},
    {"from": "P-6", "to": "A-3", "relation": "appealsDecisionOf"},
    {"from": "P-6", "to": "BR-11", "relation": "hasRule"},
    {"from": "P-6", "to": "BR-12", "relation": "hasRule"},
    {"from": "P-6", "to": "F-2", "relation": "producesForm"},
    {"from": "A-12", "to": "F-2", "relation": "submits"},
    {"from": "A-13", "to": "A-3", "relation": "possiblyDecidesAppealFrom"},
    {"from": "P-7", "to": "BR-13", "relation": "hasRule"},
    {"from": "P-7", "to": "BR-14", "relation": "hasRule"},
    {"from": "P-7", "to": "BR-15", "relation": "hasRule"},
    {"from": "P-7", "to": "BR-16", "relation": "hasRule"},
    {"from": "P-7", "to": "BR-17", "relation": "hasRule"},
    {"from": "P-7", "to": "BR-18", "relation": "hasRule"},
    {"from": "P-7", "to": "F-1", "relation": "producesForm"},
    {"from": "A-3", "to": "F-1", "relation": "approves"},
    {"from": "A-1", "to": "F-1", "relation": "submits"},
    {"from": "B-1", "to": "P-7", "relation": "claimedVia"},
    {"from": "B-1", "to": "F-1", "relation": "claimedVia"},
    {"from": "R-1", "to": "R-2", "relation": "governs"},
    {"from": "R-1", "to": "BR-1", "relation": "governs"},
    {"from": "R-1", "to": "BR-11", "relation": "governs"}
  ]
}
```

## GATE — AWAITING HUMAN REVIEW

**Inferred items requiring sign-off:**
- `A-13` (Appeal Tribunal) — existence inferred from a filename only; the body of D7 could not be
  read this pass, so its composition/process is not attested from this capability's own sources
  (though it is independently and richly attested in `outputs/cross-cutting/01_asis.md`
  `ACT-20`/`BR-46`-`BR-48`/`PROC-3` from the Cap. 36:01 Act and its subsidiary regulations — not
  merged here per the guardrail that cross-capability entity resolution is the Weaver's job, but
  flagged for the Auditor to note the corroboration).
- `F-4` (C-19(B) over/under/non-payment form) — described but not transcribed; its own layout was
  never located.
- `F-7`, `F-8` — existence-only nodes for D9/D10 (unreadable scans); no fields attested.
- `BR-18` — single-example generalisation about Old Age Grant undrawn-benefit treatment; flagged
  as inferred rather than a stated general rule.

**Gaps (see `outputs/refunds-appeals/02_gap_ledger.md` for full detail):**
- 4 of 10 source documents are scanned PDFs with no machine-extractable text and could not be OCR'd
  in this session (no local file access / no `downloadUrl` exposed by the MCP connector): `Report on
  decision of Appeal Tribunal.pdf`, `Template of statement for missing or underpaid
  contributions.pdf`, `NOTICE_OF_DISALLOWANCE_VC.pdf`, `Refund form.pdf`.
- Capability ownership of `NOTICE_OF_DISALLOWANCE_VC.pdf` is ambiguous (refunds-appeals vs.
  registration) — flagged, not force-fit.
- `Refund form.pdf` is duplicated across three capability tags (refunds-appeals, cross-cutting,
  benefits), all unreadable — flagged, not resolved.
- The standalone `C100F66CR R0` (CR-66) form PDF and the `C-19(B)` specimen referenced in D3's prose
  were not located as separate files in this capability's tagged source set.

**Summary:** 10 source documents tagged `capability: refunds-appeals, mode: as-is` in the source
registry were located and opened. Six were fully text-extractable and transcribed in full,
producing 14 Actor, 2 Regulation, 7 Process, 18 BusinessRule, 8 Form (6 with fields, 2
existence-only), and 1 Benefit node, plus ~40 edges. Critically, `Application_for_Undrawn_Benefit.pdf`
(D1, form `B700F1 UB R0`) — flagged as an unread gap by the `benefits` capability's Auditor pass —
was located at its correctly-tagged home in this capability and read in full, closing that gap with
a real citation (`B-1`, `BR-13`–`BR-18`, `F-1`); this is surfaced for the Auditor/Weaver to cross-link
to `benefits.B-26`, not merged directly. Four documents (all scanned PDFs) could not be read and are
logged as gaps rather than guessed. Two capability-ownership/duplication ambiguities are flagged for
human decision rather than force-fit. No BRD/Blue Prints/BMAD content was opened. The Auditor should
run next, but only after this gate is reviewed.
