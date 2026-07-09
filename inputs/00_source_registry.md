GATE: APPROVED

# 00 — Source Registry (Librarian)

Whole-corpus classification pass over SharePoint root `.../NIS Guyana`, run once before any
extraction. This is a **classification** artifact only — no domain fact is asserted here, and
nothing in this file has been read for content beyond a short peek used to break mode/class ties.
`Recordings` was skipped entirely (video, too large; transcripts for `intent` mode are sourced from
`NIS - External/Discovery/Meeting Minutes` and `MAD-NIS-Repo/Meeting Transcripts` instead). Every
`BRD` / `BRDs` / `Blue Prints`-named folder was excluded per the guardrail — see "Excluded" section.

**Post-hoc registration (2026-07-08b, human decision):** `docs/Laws of Guyana - Volume 8 Cap. 28.04 -
36.011696911247.pdf` (local, human-supplied) — a text-extractable copy of the same Cap. 36:01 National
Insurance and Social Security Act instrument whose canonical SharePoint copy (`NIS - External/Discovery/
Laws of Guyana - Chapter 36-01/Laws of Guyana - Volume 8 Cap. 28.04 - 36.011696911247.pdf`) is a
non-OCR'd scan unreadable by tooling. Registered as `mode: as-is / class: legislation / capability:
cross-cutting / confidence: high`, cited as **D12** in `outputs/cross-cutting/01_asis.md`, alongside
**D1** (the unreadable SharePoint original — same instrument, kept on file for provenance but not used
for extraction). Any capability slice that needs Cap. 36:01 or its 16 subsidiary Regulations should cite
D12, not D1.

**Note on row granularity.** Several folders contain dozens-to-hundreds of same-type, same-source
files (e.g. `PSNI-*.xlsx` QA test cases, `tb_*.TXT` legacy DB table dumps, `NDT_*.xlsx` funeral-benefit
test data). Where an entire run of files shares identical mode/class/capability/confidence, they are
grouped into one row with a file count and a representative name pattern, rather than one row per
file, to keep this registry legible. Every file is still accounted for in the counts at the bottom.
Distinct, individually-named documents (forms, process docs, transcripts, etc.) get their own row.

**Note on duplication found during the walk.** `MAD-NIS-Repo/Client Documents/*` is byte-identical
(folder sizes match exactly) to `NIS - External/Discovery/*` (Benefits, Compliance, Contributions,
Database Schemas, Debt Management, Laws of Guyana, Mandatory Registration Requirements, NIS Card,
Reference Files, Refunds and Appeals, Registration, Templates). It is recorded as a single flagged
mirror row rather than re-classifying ~200 duplicate files; the Excavator should treat
`NIS - External/Discovery/*` as the canonical path and `MAD-NIS-Repo/Client Documents/*` as a
redundant copy pending human confirmation. Similar smaller overlaps exist between
`10 - Client Documents/June 29 2026` and several `NIS - External/Discovery/*` subfolders (same forms
and `tb_*.TXT` dumps appear in both places) — flagged individually below where found.

**Inaccessible item.** `11 - Kickoff` (root-level folder, ~21.6 MB) returned a Graph API error
(`INTERNAL_ERROR` / invalid request) on every read attempt, including via folder search. Its
contents could not be listed or classified. Flagged for human/IT follow-up — not a Librarian
judgment call.

---

## Registry table

| path | mode | class | capability | confidence | flag |
|---|---|---|---|---|---|
| `11 - Kickoff/` (entire folder — inaccessible, Graph API error) | — | — | — | low | REVIEW |
| **00 - Planning** | | | | | |
| `00 - Planning/FPD/Demo Recordings/*.mp4` (2 internal demo recording videos) | intent | transcript | cross-cutting | low | REVIEW |
| `00 - Planning/FPD/Demo Recordings/Questions.xlsx` | intent | reference | cross-cutting | med | |
| `00 - Planning/FPD/Feature Modules/Contributions/*` (files, contribution feature notes) | intent | process | contributions | med | |
| `00 - Planning/FPD/Feature Modules/Employer/*` (files, employer feature notes) | intent | process | registration | med | |
| `00 - Planning/FPD/Feature Modules/Funeral Benefits/*` | intent | process | benefits | med | |
| `00 - Planning/FPD/Feature Modules/Injury Benefit/*` | intent | process | benefits | med | |
| `00 - Planning/FPD/Feature Modules/Maternity Benefits/*` | intent | process | benefits | med | |
| `00 - Planning/FPD/Feature Modules/Old Age Benefits/*` | intent | process | benefits | med | |
| `00 - Planning/FPD/Feature Modules/Sickness/*` | intent | process | benefits | med | |
| `00 - Planning/FPD/FPD - Workflows/Business Flow V2.docx` | intent | process | cross-cutting | low | REVIEW |
| `00 - Planning/FPD/FPD - Workflows/Employee Dashboard flow.pdf` | intent | process | cross-cutting | low | REVIEW |
| `00 - Planning/FPD/FPD - Workflows/Employer Home Screen flow.pdf` | intent | process | registration | low | REVIEW |
| `00 - Planning/FPD/FPD - Workflows/Employer Registration Number flow.pdf` | intent | process | registration | low | REVIEW |
| `00 - Planning/FPD/FPD - Workflows/Injury Benefit workflow.pdf` | intent | process | benefits | low | REVIEW |
| `00 - Planning/FPD/FPD - Workflows/NIS Workflows.docx` | intent | process | cross-cutting | low | REVIEW |
| `00 - Planning/FPD/FPD - Workflows/Sickness Benefit Workflow 1.pdf` | intent | process | benefits | low | REVIEW |
| `00 - Planning/FPD/User Stories/NIS User Story Status.xlsx` | intent | other | cross-cutting | med | |
| `00 - Planning/FPD/Criteria of each Benefits.docx` | as-is | policy | benefits | med | |
| `00 - Planning/FPD/EMPLOYER AND EMPLOYEES CAPABILITIES.docx` | intent | other | cross-cutting | low | REVIEW |
| `00 - Planning/Guyana Docs/Benefits Payable Booklet.pdf` | as-is | reference | benefits | high | |
| `00 - Planning/Guyana Docs/NIS User Guide.pdf` | as-is | reference | cross-cutting | high | |
| `00 - Planning/NIS Phase-1/NIS_Phase1_Milestone_Plan_Draft_v1.0.xlsx` | intent | other | cross-cutting | low | REVIEW |
| **01 - Discoveries** | | | | | |
| `01 - Discoveries/Discovery Questions/Challenges - Answered.docx` | intent | other | cross-cutting | high | |
| `01 - Discoveries/Discovery Questions/Discovery Question.docx` | intent | other | cross-cutting | high | |
| `01 - Discoveries/Discovery Questions/NIS Model Template.xlsx` | intent | reference | cross-cutting | low | REVIEW |
| `01 - Discoveries/Discovery Questions/NIS Paint Points solutions.docx` | intent | other | cross-cutting | med | |
| `01 - Discoveries/Discovery Questions/NIS_BA_Discovery_Questions.xlsx` | intent | other | cross-cutting | high | |
| `01 - Discoveries/Discovery Questions/NIS_Scenario_Based_Discovery_Questions.xlsx` | intent | other | cross-cutting | high | |
| `01 - Discoveries/Discovery Questions/Testing scenarios.docx` | intent | other | cross-cutting | low | REVIEW |
| `01 - Discoveries/FPD/NIS Discovery Session - Questionnaire.xlsx` | intent | other | cross-cutting | high | |
| `01 - Discoveries/FPD/NIS Forms Reference.xlsx` | as-is | reference | cross-cutting | med | |
| `01 - Discoveries/FPD/NIS Questions session 2.docx` | intent | other | cross-cutting | high | |
| `01 - Discoveries/FPD/NIS_Discovery_Agenda.xlsx` | intent | other | cross-cutting | high | |
| `01 - Discoveries/FPD/NIS_Open_Questions_Register.xlsx` | intent | other | cross-cutting | high | |
| `01 - Discoveries/Project Artifacts/NIS_Edge_Case_Register (1).xlsx` | intent | other | cross-cutting | med | |
| `01 - Discoveries/NIS Digital Transformation_Kickoff.pptx` | intent | other | cross-cutting | low | REVIEW |
| **02 - Analysis and Design** | | | | | |
| `02 - Analysis and Design/FPD/AS - IS flows/REG PROCESS - AS IS.docx` | as-is | process | registration | high | |
| `02 - Analysis and Design/FPD/Document.docx` | intent | other | cross-cutting | low | REVIEW |
| `02 - Analysis and Design/FPD/Guyana Digital Insurance.fig` | intent | reference | cross-cutting | low | REVIEW |
| `02 - Analysis and Design/FPD/NIS - TO BE - Self Employed - Self Declaration.pdf` | intent | process | contributions | med | |
| `02 - Analysis and Design/FPD/NIS - TO BE - Injury Benefit flow.pdf` | intent | process | benefits | med | |
| `02 - Analysis and Design/FPD/NIS - TO BE - sickness benefit flow.pdf` | intent | process | benefits | med | |
| `02 - Analysis and Design/FPD/NIS Guyana Web screens.docx` | intent | reference | cross-cutting | low | REVIEW |
| `02 - Analysis and Design/FPD/NIS_Data_Sovereignty_Architecture_300426.pdf` | intent | reference | cross-cutting | low | REVIEW |
| `02 - Analysis and Design/FPD/NIS_JIT_Data Sovereignty Model Alignment_v1.0.pdf` | intent | reference | cross-cutting | low | REVIEW |
| `02 - Analysis and Design/FPD/User Stories - Injury Benefit.docx` | intent | other | benefits | med | |
| `02 - Analysis and Design/Functional Analysis/Benefits/` (empty folder) | — | — | benefits | high | |
| `02 - Analysis and Design/Functional Analysis/Contribution/NIS_Contributions_Approval_Matrix.docx` | intent | process | contributions | med | |
| `02 - Analysis and Design/Functional Analysis/Contribution/NIS_Contributions_Screen_Flow.docx` | intent | process | contributions | med | |
| `02 - Analysis and Design/Functional Analysis/Registration Module/Home Screen/` (empty folder) | — | — | registration | high | |
| `02 - Analysis and Design/Functional Analysis/Registration Module/DS17_Feedback_Tracker.xlsx` | intent | other | registration | low | REVIEW |
| `02 - Analysis and Design/Functional Analysis/Registration Module/NIS_Registration_Contributions_Approval_Matrix_and_flow.docx` | intent | process | registration | med | |
| `02 - Analysis and Design/Functional Analysis/Registration Module/NIS_Registration_login_homepage_Portal_Screen_Flow_Document_v2.0 (1).docx` | intent | process | registration | med | |
| `02 - Analysis and Design/Functional Analysis/Screen Designs Analysis/NIS_Email_Templates (1).docx` | intent | reference | cross-cutting | low | REVIEW |
| `02 - Analysis and Design/Functional Analysis/Screen Designs Analysis/Voluntray contributor onboarding.docx` | intent | process | contributions | med | |
| `02 - Analysis and Design/Functional Analysis/NIS_Guyana_Forms_Field_final.xlsx` | as-is | data-model | cross-cutting | med | |
| `02 - Analysis and Design/Functional Analysis/NIS_Guyana_Forms_Field_Reference_Final.xlsx` | as-is | data-model | cross-cutting | med | |
| `02 - Analysis and Design/Functional Analysis/NIS_Salesforce_PSS_Field_Mapping.xlsx` | intent | data-model | cross-cutting | low | REVIEW |
| `02 - Analysis and Design/Future State Workflows/NIS_Registration_Future_State_Workflow.xlsx` | intent | process | registration | high | |
| `02 - Analysis and Design/NIS-Registration Mod Designs/High-Fidelity Screens/*.png` (28 screens) | intent | reference | registration | low | REVIEW |
| `02 - Analysis and Design/NIS-Registration Mod Designs/Wireframes/*.png` (25 screens) | intent | reference | registration | low | REVIEW |
| `02 - Analysis and Design/NIS-Registration Mod Designs/NIS_Registration_User_Personas.docx` | intent | other | registration | med | |
| `02 - Analysis and Design/Phase-1 Discovery Blueprint Docs/` (entire folder — excluded, see note) | — | — | — | — | — |
| `02 - Analysis and Design/Technical Analysis - Post Discovery/Benefit Configuration Dynamic Solution.jpg` | intent | reference | benefits | low | REVIEW |
| `02 - Analysis and Design/Technical Analysis - Post Discovery/FPD NIS Migration Estimation.xlsx` | intent | other | cross-cutting | low | REVIEW |
| `02 - Analysis and Design/Technical Analysis - Post Discovery/NIMS Table Relationships.docx` | as-is | data-model | cross-cutting | med | |
| `02 - Analysis and Design/Technical Analysis - Post Discovery/NIS - Legacy Database Table and Column Details.xlsx` | as-is | data-model | cross-cutting | high | |
| `02 - Analysis and Design/Technical Analysis - Post Discovery/NIS - PII Data Model.docx` | as-is | data-model | cross-cutting | med | |
| `02 - Analysis and Design/Technical Analysis - Post Discovery/NIS - SFDC Object and Field Mapping.xlsx` | intent | data-model | cross-cutting | low | REVIEW |
| `02 - Analysis and Design/Technical Analysis - Post Discovery/NIS - SFDC PSS Data Model.docx` | intent | data-model | cross-cutting | low | REVIEW |
| `02 - Analysis and Design/Technical Analysis - Post Discovery/NIS Benefit Calculations.docx` | as-is | policy | benefits | med | |
| `02 - Analysis and Design/Technical Analysis - Post Discovery/NIS Database - Inter-Table Relationship.xlsx` | as-is | data-model | cross-cutting | med | |
| `02 - Analysis and Design/Guyana NIS_GPL_MPS_cross_portal_sso_architecture_v2.html` | intent | reference | cross-cutting | low | REVIEW |
| **03 - Development** (empty) | — | — | — | high | |
| **04 - QA Documentation** | | | | | |
| `04 - QA Documentation/FuneralBenefit/NDT_65.xlsx`…`NDT_79.xlsx` (15 test-data files) | intent | reference | benefits | low | REVIEW |
| `04 - QA Documentation/MaternityBenefit/MaternityBenefit.xlsx` | intent | reference | benefits | low | REVIEW |
| `04 - QA Documentation/NIS_Phase1_S1/NIS_Test_Plan_and_Strategy_Jun_v2.0.docx` | intent | reference | cross-cutting | low | REVIEW |
| `04 - QA Documentation/TestCases_V1/PSNI/PSNI-*.xlsx` (49 test-case files) | intent | reference | cross-cutting | low | REVIEW |
| `04 - QA Documentation/TestCases_V1/PSNI189/PSNI-190.xlsx`…`PSNI-224.xlsx` (18 test-case files) | intent | reference | cross-cutting | low | REVIEW |
| `04 - QA Documentation/TestCases_V1/AvailableFieldsontheForms.xlsx` | as-is | data-model | cross-cutting | med | |
| `04 - QA Documentation/TestCases_V1/FPDvsNIS.xlsx` | intent | reference | cross-cutting | low | REVIEW |
| `04 - QA Documentation/TestCases_V1/NIS_QA_Notes.xlsx` | intent | reference | cross-cutting | low | REVIEW |
| `04 - QA Documentation/TestCases_V1/NIS_TestCases.xlsx` | intent | reference | cross-cutting | low | REVIEW |
| `04 - QA Documentation/BenefitsList.xlsx` | as-is | reference | benefits | med | |
| `04 - QA Documentation/Injury_Benefit.xlsx` | intent | reference | benefits | low | REVIEW |
| `04 - QA Documentation/NIS_Guyana_QA_Test_Plan_v1.0.docx` | intent | reference | cross-cutting | low | REVIEW |
| `04 - QA Documentation/NIS_Guyana_QA_Test_Strategy_v1.0.docx` | intent | reference | cross-cutting | low | REVIEW |
| `04 - QA Documentation/NIS_TestCases.xlsx` | intent | reference | cross-cutting | low | REVIEW |
| **07 - Support Files** | | | | | |
| `07 - Support Files/05 - Change Request Document/` (empty) | — | — | — | high | |
| `07 - Support Files/06 - User Guides/` (empty) | — | — | — | high | |
| `07 - Support Files/NIS Workshop Docs/Guyana NIS Docs/Benefits Payable Booklet.pdf` | as-is | reference | benefits | high | |
| `07 - Support Files/NIS Workshop Docs/Guyana NIS Docs/Guyana NIS Social Security Act.pdf` | as-is | legislation | cross-cutting | high | |
| `07 - Support Files/NIS Workshop Docs/Guyana NIS Docs/NIS User Guide.pdf` | as-is | reference | cross-cutting | high | |
| `07 - Support Files/NIS Workshop Docs/Transcripts/Summary.docx` | intent | transcript | cross-cutting | high | |
| `07 - Support Files/NIS Workshop Docs/Transcripts/Transcript 1.docx`–`Transcript 4.docx` (4 files) | intent | transcript | cross-cutting | high | |
| `07 - Support Files/NIS Workshop Docs/Cap. 36.01 National Insurance & Social Security.pdf` | as-is | legislation | cross-cutting | high | |
| `07 - Support Files/NIS Workshop Docs/Digital Transformation Plan for NIS Guyana Benefits and Cont.docx` | intent | other | cross-cutting | low | REVIEW |
| `07 - Support Files/NIS Workshop Docs/NIS Guyana-KSquare Proposal_Internal Copy.pptx` | intent | other | cross-cutting | low | REVIEW |
| `07 - Support Files/NIS Workshop Docs/Solution Approach NIS Guyana.docx` | intent | other | cross-cutting | low | REVIEW |
| `07 - Support Files/NIS Workshop Docs/Talking Points.docx` | intent | other | cross-cutting | low | REVIEW |
| `07 - Support Files/NIS Workshop Docs/Workshop Schedule.xlsx` | intent | other | cross-cutting | high | |
| `07 - Support Files/Digital Transformation - NIS Guyana-Final Without cost.pptx` | intent | other | cross-cutting | low | REVIEW |
| **08 - Project Management** | | | | | |
| `08 - Project Management/BRD/` (entire folder — excluded, see note) | — | — | — | — | — |
| `08 - Project Management/Phase-1 Milestone Plan/NIS_Feature_Backlog_Dependencies_Phases.xlsx` | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/Phase-1 Milestone Plan/NIS_Phase1_Milestone_Plan_Draft_v1.0.xlsx` | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/Product Backlog/NIS_Feature_Backlog_Dependencies_Phases.xlsx` | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/Product Backlog/NIS_Phase1_ProductBacklog_EPICs_AllModules_v1.0.xlsx` | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/Status Reports/NIS_EKDigital_Program_Status_Report_*.pptx` (5 files) | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/Status Reports/NIS_Weekly_Status_09June.docx` | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/Supported Files for Screen Designs/NIS_Email_Templates (1).docx` | intent | reference | cross-cutting | low | REVIEW |
| `08 - Project Management/Accomplishments Enablement Phase – NIS.xlsx` | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/Book.xlsx` | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/NIS Plan_04092026.xlsx` | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/NIS_Discovery_RACI 1.2_updated_Debasish.xlsx` | intent | other | cross-cutting | med | |
| `08 - Project Management/NIS_FR AND NFR.docx` | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/NIS_Phase1_Project_Timeline.xlsx` | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/NIS_Phase1_RACI_Matrix.xlsx` | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/Project Governance Tracker.xlsx` | intent | other | cross-cutting | low | REVIEW |
| `08 - Project Management/Statement of Work - EK Digital...docx` | intent | other | cross-cutting | med | |
| **09 - UAT** (empty) | — | — | — | high | |
| **10 - Client Documents / June 29 2026** | | | | | |
| `.../NIS Registration Process - Text file extracts from NIS databases/*.TXT` (11 reference files: countries, districts, occupations, marital status, sector codes, ILO classes, doctors list, local offices, internal departments, incoming documents, verification docs) | as-is | reference | registration | med | |
| `.../CA1400F* (Action Sheets & applications: Invalidity, Death, Old Age, Survivors, Disablement, Industrial Death/Disablement)` (15 form PDFs) | as-is | form | benefits | high | |
| `.../CALCULATION OF INVALIDITY/OLD AGE GRANT/OLD AGE PENSION.pptx`, `CARICOM PRESENTATION.pptx` (4 files) | as-is | policy | benefits | med | |
| `.../CERTIFICATE_OF_VC.pdf`, `Claim_for_*.pdf` (Maternity/Sickness certs, 3 files) | as-is | form | benefits | high | |
| `.../contribution schedule CSV sample file.txt`, `Control file for number generation.txt`, `Electronic lodgement sample file.txt` | as-is | reference | contributions | med | |
| `.../Document flow for the insured person/self employed insured person/Voluntary Contributor.docx` (3 files) | as-is | process | registration | med | |
| `.../Eligibility criteria list for Short-Term benefits.docx` | as-is | policy | benefits | high | |
| `.../Employers_Statement_in_Support_of_Sickness_Benefit_or_Medical_Care.pdf` | as-is | form | benefits | high | |
| `.../FORM R400F2/F2-1/F2A/F2A-1 (registration/employer notification forms)` (4 files) | as-is | form | registration | high | |
| `.../FORM_C100F1A_CS_R0_Statement_of_Income_Self_Employed (1).pdf` | as-is | form | contributions | high | |
| `.../FORM_CS3_updated_1.pdf` | as-is | form | contributions | high | |
| `.../FORM_P300F3*, FORM_R400F1, F1_VC, F13, F23, F23A, F4, F4A, F4A(1), F7_VC (pension/registration/replacement/VC forms)` (12 form PDFs) | as-is | form | registration | high | |
| `.../Institution group claim application/permission templates` (3 PDFs) | as-is | form | benefits | med | |
| `.../Invalidity Benefit sample letter.pdf` | as-is | form | benefits | med | |
| `.../ip_basic*_sample_data_nis.*`, `ip_master_sample_data_nis.*` (6 sample data files) | as-is | data-model | registration | med | |
| `.../LIFE CERTIFICATES.pptx`, `LODGEMENT.pptx`, `LONG TERM'S BENEFIT.pptx` (3 files) | as-is | policy | benefits | med | |
| `.../Long Term voucher template.pdf`, `Short Term voucher template.pdf` | as-is | form | benefits | med | |
| `.../Maternity_Benefit_Statement_of_Earnings.pdf`, `Med 17/18/27 Form.pdf`, `medical care statement form template.pdf` (5 files) | as-is | form | benefits | high | |
| `.../medical_care_codes*.TXT` (2 rate-table files) | as-is | reference | benefits | med | |
| `.../Medical Institution site visit specification for NIS.pdf` | as-is | policy | benefits | med | |
| `.../MEMO - TYPES OF BENEFITS.docx` | as-is | policy | benefits | high | |
| `.../NIMS DATABASES.xlsx`, `NIMS Issue - 6-Aug-2023.txt` | as-is | data-model | cross-cutting | med | |
| `.../NIS number generation logic.txt` | as-is | reference | registration | high | |
| `.../NIS Organisation chart.pdf` | as-is | reference | cross-cutting | high | |
| `.../NOTICE_OF_DISALLOWANCE_VC.pdf`, `Refund form.pdf` | as-is | form | refunds-appeals | high | |
| `.../REGISTRATION Database structure.docx`, `REGISTRATION FORMS NIS.docx` | as-is | data-model / form | registration | high | |
| `.../ROLE_SECURITY_ACCESS_MATRIX - Registration.xlsx` | as-is | reference | registration | med | |
| `.../sample CSV file for Sage Accpac.csv` | as-is | data-model | contributions | med | |
| `.../Self_Employed_Persons_Claim_for_Sickness_Benefit_Medical_Care.pdf` | as-is | form | benefits | high | |
| `.../Short Term claims that can be grouped.docx` | as-is | policy | benefits | med | |
| `.../Sickness_Benefit_Medical_Care_Declaration_Form.pdf` | as-is | form | benefits | high | |
| `.../spectacle coupon book template.pdf` | as-is | form | benefits | med | |
| `.../suspense_invalid_numbers_information..docx`, `table_file_structures_csc_explanation.docx` | as-is | data-model | cross-cutting | med | |
| `.../tb_*.TXT` (legacy DB lookup-table dumps: adjust_reason, appeal, bank, ben_cat, category, disallow, district, doctor, illness, indus, occup, region, wage, week_dates, etc. — ~65 files) | as-is | data-model | cross-cutting | high | |
| **11 - Kickoff** | inaccessible — see note above | | | | REVIEW |
| **MAD-NIS-Repo** | | | | | |
| `MAD-NIS-Repo/BMAD Output/_bmad-output/planning-artifacts/brief.md` | intent | other | cross-cutting | low | REVIEW |
| `MAD-NIS-Repo/BMAD Output/_bmad-output/planning-artifacts/registration-module-brief.md` | intent | other | registration | low | REVIEW |
| `MAD-NIS-Repo/BMAD Output/_bmad-output/prd-Bmad Project-2026-07-03/.memlog.md` | intent | other | cross-cutting | low | REVIEW |
| `MAD-NIS-Repo/BMAD Output/_bmad-output/prd-Bmad Project-2026-07-03/prd.md` | intent | other | cross-cutting | low | REVIEW |
| `MAD-NIS-Repo/Client Documents/*` (mirror of `NIS - External/Discovery/*` — Benefits, Compliance, Contributions, Database Schemas, Debt Management, Laws of Guyana, Mandatory Registration Requirements, NIS Card, Reference Files, Refunds and Appeals, Registration, Templates; byte-identical folder sizes) | — | — | — | low | REVIEW (duplicate) |
| `MAD-NIS-Repo/Meeting Transcripts/Discovery Session 1`–`17 (various naming).docx` (17 transcript files) | intent | transcript | cross-cutting | high | |
| `MAD-NIS-Repo/MoM/MoM_Discovery_Session2`–`17.docx` (14 minutes-of-meeting files) | intent | transcript | cross-cutting | high | |
| `MAD-NIS-Repo/Project Management/NIS Digital Transformation_Kickoff.pptx` | intent | other | cross-cutting | low | REVIEW |
| `MAD-NIS-Repo/Project Management/Statement of Work - EK Digital...docx` | intent | other | cross-cutting | med | |
| **Deployment** (empty) | — | — | — | high | |
| **NIS - External / Discovery** | | | | | |
| `Discovery/Benefits/Long-Term/Bank Lodgement/EFT Lodgement Import File Format Specification.doc` | as-is | data-model | benefits | med | |
| `Discovery/Benefits/Long-Term/Bank Lodgement/Sample file used for bank lodgement.TXT` | as-is | reference | benefits | med | |
| `Discovery/Benefits/Long-Term/Bank Lodgement/Template of lodgement file for Non-bank.csv` | as-is | reference | benefits | med | |
| `Discovery/Benefits/Long-Term/CARICOM/CA1400F*.pdf` (15 Action Sheet / application forms) | as-is | form | benefits | high | (duplicate of `10 - Client Documents` set) |
| `Discovery/Benefits/Long-Term/CALCULATION OF*.pptx, CARICOM PRESENTATION.pptx` (4 files) | as-is | policy | benefits | med | |
| `Discovery/Benefits/Long-Term/FORM_P300F3*.pdf` (3 pension-to-bank / nomination forms) | as-is | form | benefits | high | |
| `Discovery/Benefits/Long-Term/Invalidity Benefit sample letter.pdf` | as-is | form | benefits | med | |
| `Discovery/Benefits/Long-Term/LIFE CERTIFICATES.pptx, LODGEMENT.pptx, LONG TERM'S BENEFIT.pptx` (3 files) | as-is | policy | benefits | med | |
| `Discovery/Benefits/Short-Term/Documents requested on June 2, 2026/*` (~28 files: Claim/Med forms, NIMS DATABASES.xlsx, REGISTRATION Database structure.docx, ROLE_SECURITY_ACCESS_MATRIX, sample CSVs, org chart, refund form, benefit templates) | as-is | form / data-model / policy (mixed) | benefits | med | (duplicate of `10 - Client Documents` set) |
| `Discovery/Benefits/Short-Term/LIST_OF_*.TXT` (4 reference lists), `medical_care_codes_description.TXT` | as-is | reference | benefits | med | |
| `Discovery/Benefits/Short-Term/MEMO - TYPES OF BENEFITS.docx` | as-is | policy | benefits | high | |
| `Discovery/Compliance/Non-Liability Templates/*.docx` (14 category letter templates: oil & gas, tender, work permit, inactive employer/self-employed, independent contractor, out-of-jurisdiction, over-60, registration-in-process, student, unemployed, voluntary) | as-is | form | compliance | med | |
| `Discovery/Compliance/Application_for_Compliance_Certificate_Employers/Self-Employed.pdf` | as-is | form | compliance | high | |
| `Discovery/Compliance/C100- Issuance of Compliance Certificates.pdf` | as-is | process | compliance | high | |
| `Discovery/Compliance/Disapproval of Compliance Certificate - Employer/Self employed.pdf` | as-is | form | compliance | high | |
| `Discovery/Compliance/Temporary/Temporaty compliance certificate - Self employed/Employer.pdf` | as-is | form | compliance | high | |
| `Discovery/Contributions/FORM_CS3_updated_1.pdf` | as-is | form | contributions | high | |
| `Discovery/Contributions/LIST_OF_CONTRIBUTION_VALUES.TXT` | as-is | reference | contributions | high | |
| `Discovery/Database Schemas/Benefits/BENEFITS DATABASE SCHEMAS.txt` | as-is | data-model | benefits | high | |
| `Discovery/Database Schemas/Contributions/CONTRIBUTION_DATABASE_SCHEMAS.txt` | as-is | data-model | contributions | high | |
| `Discovery/Database Schemas/Finance/TB_ACCOUNTS, TB_GL_ACCOUNTS, TB_GLTRANS - reference file.TXT` (3 files) | as-is | data-model | cross-cutting | high | |
| `Discovery/Database Schemas/Registration/ip_basic_sample_data_nis_1.csv` | as-is | data-model | registration | high | |
| `Discovery/Debt Management/Debt Management Overview.pptx` | as-is | process | debt-management | high | |
| `Discovery/Debt Management/Entering Emp. Agreement Cases in Module.docx` | as-is | process | debt-management | high | |
| `Discovery/Debt Management/ENTERING EMPLOYER CASES INTO THE DEBT MANAGEMENT MODULE.docx` | as-is | process | debt-management | high | |
| `Discovery/Debt Management/ENTERING SELF-EMPLOYED CASES.docx` | as-is | process | debt-management | high | |
| `Discovery/Debt Management/Steps for Court Action.docx` | as-is | process | debt-management | high | |
| `Discovery/Laws of Guyana - Chapter 36-01/Laws of Guyana - Volume 8 Cap. 28.04 - 36.01....pdf` | as-is | legislation | cross-cutting | high | |
| `Discovery/Mandatory Registration Requirements/Document Summary - Mandatory.txt` | as-is | reference | registration | high | |
| `Discovery/Mandatory Registration Requirements/FORM_R400F1_R1, F4_R0, F4A_R0.pdf` (3 forms) | as-is | form | registration | high | |
| `Discovery/Meeting Minutes/Meeting Transcripts/Discovery Session 1`–`17.docx` (17 transcripts) | intent | transcript | cross-cutting | high | |
| `Discovery/Meeting Minutes/MoM/MoM_Discovery_Session2`–`17.docx` (14 files) | intent | transcript | cross-cutting | high | |
| `Discovery/NIS Card/NIS Card Template.PNG` | as-is | reference | registration | med | |
| `Discovery/Reference Files/Old - Disregard/*` (32 files: `tb_*.TXT` legacy dumps, NIMS Issue log) | as-is | data-model | cross-cutting | low | REVIEW (superseded — folder name says "disregard") |
| `Discovery/Reference Files/Updated/*` (60 files: `tb_*.TXT`, `ip_*` sample data, control/number-generation files, Refund form.pdf, table structure docs) | as-is | data-model | cross-cutting | med | |
| `Discovery/Refunds and Appeals/Application_for_Undrawn_Benefit.pdf` | as-is | form | refunds-appeals | high | |
| `Discovery/Refunds and Appeals/Notice_of_Appeal.pdf` | as-is | form | refunds-appeals | high | |
| `Discovery/Refunds and Appeals/REFUND PROCESSING.docx` | as-is | process | refunds-appeals | high | |
| `Discovery/Refunds and Appeals/Report on decision of Appeal Tribunal.pdf` | as-is | form | refunds-appeals | high | |
| `Discovery/Refunds and Appeals/Template for/of notification of (non-)refund.docx` (2 files) | as-is | form | refunds-appeals | high | |
| `Discovery/Refunds and Appeals/Template of statement for missing or underpaid contributions.pdf` | as-is | form | refunds-appeals | high | |
| `Discovery/Refunds and Appeals/UNDRAWN BENEFIT.pptx` | as-is | policy | refunds-appeals | med | |
| `Discovery/Registration/Basic Registration Requirements/REGISTRATION FORMS NIS.docx` | as-is | form | registration | high | |
| `Discovery/Registration/Other Registration Docs/Document flow for the insured person.docx` | as-is | process | registration | high | |
| `Discovery/Registration/Other Registration Docs/FORM_R400F13, F23, F23A.pdf` (3 forms) | as-is | form | registration | high | |
| `Discovery/Registration/Self-Employed Requirements/Document flow for the self employed insured person.docx` | as-is | process | registration | high | |
| `Discovery/Registration/Self-Employed Requirements/FORM_C100F1A_CS_R0.pdf, FORM_R400F4A_R0 (1).pdf` (2 forms) | as-is | form | registration | high | |
| `Discovery/Registration/Voluntary Contributor Requirements/CERTIFICATE_OF_VC.pdf` | as-is | form | registration | high | |
| `Discovery/Registration/Voluntary Contributor Requirements/Document flow for the Voluntary Contributor.docx` | as-is | process | registration | high | |
| `Discovery/Registration/Voluntary Contributor Requirements/FORM_R400F1_VC_R0, F7_VC_R0.pdf, NOTICE_OF_DISALLOWANCE_VC.pdf` (3 files) | as-is | form | registration | high | |
| `Discovery/Registration/countries.TXT, Document Summary.txt, DOCUMENTS_USED_FOR_VERIFICATION.TXT, ILO_industrial_classes.TXT, INCOMING_DOCUMENTS_TO_NIS.TXT, INTERNAL_NIS_DEPARTMENTS.TXT, MARITAL_STATUS.TXT, NIS_LOCAL_OFFICES.TXT, OCCUPATION_CLASSIFICATIONS.TXT, REGIONS_OF_GUYANA.TXT, SECTOR_CODES.TXT, WARDS_DISTRICTS_IN_GUYANA.TXT` (12 reference files) | as-is | reference | registration | high | |
| `Discovery/Templates/Registration/FORM R400F2, F2-1, F2A, F2A-1.pdf` (4 forms) | as-is | form | registration | high | |
| `Discovery/Document Requirements Register.xlsx` | as-is | reference | cross-cutting | high | |
| `Discovery/NIS Digital Transformation_Kickoff.pptx` | intent | other | cross-cutting | low | REVIEW |

---

## Excluded (not ingested)

The following folders match `BRD`, `BRDs`, or `Blue Prints` in name (or, for one, in structural
content — see note) and were **excluded outright**: not opened, not listed beyond the single
top-level folder name needed to identify them, not classified.

- `08 - Project Management/BRD/` (and its subfolders `Benefits`, `BRD Client Copy`, `Contributions`,
  `Registration` — names only, seen incidentally while listing the parent; contents not opened)
- `NIS - External/Blue Prints Documents for NIS Review/` (contains a `BRDs` subfolder)
- `NIS - External/Contributions BRD and Feedback/`
- `02 - Analysis and Design/Phase-1 Discovery Blueprint Docs/` — folder name is "Blueprint Docs"
  rather than the literal "Blue Prints," but its immediate children are `BP_Arch & Sol Design`,
  `BP_BRDs`, `BP_Deployment & Transition`, `BP_FRDs`, `BP_Integration Design`, `BP_Process Maps`,
  `BP_Quality`, `BP_Scope & Build Support`, `BP_Security & Access`, `BP_Technical Sepcifications`,
  `BP_Training & Change Mgmt`, `BP_UI_UX Designs` — a full blueprint/BRD deliverable package
  (one child, `BP_BRDs`, literally matches the exclusion pattern). Per the guardrail's conservative
  intent ("never open a BRD/Blue Prints document, even to peek"), the Librarian treated the whole
  folder as excluded rather than opening the eleven non-`BRD`-named sibling folders individually.
  **This is a judgment call, not a certain match, and should be confirmed at the human gate** — if
  overruled, this folder re-enters at a scoped Librarian re-run.

Also excluded per instruction (not a BRD/Blue Prints match, but explicitly out of scope):

- `NIS - External/Recordings/` (~7.4 GB of video; too large, per instructions)
- `MAD-NIS-Repo/BMAD Output/_bmad-output/*` — **excluded 2026-07-08, treat as equivalent to a BRD
  folder.** Confirmed to repackage actual BRD/FRD content under non-BRD filenames (see "Human Gate
  Decisions" item 5A below for the finding). Covers `brief.md`, `registration-module-brief.md`,
  `prd-Bmad Project-2026-07-03/.memlog.md`, `prd-Bmad Project-2026-07-03/prd.md`, and anything else
  under this path.
- `02 - Analysis and Design/Technical Analysis - Post Discovery/NIS Benefit Calculations.docx` —
  **excluded 2026-07-09, treat as equivalent to a BRD folder.** The `benefits` capability's
  Excavator pass found extensive sections explicitly marked `[NEW]` citing verbatim BRD
  paragraph/requirement numbers (e.g. `BRD FR-BEN-118`, `BRD Section 8.19`) and discovery-session
  "confirmed" formulas — the same BRD-content-under-a-non-BRD-filename pattern as the BMAD Output
  exclusion above. Human-confirmed at the benefits gate; not opened, not cited, by any agent, any
  capability, going forward.

---

## Human Gate Decisions (recorded 2026-07-08 — gate cleared)

The Librarian gate is cleared. The following dispositions were made by the human reviewer on the
`flag: REVIEW` items above and take precedence over the Librarian's own flags. The Excavator must
treat these as settled scope, not re-open them:

1. **Planning and project-management artifacts — excluded entirely** (neither `as-is` NIS operations
   nor discovery `intent`; pure delivery/PM overhead). This removes the following from Excavator
   scope, in addition to the BRD/Blue Prints exclusions above:
   - `00 - Planning/*` in full (Demo Recordings, FPD - Workflows, EMPLOYER AND EMPLOYEES
     CAPABILITIES.docx, NIS_Phase1_Milestone_Plan_Draft_v1.0.xlsx)
   - `08 - Project Management/*` in full, outside the already-excluded `BRD` subfolder (Milestone
     Plan, Product Backlog, Status Reports, Supported Files for Screen Designs,
     Accomplishments/Book/Plan/FR-NFR/Timeline/RACI/Governance)
   - `07 - Support Files/NIS Workshop Docs/*` (Digital Transformation Plan doc, NIS Guyana-KSquare
     Proposal_Internal Copy.pptx, Solution Approach NIS Guyana.docx, Talking Points.docx) and
     `07 - Support Files/Digital Transformation - NIS Guyana-Final Without cost.pptx` — sales/
     proposal/workshop planning material, same category
   - `MAD-NIS-Repo/Project Management/*` (mirrors `08 - Project Management`)
   - Screen designs, wireframes, QA documentation, BMAD-tool outputs, and architecture/data-model
     mapping docs flagged REVIEW are **not** covered by this decision — they remain flagged for the
     Excavator to resolve per capability using content it actually reads, since they are delivery
     artifacts rather than planning/PM overhead.

2. **Duplicates — deferred to the Excavator, except the one exact match already found.** Partial
   overlaps (`10 - Client Documents/June 29 2026` vs. `NIS - External/Discovery/*` subfolders) are
   left for the Excavator to resolve per capability at extraction time. The one **exact, byte-
   identical** mirror is resolved now: `NIS - External/Discovery/*` is canonical; `MAD-NIS-Repo/
   Client Documents/*` is a duplicate copy and excluded from extraction.

3. **`Discovery/Reference Files/Old - Disregard/*` (32 files) — disregarded**, per the folder's own
   name. Excluded from Excavator scope; not used as a historical baseline for contradiction-checking.

4. **`02 - Analysis and Design/Phase-1 Discovery Blueprint Docs/` — exclusion confirmed.** The
   Librarian's judgment call (BRD-package inference) stands; this folder stays excluded under the
   BRD/Blue Prints guardrail.

5A. **`MAD-NIS-Repo/BMAD Output/_bmad-output/*` — excluded entirely (human decision, 2026-07-08).**
   The `registration` capability's Listener pass opened `planning-artifacts/registration-module-
   brief.md` and found its own header/references show it is a synthesis "Compiled from... BRD v1.3,
   FRD v1.x" — a BRD's content repackaged under a non-BRD filename. This is precisely the side-door
   the BRD/Blue Prints guardrail exists to prevent. Rather than let every future capability's
   Listener/Excavator independently re-discover the same problem file-by-file, the entire folder is
   now excluded: `brief.md`, `registration-module-brief.md`, `prd-Bmad Project-2026-07-03/.memlog.md`,
   `prd-Bmad Project-2026-07-03/prd.md`, and any other file under this path — not opened, not cited,
   by any agent, any capability, going forward. Treat as equivalent to a BRD/Blue Prints folder.

5. **`11 - Kickoff/` — deferred, not chased with IT right now.** It is understood to be project-
   kickoff material (not domain content). No re-run is triggered today. If a downstream stage
   (Excavator, Auditor) later determines specific content from this folder is actually needed to
   close a gap, it re-enters via a scoped Librarian re-run per the gap-closure loop in CLAUDE.md —
   until then it stays out of scope.

---

## Counts

**By mode**
| mode | count (rows, files where grouped) |
|---|---|
| as-is | ~63 rows / ~230 files (forms, data models, process manuals, legislation, reference lists, published booklets) |
| intent | ~85 rows / ~330 files (transcripts, MoM, workshop docs, discovery Q&A, TO-BE/future-state workflows, screen designs, QA artifacts, project-management deliverables) |
| unresolved/empty/excluded | 11 - Kickoff (inaccessible), 6 empty folders, 4 excluded BRD/Blue Prints folders, 1 duplicate-mirror folder |

**By class**
| class | approx. count |
|---|---|
| form | ~75 files |
| data-model | ~110 files (dominated by `tb_*.TXT` legacy DB dumps, appearing in 3+ locations) |
| process | ~20 files |
| policy | ~14 files |
| legislation | 3 files (same Cap. 36.01 Act appears in 3 locations) |
| transcript | ~39 files (17 Discovery Session transcripts + 14 MoM + 4 workshop transcripts + summary, in Discovery/Meeting Minutes and MAD-NIS-Repo, likely overlapping sets) |
| reference | ~55 files |
| other | ~45 files (project management, QA meta-docs, backlogs, status reports) |

**By capability**
| capability | approx. count |
|---|---|
| registration | ~90 files |
| benefits | ~110 files |
| contributions | ~20 files |
| compliance | ~20 files |
| debt-management | 5 files |
| refunds-appeals | ~15 files |
| cross-cutting | ~275 files (legislation, org-wide reference data, transcripts/MoM, project management, QA, data models not tied to one line of business) |

These counts are approximate and include duplicate copies found in multiple locations (noted
inline); the Excavator's per-capability pass should resolve canonical-vs-duplicate at extraction
time, not the Librarian.

---

## GATE — AWAITING HUMAN REVIEW

**Every `flag: REVIEW` row above**, grouped by reason:

1. **Mode-ambiguous documents needing a human call** (largest group — these are neither clean
   discovery transcripts/minutes nor clean as-is operational documents; they are delivery-team
   artifacts — screen designs, wireframes, TO-BE workflows, QA test plans/cases, project-management
   deliverables, BMAD-tool briefs/PRDs, workshop presentations, architecture notes):
   - `00 - Planning/FPD/Demo Recordings/*.mp4` (2 files)
   - `00 - Planning/FPD/FPD - Workflows/*` (7 files)
   - `00 - Planning/FPD/EMPLOYER AND EMPLOYEES CAPABILITIES.docx`
   - `00 - Planning/NIS Phase-1/NIS_Phase1_Milestone_Plan_Draft_v1.0.xlsx`
   - `01 - Discoveries/Discovery Questions/NIS Model Template.xlsx`, `Testing scenarios.docx`
   - `01 - Discoveries/NIS Digital Transformation_Kickoff.pptx`
   - `02 - Analysis and Design/FPD/Document.docx`, `Guyana Digital Insurance.fig`, `NIS Guyana Web
     screens.docx`, `NIS_Data_Sovereignty_Architecture_300426.pdf`,
     `NIS_JIT_Data Sovereignty Model Alignment_v1.0.pdf`
   - `02 - Analysis and Design/Functional Analysis/Registration Module/DS17_Feedback_Tracker.xlsx`
   - `02 - Analysis and Design/Functional Analysis/Screen Designs Analysis/NIS_Email_Templates (1).docx`
   - `02 - Analysis and Design/Functional Analysis/NIS_Salesforce_PSS_Field_Mapping.xlsx`
   - `02 - Analysis and Design/NIS-Registration Mod Designs/High-Fidelity Screens/*` (28),
     `Wireframes/*` (25)
   - `02 - Analysis and Design/Technical Analysis - Post Discovery/Benefit Configuration Dynamic
     Solution.jpg`, `FPD NIS Migration Estimation.xlsx`, `NIS - SFDC Object and Field Mapping.xlsx`,
     `NIS - SFDC PSS Data Model.docx`
   - `02 - Analysis and Design/Guyana NIS_GPL_MPS_cross_portal_sso_architecture_v2.html`
   - `04 - QA Documentation/*` — nearly the entire folder (FuneralBenefit NDT files, MaternityBenefit,
     NIS_Phase1_S1, TestCases_V1/PSNI + PSNI189 + 4 direct files, Injury_Benefit.xlsx, QA Test
     Plan/Strategy/TestCases docs)
   - `07 - Support Files/NIS Workshop Docs/Digital Transformation Plan...docx`, `NIS
     Guyana-KSquare Proposal_Internal Copy.pptx`, `Solution Approach NIS Guyana.docx`, `Talking
     Points.docx`
   - `07 - Support Files/Digital Transformation - NIS Guyana-Final Without cost.pptx`
   - `08 - Project Management/*` — nearly the entire folder outside the excluded `BRD` subfolder
     (Milestone Plan, Product Backlog, Status Reports, Supported Files for Screen Designs,
     Accomplishments/Book/Plan/FR-NFR/Timeline/RACI/Governance xlsx-docx set)
   - `MAD-NIS-Repo/BMAD Output/_bmad-output/*` (brief.md, registration-module-brief.md, .memlog.md,
     prd.md)
   - `MAD-NIS-Repo/Project Management/NIS Digital Transformation_Kickoff.pptx`
2. **Duplicate/mirror needing a dedup decision**:
   - `MAD-NIS-Repo/Client Documents/*` — byte-identical mirror of `NIS - External/Discovery/*`
   - `Discovery/Benefits/Long-Term/CARICOM/*` and `Discovery/Benefits/Short-Term/Documents
     requested on June 2, 2026/*` — overlap with `10 - Client Documents/June 29 2026/*`
3. **Superseded/disregarded source flagged by its own folder name**:
   - `Discovery/Reference Files/Old - Disregard/*` (32 files) — folder name itself says disregard;
     needs a human decision on whether to exclude from Excavator scope entirely or keep as a
     historical baseline for the Auditor's contradiction check against `Reference Files/Updated/*`
4. **Structural exclusion judgment call needing confirmation** (not a REVIEW row, but load-bearing):
   - `02 - Analysis and Design/Phase-1 Discovery Blueprint Docs/` — excluded as a likely Blueprint/BRD
     package based on its `BP_BRDs` child and overall shape, not because its own folder name is a
     literal match. See "Excluded" section above.
5. **Inaccessible, not a judgment call**:
   - `11 - Kickoff/` — Graph API error on every access attempt; needs IT/access follow-up, then a
     scoped Librarian re-run once readable.

**Summary:** The Librarian walked the full `NIS Guyana` SharePoint tree (skipping only `Recordings`
per instruction) and classified on the order of 560 documents across ~230 as-is items and ~330
intent items, spanning all six named capabilities plus a large cross-cutting bucket (legislation,
org-wide reference tables, meeting transcripts/minutes, and project-management/QA/delivery
artifacts). Four folders were excluded outright as BRD/Blue Prints deliverables (one of them,
`Phase-1 Discovery Blueprint Docs`, on a judgment call rather than a literal name match — flagged
for confirmation). One folder (`11 - Kickoff`) could not be accessed at all. One large duplicate
mirror (`MAD-NIS-Repo/Client Documents`) and several smaller cross-location duplicates were found
and flagged rather than silently merged or silently duplicated. In total **roughly 120+ rows carry
`flag: REVIEW`** — the great majority because the document is a delivery-team artifact (screen
design, TO-BE workflow, QA test material, project-management deliverable, BMAD-tool output) that
does not cleanly fit either "as-is" (describes current NIS operations) or "intent" (stakeholder-
expressed discovery input) as defined for this pass, plus a smaller number for genuine duplicates
and one superseded-labeled folder. No domain fact has been extracted or certified in this file. The
next step is human review of this registry and the exclusion judgment call above; extraction
(Excavator) does not start until that review clears this gate.
