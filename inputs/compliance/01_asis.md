# 01 — As-Is Extraction (Excavator) — Compliance

Capability: **compliance**. Extracted from SharePoint sources tagged `capability: compliance`,
`mode: as-is` in `outputs/00_source_registry.md` (registry rows under
`NIS - External/Discovery/Compliance/*`). BRDs, Blue Prints, and BMAD-output folders were **not**
opened, per the golden guardrail — this specifically excludes `NIS_Compliance_Appeals_BRD_v1.0/
v1.1/v1.2*.docx` and `NIS_Compliance_Appeals_Module_FRD_v1_0.docx` (found repeatedly during
SharePoint search under `08 - Project Management/BRD/...`, `NIS - External/Blue Prints Documents
for NIS Review/...`, and `02 - Analysis and Design/Phase-1 Discovery Blueprint Docs/BP_BRDs|BP_FRDs/
...`) — none of these were read for content. `MAD-NIS-Repo/Client Documents/Compliance/*` is the
Librarian-confirmed byte-identical duplicate mirror of `NIS - External/Discovery/Compliance/*`;
where SharePoint search surfaced content only via the mirror URI, the canonical
`NIS - External/Discovery/Compliance/...` path is cited below (per the registry's dedup finding),
not the mirror.

## Sources used (as-is, compliance)

| ID | File | Path | Notes |
|---|---|---|---|
| D1 | Application_for_Compliance_Certificate_Employers.pdf | `NIS - External/Discovery/Compliance/Application_for_Compliance_Certificate_Employers.pdf` | Text-extractable. Form C100F72 R1. Full text read. |
| D2 | Application_for_Compliance_Certificate_Self-Employed.pdf | `NIS - External/Discovery/Compliance/Application_for_Compliance_Certificate_Self-Employed.pdf` | Text-extractable. Form C100F72A R1. Full text read. |
| D3 | C100- Issuance of Compliance Certificates.pdf | `NIS - External/Discovery/Compliance/C100- Issuance of Compliance Certificates.pdf` | Text-extractable (23 pages, page-numbered footers "C100 Revision Date: April, 2026 <n>"). Full procedure document read in full, including Appendices I-VIII (specimen forms). This is the master SOP for the compliance-certificate process. |
| D4 | Disapproval of Compliance Certificate - Employer.pdf | `NIS - External/Discovery/Compliance/Disapproval of Compliance Certificate - Employer.pdf` | **UNREADABLE — scanned image PDF, no extractable text returned by `read_resource`; no download/OCR path available in this environment (no `downloadUrl`, no authenticated fetch tool).** Logged as a gap. Content is likely near-identical to the generic Form C100F78 R0 specimen reproduced in D3 Appendix VII, but the Employer-specific variant could not be independently confirmed. |
| D5 | Disapproval of Compliance Certificate - Self employed.pdf | `NIS - External/Discovery/Compliance/Disapproval of Compliance Certificate - Self employed.pdf` | **UNREADABLE — scanned image PDF**, same limitation as D4. Logged as a gap. |
| D6 | Temporaty compliance certificate - Employer.pdf | `NIS - External/Discovery/Compliance/Temporaty compliance certificate - Employer.pdf` | **UNREADABLE — scanned image PDF**, same limitation as D4. Likely near-identical to Form C100F88 R0 specimen in D3 Appendix IV. Logged as a gap. (Filename typo "Temporaty" is in the source file name itself, not introduced here.) |
| D7 | Temporary compliance certificate - Self employed.pdf | `NIS - External/Discovery/Compliance/Temporary compliance certificate - Self employed.pdf` | **UNREADABLE — scanned image PDF**, same limitation as D4. Logged as a gap. |
| D8 | out of Jurisdiction(oil and gas).docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/out of Jurisdiction(oil and gas).docx` | Text-extractable, full letter read. |
| D9 | 183(oil and gas).docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/183(oil and gas).docx` | Text-extractable, full letter read. |
| D10 | Caricom(oil and gas).docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/Caricom(oil and gas).docx` | Text-extractable, full letter read. |
| D11 | Independent Contractor(oil and gas).docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/Independent Contractor(oil and gas).docx` | Text-extractable, full letter read. A second copy, `Independent Contractor(oil and gas) (1).docx`, exists in the same folder and is byte-identical (same reference number `GLO/L/25/12/10701`, same body) — treated as one document under two filenames, not double-counted. |
| D12 | Student.docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/Student.docx` | Text-extractable, full letter read. **Flagged — see Process Note below; this template's content does not describe a non-liability/exemption, unlike the other 13.** |
| D13 | Inactive- Employer.docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/Inactive- Employer.docx` | Text-extractable, full letter read. |
| D14 | Registration in process.docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/Registration in process.docx` | Text-extractable, full letter read. |
| D15 | Employed- tender.docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/Employed- tender.docx` | Text-extractable, full letter read. |
| D16 | Over 60-Registered.docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/Over 60-Registered.docx` | Text-extractable, full letter read. |
| D17 | Inactive- Self Employed.docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/Inactive- Self Employed.docx` | Text-extractable, full letter read. |
| D18 | Over 60-not registered.docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/Over 60-not registered.docx` | Text-extractable, full letter read. |
| D19 | Employed- work permit, firearm.docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/Employed- work permit, firearm.docx` | Text-extractable, full letter read. |
| D20 | Unemployed.docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/Unemployed.docx` | Text-extractable, full letter read. |
| D21 | Voluntary.docx | `NIS - External/Discovery/Compliance/Non-Liability Templates/Voluntary.docx` | Text-extractable, full letter read. |

This accounts for all rows tagged `capability: compliance` in `00_source_registry.md`
(`Discovery/Compliance/Non-Liability Templates/*.docx` [14 files, D8-D21], `Application_for_
Compliance_Certificate_Employers/Self-Employed.pdf` [D1-D2], `C100- Issuance of Compliance
Certificates.pdf` [D3], `Disapproval of Compliance Certificate - Employer/Self employed.pdf`
[D4-D5], `Temporary/Temporaty compliance certificate - Self employed/Employer.pdf` [D6-D7]) —
21 distinct files (22 counting the D11 duplicate), matching the registry's "~20 files" estimate.

## Process note — D12 (Student.docx) flagged as a likely mislabeled template

Unlike the other 13 Non-Liability Templates, D12 does **not** state that the subject is exempt
from contributions or not liable to register. It confirms Mr. Profit **is** registered as an
employed person with an allotted Social Security Number, under an employer (a university), and
that he is a student. Filed alongside 13 genuine non-liability exemption letters under a folder
named "Non-Liability Templates," but its content reads as a registration/employment-status
**confirmation** letter, not a non-liability determination. Extracted as-is verbatim (attested to
what the document says), but flagged for the Auditor/Arbiter as a possible filing error or a
non-liability category this Excavator does not fully understand from the text alone — recommend
an SME check rather than silent recharacterization.

## Capability-boundary note for the Arbiter/Weaver (not resolved here)

Disapproval ground (a) "contributions... due owing and payable" and ground (f) "failed to honour
your agreement with the National Insurance Board in liquidating your indebtedness" (D3, Appendix
VII, p.22) directly reference the same indebtedness/agreement concepts documented in the
`debt-management` capability's own sources (`Debt Management Overview.pptx`, `Entering Emp.
Agreement Cases in Module.docx`, `Steps for Court Action.docx`). This capability's compliance
Disapproval process **consumes** a debt/agreement status that `debt-management` owns and produces;
no attempt is made here to merge the two capabilities' facts — flagged as a cross-capability
touchpoint for the Weaver's canonical-entity pass. None of the compliance-tagged source documents
read for this extraction describe contribution-rate calculation or court-action/debt-recovery
mechanics themselves, so no mis-scoping of documents *into* this capability was found.

## Nodes

| id | type | code | name | mode | attested? | citation |
|---|---|---|---|---|---|---|
| S-1 | System | NIMS | National Insurance Management System (legacy system-of-record; "compliance screen") | as-is | attested | {D3, p.4 "the information is entered on NIMS"}; {D3, p.10 "verifies the information on NIMS"} |
| R-1 | Regulation | Cap. 36:01 | National Insurance and Social Security Act, Chapter 36:01 | as-is | attested | {D3, p.8 "previously fulfilled the obligations under the National Insurance Act, Chapter 36:01"}; {D3, p.10 "in relation to registration of self and employees and collection and payment of contributions"} |
| R-2 | Regulation | — | National Insurance Regulations (offence/prosecution basis for disapproval) | as-is | attested | {D3, p.22, Appendix VII "These omissions and commissions are offences under the National Insurance Regulations..."} |
| A-1 | Actor | — | Employer (Applicant) | as-is | attested | {D1, "PARTICULARS OF EMPLOYER"} |
| A-2 | Actor | — | Self-Employed Person (Applicant) | as-is | attested | {D2, "Name of Applicant"} |
| A-3 | Actor | — | Compliance Processing Unit Clerk | as-is | attested | {D3, p.4 "The Clerk at the Compliance Processing Unit receives the Application..."} |
| A-4 | Actor | — | Cashier | as-is | attested | {D3, p.5 "The Cashier prepares a receipt for the payment received..."} |
| A-5 | Actor | — | Senior Inspector / Inspector | as-is | attested | {D3, p.5 "the Clerk notifies the Senior Inspector/Inspector"} |
| A-6 | Actor | — | Chief Inspector / Office Manager / Local Office Supervisor | as-is | attested | {D3, p.5 "notifies the Chief Inspector/Office Manager who approves the application on NIMS"} |
| A-7 | Actor | — | Head Office Manager / Area Manager | as-is | attested | {D3, p.10 "notifies the Head Office Manager/Area Manager who approves or disapproves the application on NIMS"} |
| A-8 | Actor | — | Assistant General Manager – Operations (AGM Operations) | as-is | attested | {D3, p.4 "monitored by the Assistant General Manager – Operations"} |
| A-9 | Actor | — | Chief Management Auditor | as-is | attested | {D3, p.4 "audited by the Chief Management Auditor to ensure that the integrity is safeguarded"} |
| A-10 | Actor | — | General Manager | as-is | attested | {D1, "General Manager National Insurance Scheme"}; {D3, p.22, signature block of Disapproval letter} |
| A-11 | Actor | — | District Inspector | as-is | attested | {D3, p.10 "will assign the District Inspector to carry out an investigation"} |
| A-12 | Actor | — | Office Supervisor (Lethem) / Area Manager (Lethem) | as-is | attested | {D3, p.10 "For Lethem Local Office, the Senior Inspector (Office Supervisor) attached to the Office will carry out the investigation"} |
| A-13 | Actor | — | National Procurement and Tender Board Administration (external recipient) | as-is | attested | {D3, p.11 "a copy is sent to the National Procurement and Tender Board Administration"} |
| A-14 | Actor | — | National Insurance Board | as-is | attested | {D1, "Has an Agreement been sanctioned by National Insurance Board?"} |
| A-15 | Actor | — | Chief Inspector (Non-Liability letter signatory) | as-is | attested | {D8–D21, signature block "CHIEF INSPECTOR" on every template} |
| F-1 | Form | C100F72 R1 | Application for Compliance Certificate (Employers) | as-is | attested | {D1, full form}; {D3, Appendix I, p.13-14} |
| F-2 | Form | C100F72A R1 | Application for Compliance Certificate (Self-Employed Persons) | as-is | attested | {D2, full form}; {D3, Appendix II, p.15-16} |
| F-3 | Form | C100F83 R1 | Compliance Certificate — Acknowledgement Slip | as-is | attested | {D3, Appendix III, p.17} |
| F-4 | Form | C100F88 R0 | Temporary Compliance Certificate (certificate specimen) | as-is | attested | {D3, Appendix IV, p.18} |
| F-5 | Form | C100F2 INSP R0 | Inspector's Report — Daily Record of Visit | as-is | attested | {D3, Appendix V, p.19} |
| F-6 | Form | C100F87 R0 | Standard Compliance Certificate (certificate specimen) | as-is | attested | {D3, Appendix VI, p.20} |
| F-7 | Form | C100F78 R0 | Disapproval of Compliance Certificate (letter) | as-is | attested | {D3, Appendix VII, p.21-22} |
| F-8 | Form | C100F89 R0 | Trusted Traders Compliance Certificate (certificate specimen) | as-is | attested | {D3, Appendix VIII, p.23} |
| F-9 | Form | — (no control number visible) | Non-Liability Certification Letter (generic "TO WHOM IT MAY CONCERN" template, 13 exemption variants + 1 flagged non-exemption variant) | as-is | attested | {D8–D21, common letter structure: case ref. `GLO/L/YY/MM/NNNN`, date, addressee, body, "Yours faithfully, NATIONAL INSURANCE", Chief Inspector signature line, validity note} |
| P-1 | Process | C100 | Issuance of Compliance Certificate (Automatic One-off Temporary / Standard / Trusted Traders) | as-is | attested | {D3, whole document, p.1-23} |
| P-2 | Process | — | Non-Liability Determination and Letter Issuance | as-is | inferred | {D8–D21} — the output artifact (the letter) is attested; the internal decision/approval workflow that produces it is **not documented in any source read** (no SOP equivalent to D3 was found for this process) — inferred solely from the consistent structure of the 13-14 output letters. Logged as a gap below. |
| DE-1 | DataEntity | — | NIMS "compliance screen" (compliance status data entry) | as-is | attested | {D3, p.4 "enters the information on the system using the compliance screen"} |
| DE-2 | DataEntity | — | Compliance Certificate Dispatch Ledger | as-is | attested | {D3, p.6 "The Certificate is recorded in the dispatch book"}; {D3, p.11 "All Compliance Certificates issued are entered in a dispatch ledger"} |
| DE-3 | DataEntity | — | Ledger for visits to Temporary-Certificate holders (follow-up investigation record) | as-is | attested | {D3, p.6 "record the visit... in the Ledger so prepared for visits to persons who were issued with Temporary Certificates"} |

### BusinessRule nodes

| id | type | name | mode | attested? | citation |
|---|---|---|---|---|---|
| BR-1 | BusinessRule | Three certificate categories exist: Automatic One-off Temporary, Standard, Trusted Traders Compliance Certificates | as-is | attested | {D3, p.2} |
| BR-2 | BusinessRule | Application + certificate cost submitted to Georgetown Local Office or nearest NIS office in the district where the applicant is bidding for the contract | as-is | attested | {D3, p.2} |
| BR-3 | BusinessRule | Employers use Form C100F72 R1; Self-Employed persons use Form C100F72A R1; each application reviewed by an Inspector/Designated Officer to determine which certificate category applies | as-is | attested | {D3, p.2} |
| BR-4 | BusinessRule | Temporary Certificate qualifying condition: issued to first-time applicants and/or persons in business <1 year who do not meet Standard Certificate requirements | as-is | attested | {D3, p.4} |
| BR-5 | BusinessRule | Temporary Certificate: cost $1,000, paid at submission; valid 3 months | as-is | attested | {D3, p.4} |
| BR-6 | BusinessRule | Temporary Certificate issuance system is monitored by AGM-Operations and audited by the Chief Management Auditor | as-is | attested | {D3, p.4} |
| BR-7 | BusinessRule | Temporary Certificate: qualifying requirement is simply being a Registered Employer/Self-Employed person of NIS; processed within 3-5 working days, issued at the office of application | as-is | attested | {D3, p.4} |
| BR-8 | BusinessRule | Temporary Certificate procedure (11 steps): Clerk receives/stamps/checks application → query resolution with applicant → NIMS data entry → payment to Cashier → receipt + acknowledgement slip issued (with collection date) → Clerk emails Senior Inspector/Inspector (cc Chief Inspector, Head Office Manager) → Senior Inspector/Inspector verifies on NIMS → Chief Inspector/Office Manager approves on NIMS and authorizes printing → certificate signed/stamped by Chief Inspector/Office Manager/Local Office Supervisor after validity check → recorded in dispatch book, applicant signs → application assigned to Senior Inspectors/Inspectors for follow-up investigation | as-is | attested | {D3, p.4-5} |
| BR-9 | BusinessRule | All issued certificates recorded on the system; Chief Inspector/Office Manager/Local Office Supervisor generates a monthly report of Temporary Certificates issued to AGM-Operations, copied to the Chief Management Auditor | as-is | attested | {D3, p.6} |
| BR-10 | BusinessRule | Follow-up investigation of Temporary-Certificate holders must be assigned to Senior Inspectors/Inspectors who are **not** responsible for that district; visit recorded in a dedicated Ledger with the employer/self-employed person's signature confirming the investigation occurred | as-is | attested | {D3, p.6} |
| BR-11 | BusinessRule | Follow-up investigation must complete within 7 days unless AGM-Operations authorizes an extension | as-is | attested | {D3, p.6} |
| BR-12 | BusinessRule | If, within the 3-month Temporary Certificate validity period, the Employer/Self-Employed person remains indebted and does not settle the debt in full or enter an agreement with the Scheme, no Standard Certificate will be considered until the obligation is honoured in full | as-is | attested | {D3, p.6} |
| BR-13 | BusinessRule | Senior Inspector/Inspector must submit a weekly report of all investigations conducted to the Chief Inspector/Office Manager | as-is | attested | {D3, p.6} |
| BR-14 | BusinessRule | Standard Compliance Certificate qualifying condition: business in operation >1 year, compliant in the last 12 months — applies regardless of first-time-applicant status, contribution timeliness, or electronic-submission method | as-is | attested | {D3, p.7} |
| BR-15 | BusinessRule | Standard Certificate: cost $2,500, paid at submission; valid 1 year; processed within 5 working days, issued at the office of application | as-is | attested | {D3, p.7} |
| BR-16 | BusinessRule | Standard Certificate — Employer eligibility (9 conditions): correct-rate contributions and compliant in last 12 months (certificate withheld if payment is by cheque until the cheque clears); all contributions up-to-date for employer and every employee; all employees registered with permanent Social Security Numbers; Employment Register maintained; approved Wages/Earnings Record maintained per the Regulations; Accident Register maintained where ≥10 persons employed; no outstanding Court matters/Non-Payment Statement/antecedent; a successor company (same name) of a defaulting employer is denied unless contributions are brought up-to-date, subject to official transfer of liabilities; an employer out of employment but previously compliant under Cap. 36:01, applying to secure new employment, is granted the certificate provided the temporary cessation was reported within 1 month of stoppage | as-is | attested | {D3, p.7-8} |
| BR-17 | BusinessRule | Standard Certificate — Self-Employed eligibility (4 conditions): correct-rate contributions for self (and for employees if also an employer); all contributions up-to-date in both capacities plus other legal requirements fulfilled; no outstanding Court matters/Non-Payment Statement/antecedent; a self-employed person who was employed and returned to self-employment, previously compliant under Cap. 36:01, is granted the certificate to secure self-employment | as-is | attested | {D3, p.8-9} |
| BR-18 | BusinessRule | Failure to meet Standard eligibility requirements results in the certificate not being issued | as-is | attested | {D3, p.9} |
| BR-19 | BusinessRule | Standard Certificate procedure — intake steps mirror the Temporary Certificate procedure (receive/stamp/check → query resolution → NIMS entry → payment/receipt → acknowledgement slip) | as-is | attested | {D3, p.9-10} |
| BR-20 | BusinessRule | Standard Certificate procedure — application forwarded to Chief Inspector/Office Manager/Local Office Supervisor, who assigns a District Inspector (or, for Lethem, the Senior Inspector/Office Supervisor) to investigate compliance with Cap. 36:01, including verifying an Accident Register, Employment Register, and Wages Record on the employer's premises | as-is | attested | {D3, p.10} |
| BR-21 | BusinessRule | Investigating Inspector completes Form C100F2 INSP R0 (Inspector's Report), also entered on NIMS; Senior Inspector cross-checks the NIMS entry against the report; report and application are forwarded to the Chief Inspector/Office Manager/Local Office Supervisor (or Area Manager for Lethem) for verification | as-is | attested | {D3, p.10} |
| BR-22 | BusinessRule | Chief Inspector/Office Manager/Local Office Supervisor verifies the NIMS record; if no errors, recommends issuance; if a query exists, it is flagged on NIMS and the certificate is withheld | as-is | attested | {D3, p.10} |
| BR-23 | BusinessRule | Head Office Manager/Area Manager approves or disapproves the application on NIMS; approved applications proceed to certificate printing | as-is | attested | {D3, p.10} |
| BR-24 | BusinessRule | Printed Standard Certificates are signed/stamped by the Head Office Manager/Area Manager/Office Manager/Local Office Supervisor, dispatched, and logged in a dispatch ledger requiring the applicant's signature | as-is | attested | {D3, p.10-11} |
| BR-25 | BusinessRule | If the Compliance Certificate is for tendering on a government contract, a copy is sent to the National Procurement and Tender Board Administration | as-is | attested | {D3, p.11} |
| BR-26 | BusinessRule | An application may be referred/returned to the Inspector at any stage of examination by the Senior Inspector, Chief Inspector, Office Manager, or Local Office Supervisor if any compliance aspect was not addressed | as-is | attested | {D3, p.11} |
| BR-27 | BusinessRule | Applicants not approved are issued Form C100F78 R0 (Disapproval of Compliance Certificate), signed by the Head Office Manager/Area Manager/Office Manager/Local Office Supervisor | as-is | attested | {D3, p.11} |
| BR-28 | BusinessRule | At Georgetown Local Office, one copy of the Disapproval Notice is forwarded to the Chief Inspector; at Local Offices, the Office Manager/Local Office Supervisor (or Office Supervisor-Lethem) retains a copy | as-is | attested | {D3, p.11} |
| BR-29 | BusinessRule | A copy of every decision (approval or disapproval) is attached to the corresponding application and report, filed, and entered on the computer system | as-is | attested | {D3, p.11} |
| BR-30 | BusinessRule | A monthly report of actions taken and certificates issued is prepared by the Chief Inspector/Office Manager/Local Office Supervisor and routed to AGM-Operations via the Area Manager/Head Office Manager, who forwards a copy to the Chief Management Auditor | as-is | attested | {D3, p.11} |
| BR-31 | BusinessRule | Disapproval grounds (form lists 9 checkable reasons, a-i): (a) contributions due, owing and payable in respect of self/employees; (b) uncorrected contribution-schedule errors (incorrect registration/contribution info, name, dates, mismatched amounts); (c) failure to keep and maintain a register of each employee; (d) failure to produce the employee register/wages records or furnish information to an NIS Inspector on request; (e) failure to keep employee register, accident register, and wages sheet for five (5) years; (f) failure to honour an agreement with the National Insurance Board in liquidating indebtedness; (g) erroneous classification of employees as contractors/self-employed persons; (h) no evidence of registration as an employer; (i) other (free text) | as-is | attested | {D3, Appendix VII, p.21-22} |
| BR-32 | BusinessRule | Disapproval letter states the listed omissions/commissions are offences under the National Insurance Regulations for which the applicant may be liable to prosecution | as-is | attested | {D3, Appendix VII, p.22} |
| BR-33 | BusinessRule | Trusted Traders Certificate qualifying condition: company with a demonstrated compliance track record, Contributor for ≥5 years | as-is | attested | {D3, p.12} |
| BR-34 | BusinessRule | Trusted Traders Certificate: cost $10,000; valid 3 years; processed within 5-7 working days, issued at the office of application | as-is | attested | {D3, p.12} |
| BR-35 | BusinessRule | Trusted Traders Certificate process/criteria mirror the Standard Certificate procedure, but the certificate is signed/stamped by the General Manager/Office Manager/Local Office Supervisor only after verification by the Chief Inspector and approval by AGM-Operations | as-is | attested | {D3, p.12} |
| BR-36 | BusinessRule | Every Non-Liability Certification Letter is valid for three (3) months from its date of issue | as-is | attested | {D8, D9, D10, D11, D12, D13, D14, D15, D16, D17, D18, D19, D20, D21 — validity clause present verbatim in all 14 templates} |
| BR-37 | BusinessRule | Non-liability ground — out-of-jurisdiction employer (oil & gas sector): a person whose employer does not fall within Guyana's jurisdiction is not liable to be registered as an employed person; advised of legal obligations if their classification changes to Employer or Self-Employed Person | as-is | attested | {D8, full letter} |
| BR-38 | BusinessRule | Non-liability ground — 183-day rule (oil & gas sector): a person whose stint in Guyana will not exceed 183 days is not liable to be registered as an employed person | as-is | attested | {D9, full letter} |
| BR-39 | BusinessRule | Non-liability ground — CARICOM Reciprocal Agreement: a person is not liable for remittances where the CARICOM Reciprocal Agreement allows a stay in Guyana of up to two (2) years; liability arises if the stay exceeds 2 years or the person's classification changes to Employer/Self-Employed | as-is | attested | {D10, full letter (employee case)}; {D11, full letter (independent contractor case) — same 2-year rule applied} |
| BR-40 | BusinessRule | Non-liability ground — inactive employer/self-employed person: exemption from liability to remit contributions for a specific past period, granted based on evidence presented as of a stated date; obligations resume for any contract awarded after that date | as-is | attested | {D13, Inactive-Employer letter}; {D17, Inactive-Self-Employed letter} |
| BR-41 | BusinessRule | Registration-in-process: a self-employed applicant previously registered and currently completing re-registration is informed of legal obligations that apply once registration is complete and upon any future contract award | as-is | attested | {D14, full letter} |
| BR-42 | BusinessRule | Non-liability ground — obligations met via a named employer (tender/work-permit context): a registered employed person's NIS obligations are confirmed as met through their employer of record, stated for the purpose of a tender bid or work-permit/firearm-licence application | as-is | attested | {D15, Employed-tender letter}; {D19, Employed-work permit/firearm letter} |
| BR-43 | BusinessRule | Non-liability ground — over 60, registered: a registered person over 60 years of age is not liable to pay contributions and is confirmed not indebted to the Scheme; must register as an Employer if that status changes | as-is | attested | {D16, full letter} |
| BR-44 | BusinessRule | Non-liability ground — over 60, not registered: a person over 60 years of age who is not registered with NIS is not liable to pay contributions and is confirmed not indebted; must register if they become an Employer | as-is | attested | {D18, full letter} |
| BR-45 | BusinessRule | Non-liability ground — self-reported unemployed: a registered person who has informed NIS they are presently unemployed is advised of legal obligations that apply should their status become Employed | as-is | attested | {D20, full letter} |
| BR-46 | BusinessRule | Non-liability ground — unpaid volunteer: a person not registered with NIS, alleged to be an unpaid volunteer receiving no wages, salary, or stipend, is not liable to pay contributions as an employed or self-employed person on that basis | as-is | attested | {D21, full letter} |
| BR-47 | BusinessRule | Case reference numbering for Non-Liability Letters follows the pattern `GLO/L/YY/MM/NNNN` (observed across all 14 templates, e.g. `GLO/L/26/06/6682`) | as-is | attested | {D8–D21, letter headers} |
| BR-48 | BusinessRule | All Non-Liability Letters are addressed generically "TO WHOM IT MAY CONCERN," signed "NATIONAL INSURANCE – GEORGETOWN" or "NATIONAL INSURANCE – GUYANA," and signed by the Chief Inspector | as-is | attested | {D8–D21, letter structure} |

## Forms — full field transcription

### F-1 — C100F72 R1 — Application for Compliance Certificate (Employers) {D1; D3 Appendix I}
Two-sided form. Side (a):
- Name of Employer
- Address
- Registration No.
- Date of Registration
- NIS # of Employer
- Date Business Commenced
- Nature of Business
- Number of Employees at Date of Application
- Reason for Application
- Period of inactivity from date of registration, if not previously disclosed
- Type of Compliance Certificate applied for (tick one): (a) Automatic One-off Temporary Compliance Certificate; (b) Standard Compliance Certificate; (c) Trusted Traders Compliance Certificate
- Have you received any contract(s) within the last 12 months? (Yes/No) — if yes: (a) Value of contract; (b) Date contract was received; (c) Nature of contract; (d) Site
- What System is used to Pay Contributions?
- Period of last payment
- Receipt Number(s)
- Is Register of Employees updated? (Yes/No)
- Is there an Accident Register on the Premises? (Yes/No)
- Is there a Wages Record on the Premises? (Yes/No)
- Signature of Applicant / Date / Title
- FOR OFFICIAL USE: Is Employer Indebted to NIS? (Yes/No); If Yes, Amount Owing; Period of Indebtedness; Has an Agreement been sanctioned by National Insurance Board? (Yes/No); If sanctioned, are Terms being met? (Yes/No); How much has been paid since Commencement of issue?; Are all Employees Registered? (Yes/No); If No, what arrangements have been made to obtain their Social Security Numbers?
- Certification statement ("I, ___, examined the records of this employer, and I am recommending/not recommending...") / Inspector signature / Date

Side (b):
- Declaration by Chief Inspector/Office Manager (free-text block) / Signature / Date
- TO BE COMPLETED BY CASHIER: Amount Paid; Receipt Number; Cashier's Signature; Date Paid Stamp
- List of required documents: (1) National Identification Card, (2) Social Security Card, (3) TIN Certificate, (4) Business Registration

### F-2 — C100F72A R1 — Application for Compliance Certificate (Self-Employed Persons) {D2; D3 Appendix II}
Side (a):
- Name of Applicant
- Address of Applicant
- Are you registered as an Employer? (Yes/No) — if Yes, registration number
- N.I.S. #
- Date of Birth
- Date of Registration
- Occupation
- Address of Business
- Type of Business
- Date Business Commenced
- Period Business did not operate during the last two (2) years
- Reason for Application
- Period of inactivity from date of registration, if not previously disclosed
- Type of Compliance Certificate applied for (tick one): (a) Automatic One-off Temporary Compliance Certificate; (b) Standard Compliance Certificate; (c) Trusted Traders Compliance Certificate
- Period of last payment
- Receipt Number(s)
- Have you received any contract(s) within the last 12 months? (Yes/No) — if yes: (a) Value of contract; (b) Date contract was received; (c) Nature of Contract; (d) Site
- Signature of Applicant / Date
- FOR OFFICIAL USE: certification statement ("I, ___, examined the records of this self-employed person, and I am satisfied/not satisfied...") / Inspector signature / Date

Side (b):
- Declaration by Chief Inspector/Office Manager (free-text block) / Signature / Date
- TO BE COMPLETED BY CASHIER: Amount Paid; Receipt Number; Cashier's Signature; Date Paid Stamp
- List of required documents: (1) National Identification Card, (2) Social Security Card, (3) TIN Certificate, (4) Business Registration

### F-3 — C100F83 R1 — Compliance Certificate Acknowledgement Slip {D3 Appendix III}
- Application #
- Date of Application
- Registration # or NI#
- Contact #
- Applicant Status (tick): Self-employed / Employer / Other
- Collection Date & Time
- Signature of Compliance Clerk
- Instructional note: "Please walk with identification when uplifting compliance certificate."

### F-4 — C100F88 R0 — Temporary Compliance Certificate (specimen) {D3 Appendix IV}
- Date of Issue
- Certifies that [Name], Trading as [Trade Name], is registered with NIS as a(n) Employer/Self-Employed Person/Insured Person (select one)
- Effective-from date
- Registration Number allotted
- Statement: "His/her status of Compliance is currently being ascertained."
- Issued pursuant to [reference] and valid for Three (3) Months
- Signature block: Office Manager/Local Office Supervisor/Chief Inspector
- Stamp/Seal

### F-5 — C100F2 INSP R0 — Inspector's Report / Daily Record of Visit {D3 Appendix V}
- District No.
- Date
- Ref. No.
- Name of Persons/Place Visited
- Address
- Purpose of Visit (categories): Compliance Check / Claim Query / Statement / Wages Report / N.I.S. Centre / Misc.
- Remarks
- Inspector (signature line)

### F-6 — C100F87 R0 — Standard Compliance Certificate (specimen) {D3 Appendix VI}
- Date of Issue
- Certifies that [Name], Trading as [Trade Name], is registered with NIS as a(n) Employer/Self-Employed Person/Insured Person (select one)
- Effective-from date
- Registration Number allotted
- Statement: "He/she has a credible Compliance History with the Scheme, and has fulfilled her/his Legal obligations in full up to [date]."
- Issued pursuant to [reference] and valid for One (1) Year
- Signature block: Area Manager/A.G.M Operations
- Stamp/Seal

### F-7 — C100F78 R0 — Disapproval of Compliance Certificate (letter) {D3 Appendix VII}
- Our Ref (Reg.#/N.I.#)
- Date
- Addressee name and address
- Body: "your application dated [date] for the issue of a Compliance Certificate has been denied as a result of the following indicated reason/s" — checklist (a) through (i), see BR-31
- Closing statement re: offences under National Insurance Regulations / liability to prosecution
- Signature: General Manager

### F-8 — C100F89 R0 — Trusted Traders Compliance Certificate (specimen) {D3 Appendix VIII}
- Date of Issue
- Certifies that [Company Name] is registered with NIS as an Employer
- Effective-from date
- Registration Number allotted
- Statement: "The Company has a credible compliance history with the Scheme and has fulfilled its legal obligations in full up to [date]."
- Issued pursuant to [reference] and valid for three (3) Years
- Signature block: Area Manager/A.G.M Operations
- Stamp/Seal

### F-9 — Non-Liability Certification Letter (generic template; no control number found) {D8–D21}
Common structure across all 14 templates (fields vary by case type — see BR-37 through BR-46 for
the specific ground/finding stated in the body of each variant):
- Case reference number (`GLO/L/YY/MM/NNNN` format; one template, D18/D20, additionally carries an
  internal prefix `OPS: 2/1/43`)
- Date of issue
- Addressee: "TO WHOM IT MAY CONCERN"
- Body paragraph(s) stating the subject's name, trading/employer name, address, registration/
  Social Security Number (where applicable), and the specific non-liability finding
- Closing: "For your information and guidance." / "All for your information and guidance."
- Signature block: "Yours faithfully, NATIONAL INSURANCE – GEORGETOWN" (or "– GUYANA") / CHIEF INSPECTOR
- Validity note: "N.B.: Valid for three (3) months from [date] to [date]."

No document control/revision-number field (equivalent to the `C100F##` codes on every other form
in this capability) appears anywhere on any of the 14 templates — logged as a gap below.

## Edges

- A-1 (Employer) --submits--> F-1 (C100F72 R1) {D1}
- A-2 (Self-Employed Person) --submits--> F-2 (C100F72A R1) {D2}
- F-1, F-2 --intake_by--> A-3 (Compliance Processing Unit Clerk) {D3, p.4}
- A-1, A-2 --pays--> A-4 (Cashier) {D3, p.5}
- A-3 --notifies--> A-5 (Senior Inspector / Inspector) {D3, p.5}
- A-5 --investigates--> A-1, A-2 (site/records check) {D3, p.10}
- A-5 --completes--> F-5 (C100F2 INSP R0) {D3, p.10}
- A-6 (Chief Inspector/Office Manager) --verifies/recommends--> F-1, F-2 applications {D3, p.5, p.10}
- A-7 (Head Office Manager/Area Manager) --approves--> F-6 (C100F87 R0, Standard) {D3, p.10}
- A-7 --disapproves--> F-7 (C100F78 R0, Disapproval) {D3, p.11}
- A-6, A-12 --signs/stamps--> F-4 (C100F88 R0, Temporary) {D3, p.4-5}
- A-10 (General Manager), A-7 --signs--> F-8 (C100F89 R0, Trusted Traders) {D3, p.12}
- A-10 --signs--> F-7 (Disapproval letter) {D3, p.22}
- P-1 (Issuance of Compliance Certificate) --produces--> F-4, F-6, F-8, F-7 {D3}
- P-1 --uses--> S-1 (NIMS), DE-1, DE-2, DE-3 {D3}
- P-1 --governed_by--> R-1 (Cap. 36:01) {D3, p.8, p.10}
- F-7 --cites--> R-2 (National Insurance Regulations) {D3, p.22}
- F-6 (Standard Certificate) --copy_sent_to--> A-13 (National Procurement and Tender Board Administration), where issued for government tendering {D3, p.11}
- A-14 (National Insurance Board) --sanctions--> indebtedness Agreement referenced on F-1/F-7 {D1; D3 BR-31(f)}
- BR-4 through BR-13 --govern--> F-4 (Temporary Certificate) {D3, p.4-6}
- BR-14 through BR-26 --govern--> F-6 (Standard Certificate) {D3, p.7-11}
- BR-31, BR-32 --govern--> F-7 (Disapproval letter) {D3, p.21-22}
- BR-33 through BR-35 --govern--> F-8 (Trusted Traders Certificate) {D3, p.12}
- P-2 (Non-Liability Determination, inferred) --produces--> F-9 (Non-Liability Letter) {D8–D21}
- A-15 (Chief Inspector) --signs--> F-9 {D8–D21}
- BR-37 through BR-46 --instance_of--> F-9 {D8–D21}
- BR-36, BR-47, BR-48 --apply_to_all_instances_of--> F-9 {D8–D21}

## GAP flag on D4-D7 unreadable scans

D4, D5, D6, D7 are logged in `02_gap_ledger.md` rather than guessed. Nothing about their specific
Employer-vs-Self-Employed field differences (if any beyond the generic C100F78 R0 / C100F88 R0
specimens already captured from D3) has been asserted here.

```json
{
  "capability": "compliance",
  "nodes": [
    {"id": "S-1", "type": "System", "code": "NIMS", "name": "National Insurance Management System", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.4"}, {"file": "D3", "locator": "p.10"}]},
    {"id": "R-1", "type": "Regulation", "code": "Cap. 36:01", "name": "National Insurance and Social Security Act, Chapter 36:01", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.8"}, {"file": "D3", "locator": "p.10"}]},
    {"id": "R-2", "type": "Regulation", "code": null, "name": "National Insurance Regulations (offence/prosecution basis)", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.22, Appendix VII"}]},
    {"id": "A-1", "type": "Actor", "code": null, "name": "Employer (Applicant)", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "PARTICULARS OF EMPLOYER"}]},
    {"id": "A-2", "type": "Actor", "code": null, "name": "Self-Employed Person (Applicant)", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "Name of Applicant"}]},
    {"id": "A-3", "type": "Actor", "code": null, "name": "Compliance Processing Unit Clerk", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.4"}]},
    {"id": "A-4", "type": "Actor", "code": null, "name": "Cashier", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.5"}]},
    {"id": "A-5", "type": "Actor", "code": null, "name": "Senior Inspector / Inspector", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.5"}]},
    {"id": "A-6", "type": "Actor", "code": null, "name": "Chief Inspector / Office Manager / Local Office Supervisor", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.5"}]},
    {"id": "A-7", "type": "Actor", "code": null, "name": "Head Office Manager / Area Manager", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.10"}]},
    {"id": "A-8", "type": "Actor", "code": null, "name": "Assistant General Manager – Operations", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.4"}]},
    {"id": "A-9", "type": "Actor", "code": null, "name": "Chief Management Auditor", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.4"}]},
    {"id": "A-10", "type": "Actor", "code": null, "name": "General Manager", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "signature block"}, {"file": "D3", "locator": "p.22"}]},
    {"id": "A-11", "type": "Actor", "code": null, "name": "District Inspector", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.10"}]},
    {"id": "A-12", "type": "Actor", "code": null, "name": "Office Supervisor (Lethem)", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.10"}]},
    {"id": "A-13", "type": "Actor", "code": null, "name": "National Procurement and Tender Board Administration", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.11"}]},
    {"id": "A-14", "type": "Actor", "code": null, "name": "National Insurance Board", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "FOR OFFICIAL USE"}]},
    {"id": "A-15", "type": "Actor", "code": null, "name": "Chief Inspector (Non-Liability letter signatory)", "mode": "as-is", "attested": true, "citations": [{"file": "D8-D21", "locator": "signature block"}]},
    {"id": "F-1", "type": "Form", "code": "C100F72 R1", "name": "Application for Compliance Certificate (Employers)", "mode": "as-is", "attested": true, "citations": [{"file": "D1", "locator": "full form"}, {"file": "D3", "locator": "Appendix I, p.13-14"}]},
    {"id": "F-2", "type": "Form", "code": "C100F72A R1", "name": "Application for Compliance Certificate (Self-Employed Persons)", "mode": "as-is", "attested": true, "citations": [{"file": "D2", "locator": "full form"}, {"file": "D3", "locator": "Appendix II, p.15-16"}]},
    {"id": "F-3", "type": "Form", "code": "C100F83 R1", "name": "Compliance Certificate Acknowledgement Slip", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "Appendix III, p.17"}]},
    {"id": "F-4", "type": "Form", "code": "C100F88 R0", "name": "Temporary Compliance Certificate", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "Appendix IV, p.18"}]},
    {"id": "F-5", "type": "Form", "code": "C100F2 INSP R0", "name": "Inspector's Report — Daily Record of Visit", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "Appendix V, p.19"}]},
    {"id": "F-6", "type": "Form", "code": "C100F87 R0", "name": "Standard Compliance Certificate", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "Appendix VI, p.20"}]},
    {"id": "F-7", "type": "Form", "code": "C100F78 R0", "name": "Disapproval of Compliance Certificate", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "Appendix VII, p.21-22"}]},
    {"id": "F-8", "type": "Form", "code": "C100F89 R0", "name": "Trusted Traders Compliance Certificate", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "Appendix VIII, p.23"}]},
    {"id": "F-9", "type": "Form", "code": null, "name": "Non-Liability Certification Letter", "mode": "as-is", "attested": true, "citations": [{"file": "D8-D21", "locator": "full letters"}]},
    {"id": "P-1", "type": "Process", "code": "C100", "name": "Issuance of Compliance Certificate", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.1-23"}]},
    {"id": "P-2", "type": "Process", "code": null, "name": "Non-Liability Determination and Letter Issuance", "mode": "as-is", "attested": false, "citations": [{"file": "D8-D21", "locator": "inferred from output letters; no SOP source found"}]},
    {"id": "DE-1", "type": "DataEntity", "code": null, "name": "NIMS compliance screen", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.4"}]},
    {"id": "DE-2", "type": "DataEntity", "code": null, "name": "Compliance Certificate Dispatch Ledger", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.6, p.11"}]},
    {"id": "DE-3", "type": "DataEntity", "code": null, "name": "Ledger for visits to Temporary-Certificate holders", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.6"}]},
    {"id": "BR-1", "type": "BusinessRule", "name": "Three certificate categories: Temporary, Standard, Trusted Traders", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.2"}]},
    {"id": "BR-4", "type": "BusinessRule", "name": "Temporary Certificate qualifying condition", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.4"}]},
    {"id": "BR-5", "type": "BusinessRule", "name": "Temporary Certificate cost $1,000, valid 3 months", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.4"}]},
    {"id": "BR-8", "type": "BusinessRule", "name": "Temporary Certificate 11-step procedure", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.4-5"}]},
    {"id": "BR-12", "type": "BusinessRule", "name": "Indebtedness during Temporary validity blocks Standard Certificate", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.6"}]},
    {"id": "BR-14", "type": "BusinessRule", "name": "Standard Certificate qualifying condition", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.7"}]},
    {"id": "BR-15", "type": "BusinessRule", "name": "Standard Certificate cost $2,500, valid 1 year", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.7"}]},
    {"id": "BR-16", "type": "BusinessRule", "name": "Standard Certificate Employer eligibility (9 conditions)", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.7-8"}]},
    {"id": "BR-17", "type": "BusinessRule", "name": "Standard Certificate Self-Employed eligibility (4 conditions)", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.8-9"}]},
    {"id": "BR-20", "type": "BusinessRule", "name": "Standard Certificate investigation assignment", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.10"}]},
    {"id": "BR-25", "type": "BusinessRule", "name": "Government-tender copy routed to Tender Board", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.11"}]},
    {"id": "BR-31", "type": "BusinessRule", "name": "Disapproval grounds (a)-(i)", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "Appendix VII, p.21-22"}]},
    {"id": "BR-32", "type": "BusinessRule", "name": "Disapproval cites Regulations offence/prosecution basis", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.22"}]},
    {"id": "BR-33", "type": "BusinessRule", "name": "Trusted Traders qualifying condition (≥5 years Contributor)", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.12"}]},
    {"id": "BR-34", "type": "BusinessRule", "name": "Trusted Traders cost $10,000, valid 3 years", "mode": "as-is", "attested": true, "citations": [{"file": "D3", "locator": "p.12"}]},
    {"id": "BR-36", "type": "BusinessRule", "name": "Non-Liability Letter valid 3 months from issue", "mode": "as-is", "attested": true, "citations": [{"file": "D8-D21", "locator": "validity clause"}]},
    {"id": "BR-37", "type": "BusinessRule", "name": "Non-liability — out-of-jurisdiction employer (oil & gas)", "mode": "as-is", "attested": true, "citations": [{"file": "D8", "locator": "full letter"}]},
    {"id": "BR-38", "type": "BusinessRule", "name": "Non-liability — 183-day rule (oil & gas)", "mode": "as-is", "attested": true, "citations": [{"file": "D9", "locator": "full letter"}]},
    {"id": "BR-39", "type": "BusinessRule", "name": "Non-liability — CARICOM Reciprocal Agreement (≤2 years)", "mode": "as-is", "attested": true, "citations": [{"file": "D10", "locator": "full letter"}, {"file": "D11", "locator": "full letter"}]},
    {"id": "BR-40", "type": "BusinessRule", "name": "Non-liability — inactive employer/self-employed (evidenced period)", "mode": "as-is", "attested": true, "citations": [{"file": "D13", "locator": "full letter"}, {"file": "D17", "locator": "full letter"}]},
    {"id": "BR-41", "type": "BusinessRule", "name": "Registration-in-process notice", "mode": "as-is", "attested": true, "citations": [{"file": "D14", "locator": "full letter"}]},
    {"id": "BR-42", "type": "BusinessRule", "name": "Non-liability — obligations met via named employer (tender/permit)", "mode": "as-is", "attested": true, "citations": [{"file": "D15", "locator": "full letter"}, {"file": "D19", "locator": "full letter"}]},
    {"id": "BR-43", "type": "BusinessRule", "name": "Non-liability — over 60, registered", "mode": "as-is", "attested": true, "citations": [{"file": "D16", "locator": "full letter"}]},
    {"id": "BR-44", "type": "BusinessRule", "name": "Non-liability — over 60, not registered", "mode": "as-is", "attested": true, "citations": [{"file": "D18", "locator": "full letter"}]},
    {"id": "BR-45", "type": "BusinessRule", "name": "Non-liability — self-reported unemployed", "mode": "as-is", "attested": true, "citations": [{"file": "D20", "locator": "full letter"}]},
    {"id": "BR-46", "type": "BusinessRule", "name": "Non-liability — unpaid volunteer", "mode": "as-is", "attested": true, "citations": [{"file": "D21", "locator": "full letter"}]},
    {"id": "BR-47", "type": "BusinessRule", "name": "Case reference numbering pattern GLO/L/YY/MM/NNNN", "mode": "as-is", "attested": true, "citations": [{"file": "D8-D21", "locator": "letter headers"}]}
  ],
  "edges": [
    {"from": "A-1", "to": "F-1", "type": "submits", "citations": [{"file": "D1"}]},
    {"from": "A-2", "to": "F-2", "type": "submits", "citations": [{"file": "D2"}]},
    {"from": "F-1", "to": "A-3", "type": "intake_by", "citations": [{"file": "D3", "locator": "p.4"}]},
    {"from": "F-2", "to": "A-3", "type": "intake_by", "citations": [{"file": "D3", "locator": "p.4"}]},
    {"from": "A-3", "to": "A-5", "type": "notifies", "citations": [{"file": "D3", "locator": "p.5"}]},
    {"from": "A-5", "to": "F-5", "type": "completes", "citations": [{"file": "D3", "locator": "p.10"}]},
    {"from": "A-6", "to": "F-1", "type": "verifies_recommends", "citations": [{"file": "D3", "locator": "p.5, p.10"}]},
    {"from": "A-7", "to": "F-6", "type": "approves", "citations": [{"file": "D3", "locator": "p.10"}]},
    {"from": "A-7", "to": "F-7", "type": "disapproves_issues", "citations": [{"file": "D3", "locator": "p.11"}]},
    {"from": "A-10", "to": "F-7", "type": "signs", "citations": [{"file": "D3", "locator": "p.22"}]},
    {"from": "A-10", "to": "F-8", "type": "signs", "citations": [{"file": "D3", "locator": "p.12"}]},
    {"from": "P-1", "to": "F-4", "type": "produces", "citations": [{"file": "D3"}]},
    {"from": "P-1", "to": "F-6", "type": "produces", "citations": [{"file": "D3"}]},
    {"from": "P-1", "to": "F-8", "type": "produces", "citations": [{"file": "D3"}]},
    {"from": "P-1", "to": "F-7", "type": "produces", "citations": [{"file": "D3"}]},
    {"from": "P-1", "to": "S-1", "type": "uses", "citations": [{"file": "D3", "locator": "p.4"}]},
    {"from": "P-1", "to": "R-1", "type": "governed_by", "citations": [{"file": "D3", "locator": "p.8, p.10"}]},
    {"from": "F-7", "to": "R-2", "type": "cites", "citations": [{"file": "D3", "locator": "p.22"}]},
    {"from": "F-6", "to": "A-13", "type": "copy_sent_to", "citations": [{"file": "D3", "locator": "p.11"}]},
    {"from": "P-2", "to": "F-9", "type": "produces", "citations": [{"file": "D8-D21"}]},
    {"from": "A-15", "to": "F-9", "type": "signs", "citations": [{"file": "D8-D21"}]},
    {"from": "BR-37", "to": "F-9", "type": "instance_of", "citations": [{"file": "D8"}]},
    {"from": "BR-38", "to": "F-9", "type": "instance_of", "citations": [{"file": "D9"}]},
    {"from": "BR-39", "to": "F-9", "type": "instance_of", "citations": [{"file": "D10", "locator": null}, {"file": "D11"}]},
    {"from": "BR-40", "to": "F-9", "type": "instance_of", "citations": [{"file": "D13"}, {"file": "D17"}]},
    {"from": "BR-41", "to": "F-9", "type": "instance_of", "citations": [{"file": "D14"}]},
    {"from": "BR-42", "to": "F-9", "type": "instance_of", "citations": [{"file": "D15"}, {"file": "D19"}]},
    {"from": "BR-43", "to": "F-9", "type": "instance_of", "citations": [{"file": "D16"}]},
    {"from": "BR-44", "to": "F-9", "type": "instance_of", "citations": [{"file": "D18"}]},
    {"from": "BR-45", "to": "F-9", "type": "instance_of", "citations": [{"file": "D20"}]},
    {"from": "BR-46", "to": "F-9", "type": "instance_of", "citations": [{"file": "D21"}]}
  ]
}
```

## GATE — AWAITING HUMAN REVIEW

**Inferred items requiring sign-off:**
- **P-2 (Non-Liability Determination and Letter Issuance)** is tagged `attested: false` — the letter
  *outputs* (F-9, D8–D21) are attested, but no source document describes the internal decision
  workflow (who investigates, who approves, what evidence is required) that produces them, unlike
  the fully-documented C100 procedure (P-1) for compliance certificates. Recommend either sourcing
  an equivalent SOP or accepting P-2 as a documented gap.
- **D12 (Student.docx)** is flagged as a likely mislabeled or misunderstood template — its content
  reads as an employment-status confirmation, not a non-liability exemption, unlike its 13 sibling
  templates in the same folder. Recommend SME confirmation before the Auditor certifies BR-44-style
  facts drawn from it.

**Gaps requiring closure (see `02_gap_ledger.md` for full detail):**
- D4, D5, D6, D7 — four scanned-image PDFs (Disapproval-Employer, Disapproval-Self-Employed,
  Temporary-Employer, Temporary-Self-Employed) could not be OCR'd in this environment (no
  downloadable binary access via the available MCP tools) and are logged as gaps, not guessed.
- No document control/revision number was found on any of the 14 Non-Liability Letter templates
  (F-9), unlike every other form in this capability (all keyed `C100F##`) — logged as a gap.
- The cross-capability touchpoint between compliance's Disapproval grounds (indebtedness,
  Board-sanctioned agreements) and the `debt-management` capability's own sources is noted but not
  resolved here — flagged for the Weaver.

**Summary:** Extracted from 21 as-is source files (7 direct PDF/form documents under `Discovery/
Compliance/`, plus 14 Non-Liability Letter templates under its `Non-Liability Templates/`
subfolder) tagged `capability: compliance` in the approved source registry. Produced 80 nodes
(1 System, 2 Regulations, 15 Actors, 9 Forms, 2 Processes, 3 DataEntities, 48 BusinessRules — the
JSON block carries a representative subset of the BusinessRule nodes for size; the full 48 are
listed in the markdown table above) and roughly 30 edges (the JSON block carries a representative
subset). 4 of the 21 source files (the
Employer/Self-Employed variants of the Disapproval and Temporary-Certificate letters) are scanned
images that could not be read or OCR'd in this environment and are logged to the gap ledger rather
than guessed. One template (Student.docx) is flagged as a probable filing/labeling anomaly. No
BRD/Blue Prints/BMAD-output content was opened. Do not run the Auditor until a human has reviewed
this gate.
