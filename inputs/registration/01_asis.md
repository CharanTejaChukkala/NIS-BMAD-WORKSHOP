GATE: APPROVED

# 01 — As-Is Extraction: Registration (Excavator)

Second capability slice. Scope is `outputs/00_source_registry.md` as amended by its
"Human Gate Decisions (recorded 2026-07-08)" section, filtered to documents the registry
classifies `mode: as-is` and `capability: registration` (plus a small number of cross-cutting
reference documents that are, on inspection, registration-specific in content and are cited here
by their existing cross-cutting id rather than re-extracted).

**De-duplication discipline applied throughout:** where a fact is already fully captured in
`outputs/cross-cutting/01_asis.md` (the legacy-table catalogue DE-1..DE-105, the form field
catalogue FRM-1..FRM-46 sourced from `NIS_Guyana_Forms_Field_final.xlsx`, and the Cap. 36:01
Regulation nodes REG-1..REG-40), this file **cites the existing id** and adds only new,
non-duplicative material (a corroborating primary source, an enrichment field/process not in the
xlsx summary, or a genuinely new form/rule not previously catalogued). New nodes in this file are
prefixed `REG-` to avoid id collision with cross-cutting.

Canonical-path rule followed: `NIS - External/Discovery/*` is canonical; `MAD-NIS-Repo/Client
Documents/*` and `10 - Client Documents/June 29 2026/*` copies are treated as duplicates and not
separately cited unless they are the only readable copy found.

---

## Sources opened this pass

| id | file | path (canonical) | class |
|---|---|---|---|
| R1 | REG PROCESS - AS IS.docx | `02 - Analysis and Design/FPD/AS - IS flows/REG PROCESS - AS IS.docx` | process (as-is, high confidence per registry) — **originally text-thin; fully re-extracted via image OCR/viewing in the 2026-07-08 scoped re-run, see Addendum below** |
| R2 | Document flow for the insured person.docx | `NIS - External/Discovery/Registration/Other Registration Docs/` | process |
| R3 | Document flow for the self employed insured person.docx | `NIS - External/Discovery/Registration/Self-Employed Requirements/` | process |
| R4 | Document flow for the Voluntary Contributor.docx | `NIS - External/Discovery/Registration/Voluntary Contributor Requirements/` | process |
| R5 | REGISTRATION Database structure.docx | `NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/` (registry row 233; content is registration-domain despite folder) | data-model — **originally text-thin; fully re-extracted via image viewing in the 2026-07-08 scoped re-run, see Addendum below** |
| R6 | REGISTRATION FORMS NIS.docx | `NIS - External/Discovery/Registration/Basic Registration Requirements/` | reference — **same document cross-cutting already extracted as FRM-46 via a flattened-text sheet in D9; this is the direct primary-source read** |
| R7 | Document Summary - Mandatory.txt | `NIS - External/Discovery/Mandatory Registration Requirements/` | reference / correspondence |
| R8 | Document Summary.txt | `NIS - External/Discovery/Registration/` (canonical copy found via `MAD-NIS-Repo` mirror; content identical) | reference — describes the 11 registration lookup-table TXT files |
| R9 | NIS number generation logic.txt | `NIS - External/Discovery/Reference Files/Updated/` | reference — primary source (actual legacy 4GL procedure `CHK_FOR_UPDATE`); corroborates cross-cutting BR-17 |
| R10 | ROLE_SECURITY_ACCESS_MATRIX - Registration.xlsx | `NIS - External/Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/` (registry row 233) | reference — **role/action structure only, grants unreadable, see gap ledger** |
| R11 | table_file_structures_csc_explanation.docx | `NIS - External/Discovery/Reference Files/Updated/` | data-model — corroborates cross-cutting DE-1/DE-2/DE-97 with an explicit column-order list |
| R12 | FORM_R400F1_R1_Application_for_Registration_as_Employer.pdf | `NIS - External/Discovery/Mandatory Registration Requirements/` | form — enriches cross-cutting FRM-2 |
| R13 | FORM_R400F4A_R0_Self_Employed_Persons_Application_for_Registration.pdf | `NIS - External/Discovery/Mandatory Registration Requirements/` | form — enriches cross-cutting FRM-4 |
| R14 | FORM R400F2 R0- Notification of Registration of Employer.pdf | `NIS - External/Discovery/Templates/Registration/` | form/letter — enriches cross-cutting FRM-6; reveals new forms R400F5 R0 / R400F5A R0 / R400F6 R0 |
| R15 | FORM_R400F13_R0_Application_for_Replacement_of_Social_Security_Card.pdf | `NIS - External/Discovery/Registration/Other Registration Docs/` | form — **new, not in cross-cutting FRM catalogue** |
| R16 | FORM_R400F23A_R0_Application_for_Change_of_Address_on_Records.pdf | `NIS - External/Discovery/Registration/Other Registration Docs/` | form — **new, not in cross-cutting FRM catalogue** |

Not opened / deferred (see gap ledger): the remaining 10 of 11 registration reference TXT files
(existence and purpose attested via R8; individual row-content not sampled), `NIS Card
Template.PNG` (image, no OCR run this pass), `ip_basic_sample_data_nis.csv`/`.xls` (sample PII
data; structure already fully corroborated via R11 against cross-cutting DE-1/DE-2/DE-97, raw rows
not needed), `FORM_C100F1A_CS_R0` and `F200F1 CS R0` (referenced by R3 but belong to the
**contributions** capability per the registry — not extracted here, cross-referenced only).

---

## Nodes

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| REG-PROC-1 | Process | EMPLOYEE-REG-PROCESS-FLOW-TITLE | "Employee Registration Process Flow" — heading only; body is a diagram/graphic not captured by text extraction. **UPDATED 2026-07-08: full content of the diagram now extracted — see `REG-PROC-9` and `REG-SYS-1` in the Addendum below. This heading and the process it introduces are, on inspection of the images, an ONLINE PORTAL ACCOUNT SELF-REGISTRATION flow, not the underlying paper-based NIS registration process (that remains covered by `REG-PROC-3`/`REG-PROC-6`).** | as-is | attested (title; body now attested via Addendum) | {REG PROCESS - AS IS.docx, heading 1} |
| REG-PROC-2 | Process | EMPLOYER-REG-PROCESS-TITLE | "Employer Registration Process" — heading only; body is a diagram/graphic not captured by text extraction. **UPDATED 2026-07-08: full content of the diagram now extracted — see `REG-PROC-10` and `REG-SYS-1` in the Addendum below. As with REG-PROC-1, this is an online portal account self-registration flow for employers, not the paper-based employer registration process (that remains covered by `REG-PROC-6`/`REG-PROC-8`).** | as-is | attested (title; body now attested via Addendum) | {REG PROCESS - AS IS.docx, heading 2} |
| REG-PROC-3 | Process | DOC-FLOW-EMPLOYED-PERSON | Document flow for the Employed Person: (1) employer or employee completes Form R400F4 R0 to register a new employee; (2) once registered and a NIS number is assigned, the insured person can subsequently use Form R400F13 R0 (replacement card), Form R400F23 R0 (change of name), Form R400F23A R0 (change of address) during their life with the scheme | as-is | attested | {Document flow for the insured person.docx, para 1-2} |
| REG-PROC-4 | Process | DOC-FLOW-SELF-EMPLOYED-PERSON | Document flow for the Self-Employed Person: (1) a person already registered as employed can apply to become self-employed, or register for the first time as self-employed, using Form R400F4A R0; (2) once registered, a Notification of Registration as Self-Employed Person (Form R400F2A R0) is generated and given to the applicant; (3) a Registration as a Self-Employed Person letter (Form R400F2A-1 R0) is also generated (print or email); (4) forms subsequently used during the self-employed person's life with the scheme: Statement of Income – Self-Employed (Form C100F1A CS R0 — contributions capability, not extracted here), Self-Employed Contribution Schedule (Form F200F1 CS R0, due by the 15th of every month — contributions capability, not extracted here), Form R400F13 R0, Form R400F23 R0, Form R400F23A R0 | as-is | attested | {Document flow for the self employed insured person.docx, para 1-4} |
| REG-PROC-5 | Process | DOC-FLOW-VOLUNTARY-CONTRIBUTOR | Document flow for the Voluntary Contributor: (1) applicant completes Application for Certificate of Voluntary Insurance (Form R400F1 VC R0); (2) if approved by the General Manager, Notice of Issue of Certificate of Voluntary Insurance (Form R400F5 VC R0) is signed and given to the applicant; (3) Payment Voucher for Voluntary Contributors (Form R400F7 VC R0(a)) is completed to initiate payments; (4) if the application is unsuccessful, Notice of Disallowance of Application for Certificate of Voluntary Insurance (Form R400F6 VC R0) is signed by the General Manager and given to the applicant | as-is | attested | {Document flow for the Voluntary Contributor.docx, para 1-4} |
| REG-PROC-6 | Process | EMPLOYER-REG-INTERNAL-PROCESSING | Internal NIS back-office processing recorded on the reverse of Form R400F1 R1 ("For Official Use Only"): Compliance District / Industry Code / Sector Code are captured, then an "Action Taken" checklist (each line signed off with initials + date) runs: Registration form checked → Industry code number entered → Registration number allotted and entered in space overleaf → Form R400F2 R0 prepared → Form R400F2 R0 checked → Forms R400F2 R0, R400F4 R0 and R400F5 R0 issued | as-is | attested | {FORM_R400F1_R1_Application_for_Registration_as_Employer.pdf, back page "FOR OFFICIAL USE ONLY"} |
| REG-PROC-7 | Process | SELF-EMPLOYED-REG-APPROVAL-HIERARCHY | Self-employed registration approval hierarchy recorded on the reverse of Form R400F4A R0: an Inspector (appointed under s.31 of Cap. 36:01) certifies the applicant is a bona fide self-employed person and states the effective date and district; a Senior Inspector (Georgetown Local Office only) countersigns satisfaction with the Inspector's findings and recommends further processing; a Chief Inspector / Office Manager / Local-Sub-Office Supervisor affirms the recommendation for further processing; the Records Officer then confirms insurability and the insurance number is allotted and entered at the head of the form and on "Form R5", then checked | as-is | attested | {FORM_R400F4A_R0_Self_Employed_Persons_Application_for_Registration.pdf, page 2 "TO BE COMPLETED BY..."} — statutory basis {cross-cutting REG-15, s.31 Cap. 36:01; also D12 local text, line 1388} |
| REG-PROC-8 | Process | EMPLOYER-BULK-EMPLOYEE-REGISTRATION | On registering an employer, NIS encloses with the Notification of Registration letter (Form R400F2 R0): Form R400F5 R0 plus continuation sheets (Form R400F5A R0) for the employer to list existing employed persons in triplicate, and one Form R400F4 R0 per existing employee for the employee to sign (or make a witnessed mark if unable to write). The employer returns 2 copies of R400F5 R0/R400F5A R0 and one completed R400F4 R0 per employee to NIS, retaining the 3rd copy. NIS then issues Social Security Cards (Form R400F6 R0) to the employer for distribution to employees, together with one copy of R400F5 R0/R400F5A R0 showing the insurance numbers allotted | as-is | attested | {FORM R400F2 R0- Notification of Registration of Employer.pdf, letter body} |
| REG-FRM-1 | Form | R400F13 R0 | Application for Replacement of Social Security Card. **Full fields — Section A "Particulars given at time of registration":** Name in Full (Surname / Other Names); maiden name (if married female); Sex (M/F checkbox); Aliases; Address (2 lines); Date of Birth; Place of Birth; Occupation; Mother's name; Mother's Maiden name; Name of Employer. **Section B "Declaration":** free-text reason for card replacement; National Identity Number; National Insurance Number; Signature/Mark of Applicant; Date. **"For Official Use":** Receipt Number; Date; Social Security Card Number; Issued on [date]; Supervisor - Registration (signature); "Social Security Card and Receipt posted on" [date]; Dispatch Clerk (signature) | as-is | attested | {FORM_R400F13_R0_Application_for_Replacement_of_Social_Security_Card.pdf, full text; Revision Date October 2019} |
| REG-FRM-2 | Form | R400F23A R0 | Application for Change of Address on Records. **Full fields — Section A "Particulars given at time of registration":** Surname; Other Names; Aliases; Address (2 lines). **Section B "Changes Required":** Present Address (3 lines). **Section C "Declaration":** reason checkboxes — "My address has changed" / "My current address is temporary but I will return to the permanent address on (date)"; National Insurance Number; Date; Signature/Mark of Applicant. **"For Official Use":** instruction that officers making/checking changes must sign full names, not initials; List of Records to be changed; "Amended by" (signature) + Date; "Checked by" (signature) + Date; "Amendments verified" Date + Supervisor - Registration signature; Received by + Office | as-is | attested | {FORM_R400F23A_R0_Application_for_Change_of_Address_on_Records.pdf, full text; Revision Date October 2019} |
| REG-FRM-3 | Form | R400F5 R0 | List of Employed Persons for Registration — submitted in triplicate by an employer at the time of employer registration (or when registering a new batch of employees); the employer may add its own works-number identifier per employee for cross-reference. Standalone document was not found/opened in this corpus; existence and purpose are attested only via its description inside the R400F2 R0 notification letter (R14) | as-is | attested (existence only; fields not sourced — see gap ledger) | {FORM R400F2 R0- Notification of Registration of Employer.pdf, letter body, para 2} |
| REG-FRM-4 | Form | R400F5A R0 | Continuation sheet to Form R400F5 R0, used when the employer has more employees than fit on the base form. Standalone document not found/opened; existence attested only via the R400F2 R0 letter | as-is | attested (existence only; fields not sourced — see gap ledger) | {FORM R400F2 R0- Notification of Registration of Employer.pdf, letter body} |
| REG-FRM-5 | Form | R400F6 R0 | Social Security Card — the physical card issued to a newly registered employed person, dispatched to the employer for distribution together with the R400F5 R0/R400F5A R0 copies showing the insurance numbers allotted. Distinct from `R400F6 VC R0` (cross-cutting FRM-44, Notice of Disallowance of Certificate of Voluntary Insurance — same numeric suffix, different scheme/subject). A card template image exists (`NIS Card Template.PNG`) but was not OCR'd this pass | as-is | attested (existence only; card layout not sourced — see gap ledger) | {FORM R400F2 R0- Notification of Registration of Employer.pdf, letter body}; {NIS Card Template.PNG — image, not OCR'd} |
| REG-BR-1 | BusinessRule | VOLUNTARY-CONTRIBUTOR-ELIGIBILITY | To become a Voluntary Contributor, an applicant must: (1) already be a holder of a NIS number; (2) have been either employed or self-employed; (3) have at least 100 paid contributions; (4) apply within one (1) year of last being employed or self-employed. Required documents: application form, NIS Card, one form of identification (ID card / valid passport / driver's licence / new Government ID) | as-is | attested | {REGISTRATION FORMS NIS.docx, "VOLUNTARY CONTRIBUTION" section} — corroborates {cross-cutting BR-27/BR-28, edge E-58; regulatory basis REG-37 "Persons Abroad and Voluntary Contributors Regulations", reg. 6} |
| REG-BR-2 | BusinessRule | REQUIRED-DOCUMENTS-PER-REGISTRATION-TYPE | Documents required at registration, by applicant type. **Employed Person:** application form; birth certificate; one form of identification (ID card / valid passport / driver's licence / new Government ID). **Self-Employed Person:** application form; birth certificate; business registration; one form of identification; TIN certificate. **Employer:** application form; business registration or incorporation/corporation documents; TIN certificate; one form of identification | as-is | attested | {REGISTRATION FORMS NIS.docx, "LIST OF DOCUMENTS NEEDED..." full list} — corroborates {FRM-2 (R400F1 R1) required-documents box: TIN Certificate + business registration/certificate of incorporation} |
| REG-BR-3 | BusinessRule | FORM-DOCUMENT-CONTROL-CONVENTION | NIS forms, whenever the print option is used, must carry the organisation's ISO numbers and the revision date shown on them | as-is | attested | {Document Summary - Mandatory.txt, closing paragraph, email from Daniel Thomas (Systems Analyst) to Ana} |
| REG-BR-4 | BusinessRule | NIS-NUMBER-GENERATION-PRIMARY-SOURCE | The actual legacy 4GL procedure `CHK_FOR_UPDATE` (verbatim source code, not a summary) locks `TB_NEXT_NEWNO`, reads `NEXT_EMPLOYEE_NO`, computes a Luhn-style weighted check digit (doubling the digits at alternating string positions, subtracting 9 where the doubled value would reach double digits), derives the check digit as `10 − (sum mod 10)` (0 if the result is 10), assigns prefix letter A if the rightmost base digit is odd / B if even, concatenates letter + 7-digit base + check digit as the new SSN/NIS number, increments `TB_NEXT_NEWNO`, and unlocks the file. This is a byte-for-byte match to the algorithm already attested in cross-cutting `BR-17`, now sourced from the actual legacy procedure rather than only the xlsx summary sheet — closes the "registration-capability document not opened" caveat left open in cross-cutting's `BR-15` note | as-is | attested | {NIS number generation logic.txt, full text} — corroborates {cross-cutting BR-17}; consumes/increments {cross-cutting DE-84, TB_NEXT_NEWNO} |
| REG-DE-1 | DataEntity | COUNTRIES-TXT | Reference lookup table: country names and abbreviated codes used by NIS (the codes are NIS-internal, not an international standard) | as-is | attested | {Document Summary.txt, item 1} |
| REG-DE-2 | DataEntity | DOCUMENTS_USED_FOR_VERIFICATION-TXT | Reference lookup table: all possible documents that could be used to verify an insured person during the registration process | as-is | attested | {Document Summary.txt, item 2} |
| REG-DE-3 | DataEntity | INCOMING_DOCUMENTS_TO_NIS-TXT | Reference lookup table: all possible incoming documents received by NIS during the registration process | as-is | attested | {Document Summary.txt, item 3} |
| REG-DE-4 | DataEntity | INTERNAL_NIS_DEPARTMENTS-TXT | Reference lookup table: all departments and local offices of NIS; designed to facilitate tracking/movement of documents within the organization | as-is | attested | {Document Summary.txt, item 4} |
| REG-DE-5 | DataEntity | MARITAL_STATUS-TXT | Reference lookup table: all possible marital-status values of a person | as-is | attested | {Document Summary.txt, item 5} — corroborates field `MARITAL_STATUS_CODE` in cross-cutting DE-97 |
| REG-DE-6 | DataEntity | NIS_LOCAL_OFFICES-TXT | Reference lookup table: code and name of every NIS office | as-is | attested | {Document Summary.txt, item 6} |
| REG-DE-7 | DataEntity | OCCUPATION_CLASSIFICATIONS-TXT | Reference lookup table: international standard occupation-classification codes, abbreviated names, and long descriptions | as-is | attested | {Document Summary.txt, item 7} — corroborates field `OCCUPATION_CODE` in cross-cutting DE-97 |
| REG-DE-8 | DataEntity | REGIONS_OF_GUYANA-TXT | Reference lookup table: the ten (10) natural regions of Guyana (some names shortened for field-size limits), each prefixed by its established region number | as-is | attested | {Document Summary.txt, item 8} — corroborates field `REGION_CODE` in cross-cutting DE-97 |
| REG-DE-9 | DataEntity | SECTOR_CODES-TXT | Reference lookup table: ILO-classified international sector codes and names | as-is | attested | {Document Summary.txt, item 9} |
| REG-DE-10 | DataEntity | WARDS_DISTRICTS_IN_GUYANA-TXT | Reference lookup table: all wards, districts and villages found in Guyana | as-is | attested | {Document Summary.txt, item 10} — corroborates field `DISTRICT_CODE` in cross-cutting DE-97 |
| REG-DE-11 | DataEntity | ILO_INDUSTRIAL_CLASSES-TXT | Reference lookup table: ILO classification of the various types of industrial business activity | as-is | attested | {Document Summary.txt, item 11} |
| REG-DE-12 | DataEntity | ROLE_SECURITY_ACCESS_MATRIX-REGISTRATION | Security/role access-control matrix structure for the Registration process. Roles (columns): Operator, Verifier, Approver, Supervisor, Manager, Officer. Permissions/actions (rows): Create Record (Data Entry); View Record (Read Access); Update/Edit (Before Approval); Delete Record; Verify/Approve (Status Change); Export/Print/Email; View Reports. The actual role-by-action grant matrix (which roles hold which permissions) did not survive text extraction — likely checkbox/X marks in the source spreadsheet — see gap ledger | as-is | attested (structure only; grants unreadable) | {ROLE_SECURITY_ACCESS_MATRIX - Registration.xlsx, sheet "RECORDS (REGISTRATION)"} |
| REG-ACT-1 | Actor | EMPLOYER | Employer — registers itself (Form R400F1 R1), registers employees (Form R400F4 R0), receives Notification of Registration (Form R400F2 R0) and distributes Social Security Cards to employees | as-is | attested | {R400F1 R1, R400F2 R0, R400F4 R0} |
| REG-ACT-2 | Actor | EMPLOYED-PERSON | Employed Person / Employee — registered via Form R400F4 R0; subsequently uses R400F13/R400F23/R400F23A for card replacement / name / address changes | as-is | attested | {Document flow for the insured person.docx} |
| REG-ACT-3 | Actor | SELF-EMPLOYED-PERSON | Self-Employed Person — registers via Form R400F4A R0; must provide business registration + TIN certificate | as-is | attested | {Document flow for the self employed insured person.docx; REGISTRATION FORMS NIS.docx} |
| REG-ACT-4 | Actor | VOLUNTARY-CONTRIBUTOR | Voluntary Contributor — a previously employed/self-employed NIS-number holder with ≥100 paid contributions who applies (within 1 year of leaving employment) via Form R400F1 VC R0 | as-is | attested | {Document flow for the Voluntary Contributor.docx; REGISTRATION FORMS NIS.docx} |
| REG-ACT-5 | Actor | INSPECTOR | Inspector — appointed under s.31 of Cap. 36:01; investigates and certifies self-employed registration applications | as-is | attested | {FORM_R400F4A_R0 back page} — statutory basis {cross-cutting REG-15} |
| REG-ACT-6 | Actor | SENIOR-INSPECTOR-GEORGETOWN | Senior Inspector — countersigns self-employed registration findings, but **only for the Georgetown Local Office** | as-is | attested | {FORM_R400F4A_R0 back page, "FOR GEORGETOWN LOCAL OFFICE ONLY"} |
| REG-ACT-7 | Actor | CHIEF-INSPECTOR-OFFICE-MANAGER-SUPERVISOR | Chief Inspector / Office Manager / Local-Sub-Office Supervisor — affirms the Inspector's recommendation for further processing of a self-employed registration | as-is | attested | {FORM_R400F4A_R0 back page} |
| REG-ACT-8 | Actor | RECORDS-OFFICER | Records Officer — confirms insurability and allots/enters the insurance number on the head of the self-employed registration form and on "Form R5" | as-is | attested | {FORM_R400F4A_R0 back page} |
| REG-ACT-9 | Actor | GENERAL-MANAGER | General Manager — signs the Notice of Issue (R400F5 VC R0) or Notice of Disallowance (R400F6 VC R0) of a Voluntary Contributor application; signs employer notification letters ("for General Manager, National Insurance") | as-is | attested | {Document flow for the Voluntary Contributor.docx; FORM R400F2 R0 letter} |
| REG-ACT-10 | Actor | RECORDS-SECTION | Records Section — owns and maintains the "LIST OF DOCUMENTS NEEDED FOR THE REGISTRATION ARM" reference (REGISTRATION FORMS NIS.docx) | as-is | attested | {REGISTRATION FORMS NIS.docx, header "RECORDS SECTION"} |
| REG-ACT-11 | Actor | SUPERVISOR-REGISTRATION | Supervisor - Registration — signs off card replacement (R400F13) and address-change (R400F23A) records once amendments are verified | as-is | attested | {FORM_R400F13_R0; FORM_R400F23A_R0, "For Official Use" sections} |
| REG-ACT-12 | Actor | DISPATCH-CLERK | Dispatch Clerk — signs off dispatch of the replacement Social Security Card and receipt to the applicant | as-is | attested | {FORM_R400F13_R0, "For Official Use"} |

---

## Edges

| id | from | relation | to | note | citation |
|---|---|---|---|---|---|
| REG-E-1 | REG-ACT-1 (Employer) | performs | REG-PROC-6 (Employer registration internal processing) | employer's application is the input to the internal checklist | {FORM_R400F1_R1} |
| REG-E-2 | REG-PROC-6 | culminates-in | cross-cutting FRM-6 (R400F2 R0) | issuance step "R400F2 R0...ISSUED" | {FORM_R400F1_R1 back page} |
| REG-E-3 | REG-PROC-6 | also-issues | cross-cutting FRM-3 (R400F4 R0) | issued alongside R400F2 R0 per the checklist | {FORM_R400F1_R1 back page} |
| REG-E-4 | REG-PROC-6 | also-issues | REG-FRM-3 (R400F5 R0) | issued alongside R400F2 R0 per the checklist | {FORM_R400F1_R1 back page} |
| REG-E-5 | cross-cutting FRM-6 (R400F2 R0) | triggers | REG-PROC-8 (Employer bulk employee registration) | notification letter encloses R400F5/R400F5A/R400F4 forms | {FORM R400F2 R0 letter} |
| REG-E-6 | REG-PROC-8 | distributes | REG-FRM-3 (R400F5 R0) | in triplicate to employer | {FORM R400F2 R0 letter} |
| REG-E-7 | REG-PROC-8 | distributes | REG-FRM-4 (R400F5A R0) | continuation sheets | {FORM R400F2 R0 letter} |
| REG-E-8 | REG-PROC-8 | distributes | cross-cutting FRM-3 (R400F4 R0) | one per existing employee | {FORM R400F2 R0 letter} |
| REG-E-9 | REG-PROC-8 | results-in-issuance-of | REG-FRM-5 (R400F6 R0) | Social Security Card sent to employer for distribution | {FORM R400F2 R0 letter} |
| REG-E-10 | REG-ACT-3 (Self-Employed Person) | submits | cross-cutting FRM-4 (R400F4A R0) | application | {FORM_R400F4A_R0} |
| REG-E-11 | cross-cutting FRM-4 (R400F4A R0) | routes-through | REG-PROC-7 (Self-employed approval hierarchy) | back-page approval chain | {FORM_R400F4A_R0 back page} |
| REG-E-12 | REG-ACT-5 (Inspector) | certifies | REG-PROC-7 | first approval step, under statutory power | {FORM_R400F4A_R0 back page} |
| REG-E-13 | REG-PROC-7 | cites | cross-cutting REG-15 (s.31 Cap. 36:01) | statutory basis for Inspector's power | {FORM_R400F4A_R0 back page; D12 line 1388} |
| REG-E-14 | REG-ACT-6 (Senior Inspector, Georgetown only) | countersigns | REG-PROC-7 | second approval step (Georgetown Local Office only) | {FORM_R400F4A_R0 back page} |
| REG-E-15 | REG-ACT-7 (Chief Inspector/Office Manager/Supervisor) | affirms | REG-PROC-7 | third approval step | {FORM_R400F4A_R0 back page} |
| REG-E-16 | REG-ACT-8 (Records Officer) | allots-number-for | REG-PROC-7 | final step: insurability confirmed, number allotted/entered on head of form and Form R5 | {FORM_R400F4A_R0 back page} |
| REG-E-17 | cross-cutting BR-17 (NIS number Luhn algorithm) | corroborated-by | REG-BR-4 (primary-source procedure text) | exact algorithmic match, no contradiction | {NIS number generation logic.txt} |
| REG-E-18 | REG-BR-4 | consumes/increments | cross-cutting DE-84 (TB_NEXT_NEWNO) | same control table already attested in cross-cutting | {NIS number generation logic.txt} |
| REG-E-19 | REG-ACT-4 (Voluntary Contributor) | must-satisfy | REG-BR-1 (VC eligibility) | eligibility gate before Form R400F1 VC R0 is accepted | {REGISTRATION FORMS NIS.docx} |
| REG-E-20 | REG-BR-1 | corroborates | cross-cutting BR-27/BR-28 (VC eligibility, 100 contributions / 1-year deadline) | same 100-contribution + 1-year rule, second independent source | {REGISTRATION FORMS NIS.docx} + {cross-cutting E-58} |
| REG-E-21 | REG-ACT-2 / REG-ACT-3 / REG-ACT-1 (Employed / Self-Employed / Employer) | must-provide | REG-BR-2 (required documents per type) | gating checklist before registration is accepted | {REGISTRATION FORMS NIS.docx} |
| REG-E-22 | REG-BR-2 | corroborates | cross-cutting FRM-2 (R400F1 R1) required-documents box | TIN Certificate + business registration/incorporation cert match | {FORM_R400F1_R1, "List of required documents"} |
| REG-E-23 | REG-PROC-3 (Doc flow, employed person) | leads-to | REG-FRM-1 (R400F13 R0) | card replacement during life with scheme | {Document flow for the insured person.docx} |
| REG-E-24 | REG-PROC-3 | leads-to | cross-cutting FRM-11 (R400F23 R0) | change of name during life with scheme | {Document flow for the insured person.docx} |
| REG-E-25 | REG-PROC-3 | leads-to | REG-FRM-2 (R400F23A R0) | change of address during life with scheme | {Document flow for the insured person.docx} |
| REG-E-26 | REG-PROC-4 (Doc flow, self-employed) | leads-to | cross-cutting FRM-7 (R400F2A R0) | notification generated on registration | {Document flow for the self employed insured person.docx} |
| REG-E-27 | REG-PROC-4 | leads-to | cross-cutting FRM-9 (R400F2A-1 R0) | confirmation letter generated on registration | {Document flow for the self employed insured person.docx} |
| REG-E-28 | REG-PROC-4 | cross-references (out of registration scope) | Form C100F1A CS R0 (contributions capability) | self-employed statement of income; not extracted here | {Document flow for the self employed insured person.docx} |
| REG-E-29 | REG-PROC-4 | cross-references (out of registration scope) | Form F200F1 CS R0 (contributions capability) | self-employed contribution schedule, due by 15th monthly; not extracted here | {Document flow for the self employed insured person.docx} |
| REG-E-30 | REG-PROC-5 (Doc flow, VC) | leads-to | cross-cutting FRM-5 (R400F1 VC R0) | application | {Document flow for the Voluntary Contributor.docx} |
| REG-E-31 | REG-PROC-5 | leads-to (on approval) | cross-cutting FRM-33 (R400F5 VC R0) | notice of issue, signed by General Manager | {Document flow for the Voluntary Contributor.docx} |
| REG-E-32 | REG-PROC-5 | leads-to (on approval) | cross-cutting FRM-10 (R400F7 VC R0) | payment voucher | {Document flow for the Voluntary Contributor.docx} |
| REG-E-33 | REG-PROC-5 | leads-to (on rejection) | cross-cutting FRM-44 (R400F6 VC R0) | notice of disallowance, signed by General Manager | {Document flow for the Voluntary Contributor.docx} |
| REG-E-34 | REG-DE-5/6/7/8/9/10 (reference lookups) | populate-fields-of | cross-cutting DE-97 (IP_MASTER/IP_BASIC/IP_BASIC2 field catalogue) | code-lookup relationship confirmed via matching field names | {Document Summary.txt} + {table_file_structures_csc_explanation.docx} |
| REG-E-35 | R11 (table_file_structures_csc_explanation.docx) | corroborates | cross-cutting DE-1, DE-2, DE-97 | explicit column-order list matches the xlsx-sourced field catalogue exactly | {table_file_structures_csc_explanation.docx} |
| REG-E-36 | REG-FRM-5 (R400F6 R0) | governed-by (deferred) | cross-cutting REG-39 (Collection of Contributions Regulations — "registration-card administration") | statutory basis for card administration; not independently verified against Regulation text this pass | {cross-cutting REG-39} |
| REG-E-37 | REG-DE-12 (Role/Security Access Matrix) | governs | REG-PROC-6, REG-PROC-7, REG-PROC-8 | registration-process actions are gated by this role matrix, though the grant cells are unreadable | {ROLE_SECURITY_ACCESS_MATRIX - Registration.xlsx} |

---

## Addendum — Scoped Re-run (2026-07-08): `REG PROCESS - AS IS.docx` and `REGISTRATION Database structure.docx`

Both documents were re-supplied locally by a human because their substantive content is embedded
as images (screenshots / diagram exports) inside the `.docx` file, which the standard SharePoint
text-reader tool cannot extract (it returns only headings/preamble text, as logged in the original
gap ledger). Method used this pass: each `.docx` was unzipped as a plain zip archive (`unzip -o
"<file>.docx" -d <dir>`); every embedded image under `word/media/*.png` was read directly (all
images in both files were plain PNG, no `.emf`/`.wmf` conversion was needed); and the paragraph/run
order in `word/document.xml` was parsed (regex over `<w:p>`/`<w:t>`/`r:embed`) to recover which
images sit under which heading, so the transcription below preserves the document's original
sequence. No content was invented — every field, screen, and table column below was read directly
off an image.

### `REG PROCESS - AS IS.docx` — actual content

The document has exactly two headings, each followed by a contiguous run of screenshots of an
online "User account" web portal (orange/cream branded "National Insurance Scheme" theme, a
Drupal-style three-tab account page: "Create new account" / "Log in" / "Request new password").
**Finding:** despite the headings' wording ("Employee Registration Process Flow" / "Employer
Registration Process"), the screenshots depict a **self-service ONLINE PORTAL ACCOUNT
creation/access flow for a person or employer who already holds a NIS Number / Employer
Registration Number** — not the underlying paper-based NIS registration process that assigns that
number in the first place (which remains covered by `REG-PROC-3/6/7/8` and Forms R400F1/R400F4/
R400F4A). This is recorded as an as-is fact (the screenshots are of a real, existing system) with
this distinction flagged prominently for the human gate, since it changes what the "high
confidence" as-is registration-process document actually documents.

Heading 1 "Employee Registration Process Flow" is followed by 5 images (image1.png–image5.png,
in embed order `rId4,rId5,rId6,rId7,rId8`) — the Insured Person/Employee account pages: a
"Create new account" form (spanning image1–image3, i.e. scrolled/overlapping screen captures of
one form), a "Log in" form (image4), and a "Request new password" form (image5).

Heading 2 "Employer Registration Process" is followed by 4 images (image6.png–image9.png, embed
order `rId9,rId10,rId11,rId12`) — the Employer account pages: a "Create new account" form
(image6–image7), a "Log in" form (image8), and a "Request new password" form (image9).

### `REGISTRATION Database structure.docx` — actual content

The document's visible text is only a short preamble ("Kindly note that the indexes are denoted
with (\*) asterisks, additionally please note that some files are singularly indexed (one field)
while others are segmentally indexed (multiple fields)") plus two section headings, "INSURED
PERSON (IP)" and "EMPLOYER (ER)". Under each heading is a contiguous run of images, each a
monospaced screen-print of one legacy table's field layout in `TYPE / INPUT SCALE / OUTPUT SCALE /
DEC / PICTURE` column form (i.e. a Progress/4GL `DICTIONARY`-style dump), one table per image (two
tables, `IP_BASIC` and `ER_BASIC`, span two images each because the field list is longer than one
screen).

Under "INSURED PERSON (IP)": 13 images (image1.png–image13.png) covering 12 distinct tables —
`IP_MASTER`, `IP_BASIC` (2 images), `IP_BASIC2`, `IP_TIN`, `IP_EMPLOYER`, `IP_NOTES`,
`IP_SELF_EMPLOYED`, `IP_SELF_EMPLOYED2`, `IP_TEMP_TO_PERM`, `IP_CHANGE_NAME`, `IP_DEPEND`,
`IP_TRANSFER`.

Under "EMPLOYER (ER)": 7 images (image14.png–image20.png) covering 6 distinct tables —
`ER_MASTER`, `ER_BASIC` (2 images), `ER_BASIC2`, `ER_OWNER`, `ER_TIN`, `ER_NOTES`.

**Cross-check result:** every one of these 18 tables, and every one of their field counts (17,
46, 11, 2, 6, 4, 8, 3, 2, 14, 6, 4 for the IP module; 6, 38, 10, 4, 2, 4 for the ER module), is an
**exact match** to the row-range citations already attested in cross-cutting `DE-1`..`DE-18`
(sourced there from `NIS - PII Data Model.docx`/D3). This is a third independent corroborating
source for the same 18-table structure (after D3 and, for the IP module, D9's `DOC1_Registration_
DB_Struct` sheet behind cross-cutting `DE-97`), with **zero contradiction** and materially more
detail than either prior source: this document is the only one of the three that gives the exact
legacy 4GL `TYPE`/`SCALE`/`DEC`/`PICTURE` (e.g. `CHAR X(9)`, `NUM 2,0,2 ^,^^^,^^^.^^`, `DATE
DD-MMM-YYYY`) for every field in every one of the 18 tables, not just field names.

### Addendum Nodes

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| REG-SYS-1 | System | NIS-ONLINE-SELF-SERVICE-PORTAL | Public-facing web portal (Drupal-style "User account" module, orange/cream NIS branding) offering three self-service screens per account type — "Create new account", "Log in", "Request new password" — for two distinct account types: (1) Insured Person/Employee, and (2) Employer. The Employer login screen's help text explicitly reads "Enter your National Insurance Scheme **Electronic Schedule Submission** username", corroborating the Scout's orientation note (`outputs/00_context.md`, "Operating context") that NIS operates an electronic schedule-submission portal for employers at `esched.nis.org.gy` — this is very likely the same or a sibling portal, though no domain name or system name appears inside this document itself, so the identification is corroborating-but-not-certain. Distinct from the legacy back-office system NIMS (cross-cutting `SYS-1`); no integration/interface detail between this portal and NIMS is visible in the screenshots | as-is | attested | {REG PROCESS - AS IS.docx, images 1-9 (embedded screenshots)} |
| REG-PROC-9 | Process | EMPLOYEE-IP-ONLINE-ACCOUNT-SELF-REGISTRATION | Full content behind the "Employee Registration Process Flow" heading. This is the process by which an Insured Person/Employee **who already holds a NIS Number** (issued via the paper process, `REG-PROC-3`/`REG-PROC-6`) creates a self-service account on `REG-SYS-1`. Steps: (1) applicant opens the portal's "User account" page, "Create new account" tab; (2) completes the form (full fields at `REG-FRM-6`), which requires entering the pre-existing NIS Number in format `A1234567`; (3) completes a CAPTCHA challenge; (4) submits via the "Create new account" button. The same page's other two tabs, "Log in" and "Request new password" (full fields at `REG-FRM-7`), are the ongoing account-access path once the account exists | as-is | attested | {REG PROCESS - AS IS.docx, heading 1 + images 1-5} |
| REG-PROC-10 | Process | EMPLOYER-ONLINE-ACCOUNT-SELF-REGISTRATION | Full content behind the "Employer Registration Process" heading. This is the process by which an Employer **who already holds an Employer Registration Number** (issued via the paper process, `REG-PROC-6`) creates a self-service account on `REG-SYS-1`, per the form's own instruction: "Please enter your employer registration number and a selected password; you will be required to enter this data whenever you visit this site in order to gain access to your files." Steps: (1) employer opens the portal's "User account" page, "Create new account" tab; (2) completes the form (full fields at `REG-FRM-8`) — Account Information (Employer Registration Number, e-mail, password) then Contact Information (Business Name, Business Address, Contact Person, Telephone Number, Position); (3) submits via the "Create new account" button — no CAPTCHA step is shown (the button appears immediately after the "Position" field, i.e. this is genuinely the end of the form, not a truncated capture). The page's other two tabs, "Log in" and "Request new password" (full fields at `REG-FRM-9`), are the ongoing account-access path | as-is | attested | {REG PROCESS - AS IS.docx, heading 2 + images 6-9} |
| REG-FRM-6 | Form | PORTAL-IP-CREATE-ACCOUNT (no official NIS form code found — this is a web-portal UI screen, not a numbered paper form; placeholder descriptive code used per the Excavator's key-on-code rule, flagged for the Auditor/Composer) | Online "Create new account" screen, Insured Person/Employee. **Account information:** Username\* (help: "Spaces are allowed; punctuation is not allowed except for periods, hyphens, and underscores."); E-mail address\* (help: "A valid e-mail address. All e-mails from the system will be sent to this address. The e-mail address is not made public and will only be used if you wish to receive certain news or notifications by e-mail."); Password\*; Confirm password\* (help: "Provide a password for the new account in both fields."). **Additional Information:** Full Name\* (help: "Please enter your name"); Date of Birth\* (help: "Please enter your Date of Birth in the format YYYY/MM/DD for verification. The content of this field is kept private and will not be shown publicly."); Mother's Maiden Name\* (help: "Please enter your mother's maiden name for verification"); Place of Birth\* (help: "Please enter your place of birth for verification. The content of this field is kept private and will not be shown publicly."); Current Location\* — country dropdown, example value shown "Afghanistan" (help: "Please select the country you currently reside. The content of this field is kept private and will not be shown publicly."). **NIS Information:** NIS Number\* (help: "Please enter your NIS number in the following format A1234567. Do not include a '-' or ' ' (space) in your NIS number. The content of this field is kept private and will not be shown publicly."); Self-Employed\* — Yes/No dropdown, default "No" (help: "Select whether you are a self-employed person. The content of this field is kept private and will not be shown publicly."). **CAPTCHA:** distorted-text image challenge ("This question is for testing whether you are a human visitor and to prevent automated spam submissions."); "What code is in the image?"\* (help: "Enter the characters shown in the image."). **Button:** "Create new account". Fields marked \* (red asterisk in the UI) are mandatory | as-is | attested | {REG PROCESS - AS IS.docx, images 1, 2, 3} |
| REG-FRM-7 | Form | PORTAL-IP-LOGIN-AND-PASSWORD-RESET (no official NIS form code; web-portal UI screens) | Two further tabs of the Insured Person "User account" page. **Log in tab:** Username\* (help: "Enter your National Insurance Scheme username."); Password\* (help: "Enter the password that accompanies your username."); button "Log in". **Request new password tab:** Username or e-mail address\*; button "E-mail new password" | as-is | attested | {REG PROCESS - AS IS.docx, images 4, 5} |
| REG-FRM-8 | Form | PORTAL-ER-CREATE-ACCOUNT (no official NIS form code; web-portal UI screen) | Online "Create new account" screen, Employer. Intro text: "Please enter your employer registration number and a selected password; you will be required to enter this data whenever you visit this site in order to gain access to your files." **Account information:** Employer Registration Number\* (help: "Spaces are allowed; punctuation is not allowed except for periods, hyphens, and underscores. Your NIS employer registration number will be used as your username and will be used when you log into the account"); E-mail address\* (help: "A valid e-mail address. All e-mails from the system will be sent to this address. The e-mail address is not made public and will only be used if you wish to receive a new password or wish to receive certain news or notifications by e-mail."); Password\*; Confirm password\* (help: "Provide a password for the new account in both fields."). **Contact Information:** Employer / Business Name\* (help: "Enter the name of the employer / business."); Employer / Business Address\* (help: "Please enter the current address of the employer / business"); Contact Person\* (help: "Please enter the name of the individual who can be contacted by NIS in instances where there may be a problem with the submission."); Telephone Number\* (help: "The telephone number of the contact individual."); Position\* (help: "The position the contact individual holds in the organisation."). **Button:** "Create new account". No CAPTCHA step observed | as-is | attested | {REG PROCESS - AS IS.docx, images 6, 7} |
| REG-FRM-9 | Form | PORTAL-ER-LOGIN-AND-PASSWORD-RESET (no official NIS form code; web-portal UI screens) | **Log in tab:** Username\* (help: "Enter your National Insurance Scheme Electronic Schedule Submission username." — note this help text differs from the Insured Person login's, `REG-FRM-7`, evidencing this account type's tie to schedule submission); Password\* (help: "Enter the password that accompanies your username."); button "Log in". **Request new password tab:** Username or e-mail address\*; button "E-mail new password" | as-is | attested | {REG PROCESS - AS IS.docx, images 8, 9} |
| REG-BR-5 | BusinessRule | DATABASE-INDEX-ASTERISK-CONVENTION | Documentation convention for the registration-domain legacy table diagrams: a field prefixed with an asterisk (\*) is an indexed field; some tables are singularly indexed (one field forms the index, e.g. `IP_MASTER.SSN`) while others are segmentally/multiply indexed (more than one field together forms the composite index, e.g. `IP_EMPLOYER.SSN + REGNO`, `IP_TRANSFER.SSN + OLDSSN`) | as-is | attested | {REGISTRATION Database structure.docx, preamble paragraph} |
| REG-DE-13 | DataEntity | IP_MASTER | Full field-level schema (enriches cross-cutting `DE-1`, same 17-field count, third independent corroborating source): SSN\* CHAR X(9); SURNAME\* CHAR X(20); FIRST_NAME CHAR X(15); MIDDLE_NAME CHAR X(15); PREVIOUS_NAME\* CHAR X(25); ALIAS_NAME\* CHAR X(25); SEX CHAR X(1); DATE_OF_BIRTH\* DATE DD-MMM-YYYY; SUSPENSE CHAR X(1); NPF CHAR X(1); STATUS CHAR X(1); STAGGER CHAR X(1); CHECK_DIGIT CHAR X(1); SELF_EMPLOYED CHAR X(1); VOLUNTARY_CONTRIBUTOR CHAR X(1); RECEIVING_PENSION CHAR X(1); EMPLOYEE_WORKS_NO\* CHAR X(8). (\* = indexed field per `REG-BR-5`) | as-is | attested | {REGISTRATION Database structure.docx, image 1 "IP_MASTER"} |
| REG-DE-14 | DataEntity | IP_BASIC | Full field-level schema (enriches cross-cutting `DE-2`, same 46-field count): SSN\* CHAR X(9); ADDRESS_1 CHAR X(25); ADDRESS_2 CHAR X(25); ADDRESS_3 CHAR X(25); DISTRICT_CODE CHAR X(3); BIRTH_PLACE_CODE CHAR X(3); NATIONALITY_CODE CHAR X(3); OCCUPATION_CODE CHAR X(4); MARITAL_STATUS_CODE CHAR X(1); SPOUSE CHAR X(30); VERIFY_BIRTH CHAR X(1); VERIFY_NAME CHAR X(1); VERIFY_MARITAL CHAR X(1); VERIFY_DEATH CHAR X(1); VERIFY_BIRTH_CODE CHAR X(1); VERIFY_NAME_CODE CHAR X(1); VERIFY_MARITAL_CODE CHAR X(1); VERIFY_DEATH_CODE CHAR X(1); DATE_OF_APPLICATION DATE DD-MMM-YYYY; DATE_OF_REGISTRATION DATE DD-MMM-YYYY; DATE_OF_MARRIAGE DATE DD-MMM-YYYY; DATE_OF_DEATH DATE DD-MMM-YYYY; DATE_OF_ENTRY DATE DD-MMM-YYYY; DATE_OF_MODIFICATION DATE DD-MMM-YYYY; DATE_OF_VERIFICATION DATE DD-MMM-YYYY; ENTERED_BY CHAR X(4); MODIFIED_BY CHAR X(4); VERIFIED_BY CHAR X(4); VERIFY_STATUS CHAR X(1); WIFE_MAIDEN_NAME CHAR X(30); MOTHER_NAME CHAR X(30); MOTHER_MAIDEN_NAME CHAR X(30); REGION_CODE CHAR X(2); CONTRIB_OVER_50 CHAR X(1); FIRST_3_YEARS_CONTRIB NUM scale 2,0 dec 2, picture ^,^^^,^^^.^^; NO_OF_CONTRIB_FIRST_3_YEARS NUM 0,0,0 ^,^^^; NO_OF_PAID_CONTRIB NUM ^,^^^; NO_OF_AGE_CREDITS NUM ^,^^^; NO_OF_RETIREMENT_CREDITS NUM ^,^^^; NO_OF_BENEFIT_CREDITS NUM ^,^^^; NO_OF_INVALIDITY_CREDITS NUM ^,^^^; DATE_OF_ENTRY_VC DATE DD-MMM-YYYY; PREVIOUS_NIS CHAR X(10); DATE_OF_ENTRY_SE DATE DD-MMM-YYYY; DATE_PENSION_STARTED DATE DD-MMM-YYYY; OCCUPATION CHAR X(20) | as-is | attested | {REGISTRATION Database structure.docx, images 2-3 "IP_BASIC"} |
| REG-DE-15 | DataEntity | IP_BASIC2 | Full field-level schema (enriches cross-cutting `DE-3`, same 11-field count): SSN\* CHAR X(9); BENEFICIARY CHAR X(25); BEN_ADDRESS_1 CHAR X(25); BEN_ADDRESS_2 CHAR X(25); ADDRESS_ID_REG_1 CHAR X(25); ADDRESS_ID_REG_2 CHAR X(25); E_MAIL_ADDRESS CHAR X(40); EXTRA_NUMERIC1 NUM 0,0,0 picture ^^^,^^^,^^^...; EXTRA_ALPHA1 CHAR X(30); EXTRA_ALPHA2 CHAR X(30); EXTRA_DATE1 DATE DD-MMM-YYYY | as-is | attested | {REGISTRATION Database structure.docx, image 4 "IP_BASIC2"} |
| REG-DE-16 | DataEntity | IP_TIN | Full field-level schema (enriches cross-cutting `DE-4`, same 2-field count): SSN\* CHAR X(9); TIN CHAR X(9) | as-is | attested | {REGISTRATION Database structure.docx, image 5 "IP_TIN"} |
| REG-DE-17 | DataEntity | IP_EMPLOYER | Full field-level schema (enriches cross-cutting `DE-5`, same 6-field count): SSN\* CHAR X(9); REGNO\* NUM 0,0,0 picture ^^^^^^; DATE_PERIOD_END DATE DD-MMM-YYYY; CONTRIBUTION_YEAR NUM 0,0,0 picture ^^^^; CONTRIBUTION_MONTH NUM 0,0,0 picture ^^; SCHEDULE_NUMBER NUM 0,0,0 picture ^^ | as-is | attested | {REGISTRATION Database structure.docx, image 6 "IP_EMPLOYER"} |
| REG-DE-18 | DataEntity | IP_NOTES | Full field-level schema (enriches cross-cutting `DE-6`, same 4-field count): SSN\* CHAR X(9); DATE_NOTE DATE DD-MMM-YYYY; NOTE CHAR X(60); INITIALS CHAR X(4) | as-is | attested | {REGISTRATION Database structure.docx, image 7 "IP_NOTES"} |
| REG-DE-19 | DataEntity | IP_SELF_EMPLOYED | Full field-level schema (enriches cross-cutting `DE-7`, same 8-field count): SSN\* CHAR X(9); PHONE NUM 0,0,0 picture ^^^^^^^; ADDRESS_1 CHAR X(25); ADDRESS_2 CHAR X(25); ADDRESS_3 CHAR X(25); INDUSTRIAL_CODE CHAR X(4); OFFICE CHAR X(3); DISTRICT_CODE CHAR X(3) | as-is | attested | {REGISTRATION Database structure.docx, image 8 "IP_SELF_EMPLOYED"} |
| REG-DE-20 | DataEntity | IP_SELF_EMPLOYED2 | Full field-level schema (enriches cross-cutting `DE-8`, same 3-field count): SSN\* CHAR X(9); STARTUP_DATE DATE DD-MMM-YYYY; TRADE_NAME CHAR X(40) | as-is | attested | {REGISTRATION Database structure.docx, image 9 "IP_SELF_EMPLOYED2"} |
| REG-DE-21 | DataEntity | IP_TEMP_TO_PERM | Full field-level schema (enriches cross-cutting `DE-9`, same 2-field count): SSN\* CHAR X(9); NEW_REP_SSN CHAR X(9) | as-is | attested | {REGISTRATION Database structure.docx, image 10 "IP_TEMP_TO_PERM"} |
| REG-DE-22 | DataEntity | IP_CHANGE_NAME | Full field-level schema (enriches cross-cutting `DE-10`, same 14-field count): SSN\* CHAR X(9); SURNAME CHAR X(20); FIRST_NAME CHAR X(15); MIDDLE_NAME CHAR X(15); OLD_SURNAME CHAR X(20); OLD_FIRST_NAME CHAR X(15); OLD_MIDDLE_NAME CHAR X(15); VERIFY_NAME CHAR X(1); VERIFY_NAME_CODE CHAR X(1); ENTERED_BY CHAR X(4); VERIFIED_BY CHAR X(4); DATE_OF_ENTRY DATE DD-MMM-YYYY; DATE_OF_VERIFICATION DATE DD-MMM-YYYY; VERIFY_STATUS CHAR X(1) | as-is | attested | {REGISTRATION Database structure.docx, image 11 "IP_CHANGE_NAME"} |
| REG-DE-23 | DataEntity | IP_DEPEND | Full field-level schema (enriches cross-cutting `DE-11`, same 6-field count): SSN\* CHAR X(9); DEPENDENT_SSN CHAR X(9); NAME CHAR X(40); DATE_OF_BIRTH DATE DD-MMM-YYYY; SEX CHAR X(1); RELATIONSHIP_CODE CHAR X(3) | as-is | attested | {REGISTRATION Database structure.docx, image 12 "IP_DEPEND"} |
| REG-DE-24 | DataEntity | IP_TRANSFER | Full field-level schema (enriches cross-cutting `DE-12`, same 4-field count): SSN\* CHAR X(9); OLDSSN\* CHAR X(9); DATE_COMPLETED DATE DD-MMM-YYYY; USER_INITIALS CHAR X(4) | as-is | attested | {REGISTRATION Database structure.docx, image 13 "IP_TRANSFER"} |
| REG-DE-25 | DataEntity | ER_MASTER | Full field-level schema (enriches cross-cutting `DE-13`, same 6-field count): REGNO\* NUM 0,0,0 picture ^^^^^^; NAME\* CHAR X(40); TRADE_NAME\* CHAR X(40); DISTRICT_CODE CHAR X(3); STATUS CHAR X(1); REGION_CODE CHAR X(2) | as-is | attested | {REGISTRATION Database structure.docx, image 14 "ER_MASTER"} |
| REG-DE-26 | DataEntity | ER_BASIC | Full field-level schema (enriches cross-cutting `DE-14`, same 38-field count): REGNO\* NUM 0,0,0 picture ^^^^^^; PHONE NUM 0,0,0 picture ^^^^^^^; FAX NUM 0,0,0 picture ^^^^^^^; LOCATION_1 CHAR X(25); LOCATION_2 CHAR X(25); OFFICE CHAR X(3); ACTIVITY_TYPE CHAR X(50); INDUSTRIAL_CODE CHAR X(4); ADDRESS_1 CHAR X(25); ADDRESS_2 CHAR X(25); ADDRESS_3 CHAR X(25); SECTOR_CODE CHAR X(2); MALES_EMPLOYED NUM 0,0,0 picture ^^^^; FEMALES_EMPLOYED NUM 0,0,0 picture ^^^^; ARREARS CHAR X(1); LEGAL_ACTION CHAR X(1); EXP_MTHLY_INCOME NUM scale 2,0 dec 2, picture ^^,^^^,^^^.^^; DATE_OF_REGISTRATION DATE DD-MMM-YYYY; DATE_WAGES_FIRST_PAID DATE DD-MMM-YYYY; DATE_OF_CLOSURE DATE DD-MMM-YYYY; DATE_OF_APPLICATION DATE DD-MMM-YYYY; DATE_OF_ISSUE DATE DD-MMM-YYYY; DATE_OF_RE_REGISTRATION DATE DD-MMM-YYYY; DATE_OF_ENTRY DATE DD-MMM-YYYY; DATE_OF_MODIFICATION DATE DD-MMM-YYYY; DATE_OF_VERIFICATION DATE DD-MMM-YYYY; ENTERED_BY CHAR X(4); MODIFIED_BY CHAR X(4); VERIFIED_BY CHAR X(4); VERIFY_STATUS CHAR X(1); RETURN_MTHLY CHAR X(1); RETURN_QTLY CHAR X(1); RETURN_WKLY CHAR X(1); E_MAIL_ADDRESS CHAR X(40); EXTRA_NUMERIC1 NUM 0,0,0 picture ^^^,^^^,^^^...; EXTRA_ALPHA1 CHAR X(30); EXTRA_ALPHA2 CHAR X(30); EXTRA_DATE1 DATE DD-MMM-YYYY | as-is | attested | {REGISTRATION Database structure.docx, images 15-16 "ER_BASIC"} |
| REG-DE-27 | DataEntity | ER_BASIC2 | Full field-level schema (enriches cross-cutting `DE-15`, same 10-field count): REGNO\* NUM 0,0,0 picture ^^^^^^; OWNERSHIP_CODE CHAR X(1); PREVIOUS_OWNER CHAR X(40); ADDRESS_1 CHAR X(25); ADDRESS_2 CHAR X(25); DATE_OF_ACQUISITION DATE DD-MMM-YYYY; DATE_OF_INCORPORATION DATE DD-MMM-YYYY; COMPUTER_PAYROLL CHAR X(1); MAKE_MODEL CHAR X(30); DISK_TAPE CHAR X(30) | as-is | attested | {REGISTRATION Database structure.docx, image 17 "ER_BASIC2"} |
| REG-DE-28 | DataEntity | ER_OWNER | Full field-level schema (enriches cross-cutting `DE-16`, same 4-field count): REGNO\* NUM 0,0,0 picture ^^^^^^; NAME CHAR X(40); TITLE CHAR X(20); PHONE NUM 0,0,0 picture ^^^^^^^ | as-is | attested | {REGISTRATION Database structure.docx, image 18 "ER_OWNER"} |
| REG-DE-29 | DataEntity | ER_TIN | Full field-level schema (enriches cross-cutting `DE-17`, same 2-field count): REGNO\* NUM 0,0,0 picture ^^^^^^; TIN CHAR X(9) | as-is | attested | {REGISTRATION Database structure.docx, image 19 "ER_TIN"} |
| REG-DE-30 | DataEntity | ER_NOTES | Full field-level schema (enriches cross-cutting `DE-18`, same 4-field count): REGNO\* NUM 0,0,0 picture ^^^^^^; DATE_NOTE DATE DD-MMM-YYYY; NOTE CHAR X(60); INITIALS CHAR X(4) | as-is | attested | {REGISTRATION Database structure.docx, image 20 "ER_NOTES"} |

### Addendum Edges

| id | from | relation | to | note | citation |
|---|---|---|---|---|---|
| REG-E-38 | REG-ACT-2 (Employed Person) | performs | REG-PROC-9 | portal self-service account creation | {REG PROCESS - AS IS.docx, images 1-5} |
| REG-E-39 | REG-PROC-9 | uses | REG-FRM-6 | create-account screen | {REG PROCESS - AS IS.docx, images 1-3} |
| REG-E-40 | REG-PROC-9 | uses | REG-FRM-7 | login/password-reset screens | {REG PROCESS - AS IS.docx, images 4-5} |
| REG-E-41 | REG-PROC-9 | runs-on | REG-SYS-1 | portal system | {REG PROCESS - AS IS.docx} |
| REG-E-42 | REG-PROC-9 | presupposes-completion-of | REG-PROC-3 (Doc flow, employed person) | must already hold an NIS Number issued via the paper registration process before a portal account can be created | {REG-FRM-6, NIS Number field} |
| REG-E-43 | REG-ACT-1 (Employer) | performs | REG-PROC-10 | portal self-service account creation | {REG PROCESS - AS IS.docx, images 6-9} |
| REG-E-44 | REG-PROC-10 | uses | REG-FRM-8 | create-account screen | {REG PROCESS - AS IS.docx, images 6-7} |
| REG-E-45 | REG-PROC-10 | uses | REG-FRM-9 | login/password-reset screens | {REG PROCESS - AS IS.docx, images 8-9} |
| REG-E-46 | REG-PROC-10 | runs-on | REG-SYS-1 | portal system | {REG PROCESS - AS IS.docx} |
| REG-E-47 | REG-PROC-10 | presupposes-completion-of | REG-PROC-6 (Employer registration internal processing) | must already hold an Employer Registration Number before a portal account can be created | {REG-FRM-8, Employer Registration Number field} |
| REG-E-48 | REG-FRM-6 (NIS Number field) | references | cross-cutting DE-1 (IP_MASTER SSN) | portal reuses the legacy-issued NIS Number as the account key | {REG-FRM-6} |
| REG-E-49 | REG-FRM-8 (Employer Registration Number field) | references | cross-cutting DE-13 (ER_MASTER REGNO) | portal reuses the legacy-issued Employer Registration Number as the account key | {REG-FRM-8} |
| REG-E-50 | REG-DE-13 (IP_MASTER, full schema) | enriches | cross-cutting DE-1 (IP_MASTER) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-51 | REG-DE-14 (IP_BASIC, full schema) | enriches | cross-cutting DE-2 (IP_BASIC) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-52 | REG-DE-15 (IP_BASIC2, full schema) | enriches | cross-cutting DE-3 (IP_BASIC2) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-53 | REG-DE-16 (IP_TIN, full schema) | enriches | cross-cutting DE-4 (IP_TIN) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-54 | REG-DE-17 (IP_EMPLOYER, full schema) | enriches | cross-cutting DE-5 (IP_EMPLOYER) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-55 | REG-DE-18 (IP_NOTES, full schema) | enriches | cross-cutting DE-6 (IP_NOTES) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-56 | REG-DE-19 (IP_SELF_EMPLOYED, full schema) | enriches | cross-cutting DE-7 (IP_SELF_EMPLOYED) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-57 | REG-DE-20 (IP_SELF_EMPLOYED2, full schema) | enriches | cross-cutting DE-8 (IP_SELF_EMPLOYED2) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-58 | REG-DE-21 (IP_TEMP_TO_PERM, full schema) | enriches | cross-cutting DE-9 (IP_TEMP_TO_PERM) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-59 | REG-DE-22 (IP_CHANGE_NAME, full schema) | enriches | cross-cutting DE-10 (IP_CHANGE_NAME) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-60 | REG-DE-23 (IP_DEPEND, full schema) | enriches | cross-cutting DE-11 (IP_DEPEND) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-61 | REG-DE-24 (IP_TRANSFER, full schema) | enriches | cross-cutting DE-12 (IP_TRANSFER) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-62 | REG-DE-25 (ER_MASTER, full schema) | enriches | cross-cutting DE-13 (ER_MASTER) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-63 | REG-DE-26 (ER_BASIC, full schema) | enriches | cross-cutting DE-14 (ER_BASIC) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-64 | REG-DE-27 (ER_BASIC2, full schema) | enriches | cross-cutting DE-15 (ER_BASIC2) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-65 | REG-DE-28 (ER_OWNER, full schema) | enriches | cross-cutting DE-16 (ER_OWNER) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-66 | REG-DE-29 (ER_TIN, full schema) | enriches | cross-cutting DE-17 (ER_TIN) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-67 | REG-DE-30 (ER_NOTES, full schema) | enriches | cross-cutting DE-18 (ER_NOTES) | field-count and field-name exact match, no contradiction | {REGISTRATION Database structure.docx} |
| REG-E-68 | REG-BR-5 (asterisk index convention) | applies-to | REG-DE-13..REG-DE-30 (all 18 table schemas) | governs how to read the `*` marks in every schema transcribed above | {REGISTRATION Database structure.docx} |

---

```json
{
  "capability": "registration",
  "generated_by": "Excavator",
  "mode_note": "as-is only; intent-leaning sentences routed to 02_gap_ledger.md",
  "cross_references": {
    "cross_cutting_forms_reused": ["FRM-2","FRM-3","FRM-4","FRM-5","FRM-6","FRM-7","FRM-8","FRM-9","FRM-10","FRM-11","FRM-33","FRM-44","FRM-46"],
    "cross_cutting_data_entities_reused": ["DE-1","DE-2","DE-3","DE-4","DE-5","DE-6","DE-7","DE-8","DE-9","DE-10","DE-11","DE-12","DE-13","DE-14","DE-15","DE-16","DE-17","DE-18","DE-84","DE-97"],
    "cross_cutting_business_rules_reused": ["BR-17","BR-27","BR-28"],
    "cross_cutting_regulations_reused": ["REG-15","REG-37","REG-39"],
    "cross_cutting_systems_reused": ["SYS-1"]
  },
  "nodes": [
    {"id":"REG-PROC-1","type":"Process","code":"EMPLOYEE-REG-PROCESS-FLOW-TITLE","name":"Employee Registration Process Flow (title; body now attested via REG-PROC-9/REG-SYS-1)","mode":"as-is","attested":true,"citations":[{"file":"REG PROCESS - AS IS.docx","locator":"heading 1"}]},
    {"id":"REG-PROC-2","type":"Process","code":"EMPLOYER-REG-PROCESS-TITLE","name":"Employer Registration Process (title; body now attested via REG-PROC-10/REG-SYS-1)","mode":"as-is","attested":true,"citations":[{"file":"REG PROCESS - AS IS.docx","locator":"heading 2"}]},
    {"id":"REG-PROC-3","type":"Process","code":"DOC-FLOW-EMPLOYED-PERSON","name":"Document flow for the Employed Person","mode":"as-is","attested":true,"citations":[{"file":"Document flow for the insured person.docx","locator":"para 1-2"}]},
    {"id":"REG-PROC-4","type":"Process","code":"DOC-FLOW-SELF-EMPLOYED-PERSON","name":"Document flow for the Self-Employed Person","mode":"as-is","attested":true,"citations":[{"file":"Document flow for the self employed insured person.docx","locator":"para 1-4"}]},
    {"id":"REG-PROC-5","type":"Process","code":"DOC-FLOW-VOLUNTARY-CONTRIBUTOR","name":"Document flow for the Voluntary Contributor","mode":"as-is","attested":true,"citations":[{"file":"Document flow for the Voluntary Contributor.docx","locator":"para 1-4"}]},
    {"id":"REG-PROC-6","type":"Process","code":"EMPLOYER-REG-INTERNAL-PROCESSING","name":"Employer registration internal back-office processing","mode":"as-is","attested":true,"citations":[{"file":"FORM_R400F1_R1_Application_for_Registration_as_Employer.pdf","locator":"back page, FOR OFFICIAL USE ONLY"}]},
    {"id":"REG-PROC-7","type":"Process","code":"SELF-EMPLOYED-REG-APPROVAL-HIERARCHY","name":"Self-employed registration approval hierarchy","mode":"as-is","attested":true,"citations":[{"file":"FORM_R400F4A_R0_Self_Employed_Persons_Application_for_Registration.pdf","locator":"page 2"},{"file":"cross-cutting REG-15 / D12","locator":"s.31, line 1388"}]},
    {"id":"REG-PROC-8","type":"Process","code":"EMPLOYER-BULK-EMPLOYEE-REGISTRATION","name":"Employer bulk employee registration at time of employer setup","mode":"as-is","attested":true,"citations":[{"file":"FORM R400F2 R0- Notification of Registration of Employer.pdf","locator":"letter body"}]},
    {"id":"REG-PROC-9","type":"Process","code":"EMPLOYEE-IP-ONLINE-ACCOUNT-SELF-REGISTRATION","name":"Insured Person/Employee online portal account self-registration and access","mode":"as-is","attested":true,"citations":[{"file":"REG PROCESS - AS IS.docx","locator":"heading 1 + images 1-5"}]},
    {"id":"REG-PROC-10","type":"Process","code":"EMPLOYER-ONLINE-ACCOUNT-SELF-REGISTRATION","name":"Employer online portal account self-registration and access","mode":"as-is","attested":true,"citations":[{"file":"REG PROCESS - AS IS.docx","locator":"heading 2 + images 6-9"}]},
    {"id":"REG-FRM-1","type":"Form","code":"R400F13 R0","name":"Application for Replacement of Social Security Card","mode":"as-is","attested":true,"field_count":16,"citations":[{"file":"FORM_R400F13_R0_Application_for_Replacement_of_Social_Security_Card.pdf","locator":"full text"}]},
    {"id":"REG-FRM-2","type":"Form","code":"R400F23A R0","name":"Application for Change of Address on Records","mode":"as-is","attested":true,"field_count":13,"citations":[{"file":"FORM_R400F23A_R0_Application_for_Change_of_Address_on_Records.pdf","locator":"full text"}]},
    {"id":"REG-FRM-3","type":"Form","code":"R400F5 R0","name":"List of Employed Persons for Registration","mode":"as-is","attested":"existence-only","citations":[{"file":"FORM R400F2 R0- Notification of Registration of Employer.pdf","locator":"letter body"}]},
    {"id":"REG-FRM-4","type":"Form","code":"R400F5A R0","name":"Continuation sheet to Form R400F5 R0","mode":"as-is","attested":"existence-only","citations":[{"file":"FORM R400F2 R0- Notification of Registration of Employer.pdf","locator":"letter body"}]},
    {"id":"REG-FRM-5","type":"Form","code":"R400F6 R0","name":"Social Security Card (physical card)","mode":"as-is","attested":"existence-only","citations":[{"file":"FORM R400F2 R0- Notification of Registration of Employer.pdf","locator":"letter body"},{"file":"NIS Card Template.PNG","locator":"image, not OCR'd"}]},
    {"id":"REG-FRM-6","type":"Form","code":"PORTAL-IP-CREATE-ACCOUNT","name":"Online Create-new-account screen, Insured Person/Employee (no official form code; web UI)","mode":"as-is","attested":true,"field_count":12,"citations":[{"file":"REG PROCESS - AS IS.docx","locator":"images 1, 2, 3"}]},
    {"id":"REG-FRM-7","type":"Form","code":"PORTAL-IP-LOGIN-AND-PASSWORD-RESET","name":"Online Log-in / Request-new-password screens, Insured Person/Employee (no official form code; web UI)","mode":"as-is","attested":true,"field_count":3,"citations":[{"file":"REG PROCESS - AS IS.docx","locator":"images 4, 5"}]},
    {"id":"REG-FRM-8","type":"Form","code":"PORTAL-ER-CREATE-ACCOUNT","name":"Online Create-new-account screen, Employer (no official form code; web UI)","mode":"as-is","attested":true,"field_count":9,"citations":[{"file":"REG PROCESS - AS IS.docx","locator":"images 6, 7"}]},
    {"id":"REG-FRM-9","type":"Form","code":"PORTAL-ER-LOGIN-AND-PASSWORD-RESET","name":"Online Log-in / Request-new-password screens, Employer (no official form code; web UI)","mode":"as-is","attested":true,"field_count":3,"citations":[{"file":"REG PROCESS - AS IS.docx","locator":"images 8, 9"}]},
    {"id":"REG-BR-1","type":"BusinessRule","code":"VOLUNTARY-CONTRIBUTOR-ELIGIBILITY","name":"Voluntary Contributor eligibility criteria","mode":"as-is","attested":true,"citations":[{"file":"REGISTRATION FORMS NIS.docx","locator":"VOLUNTARY CONTRIBUTION section"}]},
    {"id":"REG-BR-2","type":"BusinessRule","code":"REQUIRED-DOCUMENTS-PER-REGISTRATION-TYPE","name":"Documents required per registration type","mode":"as-is","attested":true,"citations":[{"file":"REGISTRATION FORMS NIS.docx","locator":"full list"}]},
    {"id":"REG-BR-3","type":"BusinessRule","code":"FORM-DOCUMENT-CONTROL-CONVENTION","name":"Printed forms must carry ISO numbers and revision dates","mode":"as-is","attested":true,"citations":[{"file":"Document Summary - Mandatory.txt","locator":"closing paragraph"}]},
    {"id":"REG-BR-4","type":"BusinessRule","code":"NIS-NUMBER-GENERATION-PRIMARY-SOURCE","name":"NIS number generation — primary-source legacy procedure (corroborates BR-17)","mode":"as-is","attested":true,"citations":[{"file":"NIS number generation logic.txt","locator":"full text"}]},
    {"id":"REG-BR-5","type":"BusinessRule","code":"DATABASE-INDEX-ASTERISK-CONVENTION","name":"Asterisk (*) denotes an indexed field; single vs segmented/composite indexes","mode":"as-is","attested":true,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"preamble paragraph"}]},
    {"id":"REG-DE-1","type":"DataEntity","code":"COUNTRIES-TXT","name":"Countries reference lookup","mode":"as-is","attested":true,"citations":[{"file":"Document Summary.txt","locator":"item 1"}]},
    {"id":"REG-DE-2","type":"DataEntity","code":"DOCUMENTS_USED_FOR_VERIFICATION-TXT","name":"Documents used for verification reference lookup","mode":"as-is","attested":true,"citations":[{"file":"Document Summary.txt","locator":"item 2"}]},
    {"id":"REG-DE-3","type":"DataEntity","code":"INCOMING_DOCUMENTS_TO_NIS-TXT","name":"Incoming documents to NIS reference lookup","mode":"as-is","attested":true,"citations":[{"file":"Document Summary.txt","locator":"item 3"}]},
    {"id":"REG-DE-4","type":"DataEntity","code":"INTERNAL_NIS_DEPARTMENTS-TXT","name":"Internal NIS departments/local offices reference lookup","mode":"as-is","attested":true,"citations":[{"file":"Document Summary.txt","locator":"item 4"}]},
    {"id":"REG-DE-5","type":"DataEntity","code":"MARITAL_STATUS-TXT","name":"Marital status reference lookup","mode":"as-is","attested":true,"citations":[{"file":"Document Summary.txt","locator":"item 5"}]},
    {"id":"REG-DE-6","type":"DataEntity","code":"NIS_LOCAL_OFFICES-TXT","name":"NIS local offices reference lookup","mode":"as-is","attested":true,"citations":[{"file":"Document Summary.txt","locator":"item 6"}]},
    {"id":"REG-DE-7","type":"DataEntity","code":"OCCUPATION_CLASSIFICATIONS-TXT","name":"Occupation classifications reference lookup","mode":"as-is","attested":true,"citations":[{"file":"Document Summary.txt","locator":"item 7"}]},
    {"id":"REG-DE-8","type":"DataEntity","code":"REGIONS_OF_GUYANA-TXT","name":"Regions of Guyana reference lookup","mode":"as-is","attested":true,"citations":[{"file":"Document Summary.txt","locator":"item 8"}]},
    {"id":"REG-DE-9","type":"DataEntity","code":"SECTOR_CODES-TXT","name":"Sector codes (ILO) reference lookup","mode":"as-is","attested":true,"citations":[{"file":"Document Summary.txt","locator":"item 9"}]},
    {"id":"REG-DE-10","type":"DataEntity","code":"WARDS_DISTRICTS_IN_GUYANA-TXT","name":"Wards/districts/villages of Guyana reference lookup","mode":"as-is","attested":true,"citations":[{"file":"Document Summary.txt","locator":"item 10"}]},
    {"id":"REG-DE-11","type":"DataEntity","code":"ILO_INDUSTRIAL_CLASSES-TXT","name":"ILO industrial classes reference lookup","mode":"as-is","attested":true,"citations":[{"file":"Document Summary.txt","locator":"item 11"}]},
    {"id":"REG-DE-12","type":"DataEntity","code":"ROLE_SECURITY_ACCESS_MATRIX-REGISTRATION","name":"Registration process role/security access matrix (structure only)","mode":"as-is","attested":"structure-only","citations":[{"file":"ROLE_SECURITY_ACCESS_MATRIX - Registration.xlsx","locator":"sheet RECORDS (REGISTRATION)"}]},
    {"id":"REG-DE-13","type":"DataEntity","code":"IP_MASTER","name":"Full field-level schema, enriches cross-cutting DE-1","mode":"as-is","attested":true,"field_count":17,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 1"}]},
    {"id":"REG-DE-14","type":"DataEntity","code":"IP_BASIC","name":"Full field-level schema, enriches cross-cutting DE-2","mode":"as-is","attested":true,"field_count":46,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"images 2-3"}]},
    {"id":"REG-DE-15","type":"DataEntity","code":"IP_BASIC2","name":"Full field-level schema, enriches cross-cutting DE-3","mode":"as-is","attested":true,"field_count":11,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 4"}]},
    {"id":"REG-DE-16","type":"DataEntity","code":"IP_TIN","name":"Full field-level schema, enriches cross-cutting DE-4","mode":"as-is","attested":true,"field_count":2,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 5"}]},
    {"id":"REG-DE-17","type":"DataEntity","code":"IP_EMPLOYER","name":"Full field-level schema, enriches cross-cutting DE-5","mode":"as-is","attested":true,"field_count":6,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 6"}]},
    {"id":"REG-DE-18","type":"DataEntity","code":"IP_NOTES","name":"Full field-level schema, enriches cross-cutting DE-6","mode":"as-is","attested":true,"field_count":4,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 7"}]},
    {"id":"REG-DE-19","type":"DataEntity","code":"IP_SELF_EMPLOYED","name":"Full field-level schema, enriches cross-cutting DE-7","mode":"as-is","attested":true,"field_count":8,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 8"}]},
    {"id":"REG-DE-20","type":"DataEntity","code":"IP_SELF_EMPLOYED2","name":"Full field-level schema, enriches cross-cutting DE-8","mode":"as-is","attested":true,"field_count":3,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 9"}]},
    {"id":"REG-DE-21","type":"DataEntity","code":"IP_TEMP_TO_PERM","name":"Full field-level schema, enriches cross-cutting DE-9","mode":"as-is","attested":true,"field_count":2,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 10"}]},
    {"id":"REG-DE-22","type":"DataEntity","code":"IP_CHANGE_NAME","name":"Full field-level schema, enriches cross-cutting DE-10","mode":"as-is","attested":true,"field_count":14,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 11"}]},
    {"id":"REG-DE-23","type":"DataEntity","code":"IP_DEPEND","name":"Full field-level schema, enriches cross-cutting DE-11","mode":"as-is","attested":true,"field_count":6,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 12"}]},
    {"id":"REG-DE-24","type":"DataEntity","code":"IP_TRANSFER","name":"Full field-level schema, enriches cross-cutting DE-12","mode":"as-is","attested":true,"field_count":4,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 13"}]},
    {"id":"REG-DE-25","type":"DataEntity","code":"ER_MASTER","name":"Full field-level schema, enriches cross-cutting DE-13","mode":"as-is","attested":true,"field_count":6,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 14"}]},
    {"id":"REG-DE-26","type":"DataEntity","code":"ER_BASIC","name":"Full field-level schema, enriches cross-cutting DE-14","mode":"as-is","attested":true,"field_count":38,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"images 15-16"}]},
    {"id":"REG-DE-27","type":"DataEntity","code":"ER_BASIC2","name":"Full field-level schema, enriches cross-cutting DE-15","mode":"as-is","attested":true,"field_count":10,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 17"}]},
    {"id":"REG-DE-28","type":"DataEntity","code":"ER_OWNER","name":"Full field-level schema, enriches cross-cutting DE-16","mode":"as-is","attested":true,"field_count":4,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 18"}]},
    {"id":"REG-DE-29","type":"DataEntity","code":"ER_TIN","name":"Full field-level schema, enriches cross-cutting DE-17","mode":"as-is","attested":true,"field_count":2,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 19"}]},
    {"id":"REG-DE-30","type":"DataEntity","code":"ER_NOTES","name":"Full field-level schema, enriches cross-cutting DE-18","mode":"as-is","attested":true,"field_count":4,"citations":[{"file":"REGISTRATION Database structure.docx","locator":"image 20"}]},
    {"id":"REG-SYS-1","type":"System","code":"NIS-ONLINE-SELF-SERVICE-PORTAL","name":"Online self-service web portal (Create new account / Log in / Request new password) for Insured Person and Employer accounts","mode":"as-is","attested":true,"citations":[{"file":"REG PROCESS - AS IS.docx","locator":"images 1-9"}]},
    {"id":"REG-ACT-1","type":"Actor","code":"EMPLOYER","name":"Employer","mode":"as-is","attested":true,"citations":[{"file":"FORM_R400F1_R1","locator":"full text"}]},
    {"id":"REG-ACT-2","type":"Actor","code":"EMPLOYED-PERSON","name":"Employed Person / Employee","mode":"as-is","attested":true,"citations":[{"file":"Document flow for the insured person.docx","locator":"full text"}]},
    {"id":"REG-ACT-3","type":"Actor","code":"SELF-EMPLOYED-PERSON","name":"Self-Employed Person","mode":"as-is","attested":true,"citations":[{"file":"Document flow for the self employed insured person.docx","locator":"full text"}]},
    {"id":"REG-ACT-4","type":"Actor","code":"VOLUNTARY-CONTRIBUTOR","name":"Voluntary Contributor","mode":"as-is","attested":true,"citations":[{"file":"Document flow for the Voluntary Contributor.docx","locator":"full text"}]},
    {"id":"REG-ACT-5","type":"Actor","code":"INSPECTOR","name":"Inspector (s.31 Cap. 36:01)","mode":"as-is","attested":true,"citations":[{"file":"FORM_R400F4A_R0","locator":"back page"}]},
    {"id":"REG-ACT-6","type":"Actor","code":"SENIOR-INSPECTOR-GEORGETOWN","name":"Senior Inspector (Georgetown Local Office only)","mode":"as-is","attested":true,"citations":[{"file":"FORM_R400F4A_R0","locator":"back page"}]},
    {"id":"REG-ACT-7","type":"Actor","code":"CHIEF-INSPECTOR-OFFICE-MANAGER-SUPERVISOR","name":"Chief Inspector / Office Manager / Local-Sub-Office Supervisor","mode":"as-is","attested":true,"citations":[{"file":"FORM_R400F4A_R0","locator":"back page"}]},
    {"id":"REG-ACT-8","type":"Actor","code":"RECORDS-OFFICER","name":"Records Officer","mode":"as-is","attested":true,"citations":[{"file":"FORM_R400F4A_R0","locator":"back page"}]},
    {"id":"REG-ACT-9","type":"Actor","code":"GENERAL-MANAGER","name":"General Manager","mode":"as-is","attested":true,"citations":[{"file":"Document flow for the Voluntary Contributor.docx","locator":"full text"},{"file":"FORM R400F2 R0","locator":"signature line"}]},
    {"id":"REG-ACT-10","type":"Actor","code":"RECORDS-SECTION","name":"Records Section","mode":"as-is","attested":true,"citations":[{"file":"REGISTRATION FORMS NIS.docx","locator":"header"}]},
    {"id":"REG-ACT-11","type":"Actor","code":"SUPERVISOR-REGISTRATION","name":"Supervisor - Registration","mode":"as-is","attested":true,"citations":[{"file":"FORM_R400F13_R0","locator":"For Official Use"},{"file":"FORM_R400F23A_R0","locator":"For Official Use"}]},
    {"id":"REG-ACT-12","type":"Actor","code":"DISPATCH-CLERK","name":"Dispatch Clerk","mode":"as-is","attested":true,"citations":[{"file":"FORM_R400F13_R0","locator":"For Official Use"}]}
  ],
  "edges": [
    {"id":"REG-E-1","from":"REG-ACT-1","relation":"performs","to":"REG-PROC-6"},
    {"id":"REG-E-2","from":"REG-PROC-6","relation":"culminates-in","to":"FRM-6"},
    {"id":"REG-E-3","from":"REG-PROC-6","relation":"also-issues","to":"FRM-3"},
    {"id":"REG-E-4","from":"REG-PROC-6","relation":"also-issues","to":"REG-FRM-3"},
    {"id":"REG-E-5","from":"FRM-6","relation":"triggers","to":"REG-PROC-8"},
    {"id":"REG-E-6","from":"REG-PROC-8","relation":"distributes","to":"REG-FRM-3"},
    {"id":"REG-E-7","from":"REG-PROC-8","relation":"distributes","to":"REG-FRM-4"},
    {"id":"REG-E-8","from":"REG-PROC-8","relation":"distributes","to":"FRM-3"},
    {"id":"REG-E-9","from":"REG-PROC-8","relation":"results-in-issuance-of","to":"REG-FRM-5"},
    {"id":"REG-E-10","from":"REG-ACT-3","relation":"submits","to":"FRM-4"},
    {"id":"REG-E-11","from":"FRM-4","relation":"routes-through","to":"REG-PROC-7"},
    {"id":"REG-E-12","from":"REG-ACT-5","relation":"certifies","to":"REG-PROC-7"},
    {"id":"REG-E-13","from":"REG-PROC-7","relation":"cites","to":"REG-15"},
    {"id":"REG-E-14","from":"REG-ACT-6","relation":"countersigns","to":"REG-PROC-7"},
    {"id":"REG-E-15","from":"REG-ACT-7","relation":"affirms","to":"REG-PROC-7"},
    {"id":"REG-E-16","from":"REG-ACT-8","relation":"allots-number-for","to":"REG-PROC-7"},
    {"id":"REG-E-17","from":"BR-17","relation":"corroborated-by","to":"REG-BR-4"},
    {"id":"REG-E-18","from":"REG-BR-4","relation":"consumes-increments","to":"DE-84"},
    {"id":"REG-E-19","from":"REG-ACT-4","relation":"must-satisfy","to":"REG-BR-1"},
    {"id":"REG-E-20","from":"REG-BR-1","relation":"corroborates","to":"BR-27"},
    {"id":"REG-E-21","from":"REG-ACT-1","relation":"must-provide","to":"REG-BR-2"},
    {"id":"REG-E-22","from":"REG-BR-2","relation":"corroborates","to":"FRM-2"},
    {"id":"REG-E-23","from":"REG-PROC-3","relation":"leads-to","to":"REG-FRM-1"},
    {"id":"REG-E-24","from":"REG-PROC-3","relation":"leads-to","to":"FRM-11"},
    {"id":"REG-E-25","from":"REG-PROC-3","relation":"leads-to","to":"REG-FRM-2"},
    {"id":"REG-E-26","from":"REG-PROC-4","relation":"leads-to","to":"FRM-7"},
    {"id":"REG-E-27","from":"REG-PROC-4","relation":"leads-to","to":"FRM-9"},
    {"id":"REG-E-28","from":"REG-PROC-4","relation":"cross-references-out-of-scope","to":"C100F1A CS R0"},
    {"id":"REG-E-29","from":"REG-PROC-4","relation":"cross-references-out-of-scope","to":"F200F1 CS R0"},
    {"id":"REG-E-30","from":"REG-PROC-5","relation":"leads-to","to":"FRM-5"},
    {"id":"REG-E-31","from":"REG-PROC-5","relation":"leads-to-on-approval","to":"FRM-33"},
    {"id":"REG-E-32","from":"REG-PROC-5","relation":"leads-to-on-approval","to":"FRM-10"},
    {"id":"REG-E-33","from":"REG-PROC-5","relation":"leads-to-on-rejection","to":"FRM-44"},
    {"id":"REG-E-34","from":["REG-DE-5","REG-DE-6","REG-DE-7","REG-DE-8","REG-DE-9","REG-DE-10"],"relation":"populate-fields-of","to":"DE-97"},
    {"id":"REG-E-35","from":"table_file_structures_csc_explanation.docx","relation":"corroborates","to":["DE-1","DE-2","DE-97"]},
    {"id":"REG-E-36","from":"REG-FRM-5","relation":"governed-by-deferred","to":"REG-39"},
    {"id":"REG-E-37","from":"REG-DE-12","relation":"governs","to":["REG-PROC-6","REG-PROC-7","REG-PROC-8"]},
    {"id":"REG-E-38","from":"REG-ACT-2","relation":"performs","to":"REG-PROC-9"},
    {"id":"REG-E-39","from":"REG-PROC-9","relation":"uses","to":"REG-FRM-6"},
    {"id":"REG-E-40","from":"REG-PROC-9","relation":"uses","to":"REG-FRM-7"},
    {"id":"REG-E-41","from":"REG-PROC-9","relation":"runs-on","to":"REG-SYS-1"},
    {"id":"REG-E-42","from":"REG-PROC-9","relation":"presupposes-completion-of","to":"REG-PROC-3"},
    {"id":"REG-E-43","from":"REG-ACT-1","relation":"performs","to":"REG-PROC-10"},
    {"id":"REG-E-44","from":"REG-PROC-10","relation":"uses","to":"REG-FRM-8"},
    {"id":"REG-E-45","from":"REG-PROC-10","relation":"uses","to":"REG-FRM-9"},
    {"id":"REG-E-46","from":"REG-PROC-10","relation":"runs-on","to":"REG-SYS-1"},
    {"id":"REG-E-47","from":"REG-PROC-10","relation":"presupposes-completion-of","to":"REG-PROC-6"},
    {"id":"REG-E-48","from":"REG-FRM-6","relation":"references","to":"DE-1"},
    {"id":"REG-E-49","from":"REG-FRM-8","relation":"references","to":"DE-13"},
    {"id":"REG-E-50","from":"REG-DE-13","relation":"enriches","to":"DE-1"},
    {"id":"REG-E-51","from":"REG-DE-14","relation":"enriches","to":"DE-2"},
    {"id":"REG-E-52","from":"REG-DE-15","relation":"enriches","to":"DE-3"},
    {"id":"REG-E-53","from":"REG-DE-16","relation":"enriches","to":"DE-4"},
    {"id":"REG-E-54","from":"REG-DE-17","relation":"enriches","to":"DE-5"},
    {"id":"REG-E-55","from":"REG-DE-18","relation":"enriches","to":"DE-6"},
    {"id":"REG-E-56","from":"REG-DE-19","relation":"enriches","to":"DE-7"},
    {"id":"REG-E-57","from":"REG-DE-20","relation":"enriches","to":"DE-8"},
    {"id":"REG-E-58","from":"REG-DE-21","relation":"enriches","to":"DE-9"},
    {"id":"REG-E-59","from":"REG-DE-22","relation":"enriches","to":"DE-10"},
    {"id":"REG-E-60","from":"REG-DE-23","relation":"enriches","to":"DE-11"},
    {"id":"REG-E-61","from":"REG-DE-24","relation":"enriches","to":"DE-12"},
    {"id":"REG-E-62","from":"REG-DE-25","relation":"enriches","to":"DE-13"},
    {"id":"REG-E-63","from":"REG-DE-26","relation":"enriches","to":"DE-14"},
    {"id":"REG-E-64","from":"REG-DE-27","relation":"enriches","to":"DE-15"},
    {"id":"REG-E-65","from":"REG-DE-28","relation":"enriches","to":"DE-16"},
    {"id":"REG-E-66","from":"REG-DE-29","relation":"enriches","to":"DE-17"},
    {"id":"REG-E-67","from":"REG-DE-30","relation":"enriches","to":"DE-18"},
    {"id":"REG-E-68","from":"REG-BR-5","relation":"applies-to","to":["REG-DE-13","REG-DE-14","REG-DE-15","REG-DE-16","REG-DE-17","REG-DE-18","REG-DE-19","REG-DE-20","REG-DE-21","REG-DE-22","REG-DE-23","REG-DE-24","REG-DE-25","REG-DE-26","REG-DE-27","REG-DE-28","REG-DE-29","REG-DE-30"]}
  ]
}
```

## GATE — AWAITING HUMAN REVIEW

**Scoped re-run summary (2026-07-08):** the two previously text-thin documents flagged in the
first-pass gate (`REG PROCESS - AS IS.docx` and `REGISTRATION Database structure.docx`) have now
been fully extracted by unzipping each `.docx` and viewing its embedded PNG images directly (no
`.emf`/`.wmf` conversion was needed — all images were plain PNG). Both gap items are **CLOSED** in
`02_gap_ledger.md` (see updated ledger). Highlights:

1. **`REG PROCESS - AS IS.docx` (high-confidence, closed):** the document does **not** depict the
   paper-based NIS registration process (that remains covered by `REG-PROC-3/6/7/8` and Forms
   R400F1/R400F4/R400F4A). It depicts an **online self-service web portal** ("Create new account" /
   "Log in" / "Request new password") through which an already-registered Insured Person or
   Employer creates a portal account, keyed on their existing NIS Number or Employer Registration
   Number respectively. This is now captured as `REG-SYS-1` (System), `REG-PROC-9`/`REG-PROC-10`
   (Processes), and `REG-FRM-6/7/8/9` (Forms, every field transcribed). **This finding materially
   changes what the registry's "high confidence, titled exactly as the as-is registration process"
   document actually documents — flagging for explicit human sign-off, since a downstream
   Auditor/Composer reading only the node names ("Employee/Employer Registration Process") could
   otherwise wrongly assume this is the paper registration flow.**
2. **`REGISTRATION Database structure.docx` (closed):** all 18 legacy tables (`IP_MASTER` through
   `IP_TRANSFER`, `ER_MASTER` through `ER_NOTES`) are now captured with full field/type/picture
   detail (`REG-DE-13`..`REG-DE-30`), and every field count exactly matches the row-range citations
   already attested in cross-cutting `DE-1`..`DE-18` — a clean third-source corroboration with
   **zero contradictions**. This is enrichment (more granular typing than any prior source), not
   new fact-in-kind, since the tables and their existence were already attested in cross-cutting.

**Inferred / partial-confidence items still requiring sign-off (carried over, unchanged):**
- `REG-FRM-3` (R400F5 R0), `REG-FRM-4` (R400F5A R0), `REG-FRM-5` (R400F6 R0) — existence attested
  only via a third-party letter's description; still no standalone copy found.
- `REG-DE-12` (Role/Security Access Matrix) — role/action **structure** attested, grant matrix
  still unreadable.

**New item for sign-off:**
- `REG-FRM-6`/`REG-FRM-7`/`REG-FRM-8`/`REG-FRM-9` (portal UI screens) have **no official NIS form
  code** (unlike every other Form node in this file, which keys on a code like `R400F13 R0`). A
  descriptive placeholder code was used (`PORTAL-IP-CREATE-ACCOUNT` etc.) per the key-on-code rule's
  intent, but this should be confirmed against the client's own naming (if any) before the Composer
  treats it as a stable key.
- `REG-SYS-1`'s identification with the NIS-published `esched.nis.org.gy` electronic
  schedule-submission portal (per `outputs/00_context.md`) is corroborating-but-not-certain — no
  domain name or system name appears inside `REG PROCESS - AS IS.docx` itself. Treat the two as the
  same system only provisionally.

**Gap count:** see `outputs/registration/02_gap_ledger.md` — 7 gap items remain open (down from 9;
2 closed this pass), plus the 4 intent-leaning sentences already routed out.

**Node counts (cumulative, this file):** 10 Process (was 8, +2), 9 Form (was 5, +4), 5 BusinessRule
(was 4, +1), 30 DataEntity (was 12, +18), 12 Actor (unchanged), 1 System (new type, +1) = **67
nodes**, plus 20 cross-cutting Form/DataEntity/BusinessRule/Regulation/System ids reused by citation
(not duplicated, up from 13 — added DE-4..DE-18 and SYS-1 to the reused list). **68 edges** (was
37, +31).

Do not run the Auditor. Awaiting human review of the gate items above, in particular: (1) sign-off
that `REG PROCESS - AS IS.docx` is correctly understood as the online-portal self-service flow
rather than the paper registration process (a re-labelling that affects how this "high confidence"
document is used downstream), (2) confirmation of the placeholder codes for the four portal-screen
Form nodes, (3) whether R400F5/R400F5A/R400F6 R0 exist as standalone documents anywhere not yet
searched, and (4) confirmation that the C100F1A/F200F1 CS R0 cross-capability deferral to
`contributions` is correct.

### Human gate decisions (recorded 2026-07-08)

1. **`REG PROCESS - AS IS.docx` re-labelling — confirmed.** Understood as the online-portal
   self-service account-creation flow, distinct from the paper registration process.
2. **Placeholder form codes (`PORTAL-IP-CREATE-ACCOUNT` etc.) — accepted as-is for now.** No official
   NIS code available; revisit if one surfaces later.
3. **R400F5/R400F5A/R400F6 R0 — logged as a gap**, not chased further this pass.
4. **C100F1A/F200F1 CS R0 deferral to `contributions` — confirmed correct.**
5. **`REG-SYS-1`'s identification with `esched.nis.org.gy` stays provisional** (no explicit
   confirmation given) — treat as corroborating-but-not-certain per the Excavator's own caveat,
   pending a firmer source.

**GATE: APPROVED.** Ready for the Auditor.
