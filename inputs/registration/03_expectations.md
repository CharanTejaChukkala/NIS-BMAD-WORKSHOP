GATE: APPROVED

# 03 — Expectations: Registration (Listener)

Two independent streams, kept strictly separate and never merged into as-is fact or a decided
design. Both are inputs to the Arbiter only. As-is for this capability is certified
(`outputs/registration/02_certified.md`, GATE: APPROVED).

- **Intent** — stakeholder/consultant-expressed desired capabilities, pain points, and
  envisioned-state requests, drawn from `mode: intent` / `capability: registration` discovery
  artifacts identified in `outputs/00_source_registry.md` (as narrowed by the 2026-07-08 Human Gate
  Decisions), plus registration-relevant rows read out of two cross-cutting discovery-Q&A registers
  (`NIS_Open_Questions_Register.xlsx`, `NIS_Edge_Case_Register (1).xlsx` — both registry-tagged
  `capability: cross-cutting` but structured with an explicit "Registration" module/category section,
  read here for their registration rows only, per this capability's scope), plus four sentences
  folded in from the Excavator's `outputs/registration/02_gap_ledger.md` §E.
- **External signal** — current-system issues NIS has published about itself, fetched independently
  for this pass from NIS Guyana's own live website (`nis.org.gy`) only. Not copied from
  `outputs/00_context.md` (Scout, orientation only) or `outputs/cross-cutting/03_expectations.md`
  (prior Listener pass) — every citation below is a fresh fetch made for this registration-scoped
  pass, even where the same page was fetched previously for a different purpose.

**Scope note on `00 - Planning/*` exclusion.** Per the Human Gate Decisions, `00 -
Planning/FPD/Feature Modules/Employer/*` and `00 - Planning/FPD/FPD - Workflows/Employer Home
Screen flow.pdf` / `Employer Registration Number flow.pdf` (all registry-tagged
`intent`/`registration`) fall inside the excluded `00 - Planning/*` folder and were **not** read
this pass.

**Scope note on `07 - Support Files/NIS Workshop Docs/Transcripts/*`.** Per the cross-cutting
Listener's corrected reading of the Human Gate Decision, this subfolder is in scope. Its five files
(`Summary.docx`, `Transcript 1.docx`–`Transcript 4.docx`) were already read in the cross-cutting
pass and found to cover a Benefits/coupon walkthrough and a data-flow/debt-management Q&A —
**no registration-specific content** was found in them (confirmed by re-checking the cross-cutting
`03_expectations.md` Cluster K description); they are not re-cited here as they contain nothing
registration-specific beyond the general paper-based-registration pain point already captured as
EXP-001 in the cross-cutting file and as REG-EXP-001 below.

**Scope exclusion found and applied this pass: `registration-module-brief.md`.** The registry lists
`MAD-NIS-Repo/BMAD Output/_bmad-output/planning-artifacts/registration-module-brief.md` as
`intent`/`registration` (not BRD-named, so not excluded by the Librarian's BRD/Blue Prints
guardrail). On opening it, its own header states it is "**Compiled from:** Discovery Sessions
1–16 (May–June 2026), **BRD v1.3, FRD v1.x**, Process Maps v2.0, Registration Forms," and its
"Referenced Documents" section lists `NIS Registration BRD v1.3` and internal synthesis files
explicitly built from "BRD v1.3 + FRD v1.0 reader analyses." This is a BMAD-tool synthesis that
reconstitutes actual Registration Module BRD content under a non-BRD filename. Reading it further
as an intent source would let BRD content re-enter the pipeline through a side door, defeating the
guardrail ("BRDs are NEVER ingested or read by ANY agent... the pipeline produces its own BRD from
the graph and does not consult the existing ones"). **This Listener pass stopped reading it after
identifying the provenance problem (only the module-overview and glossary sections were seen) and
does not cite it anywhere below.** This is flagged at the gate for a human decision: either the
Librarian re-classifies this file as excluded (BRD-derivative), or a human confirms it is safe to
treat as an independent synthesis — until decided, no downstream stage should cite it.

---

## 1. Intent

### Cluster A — Employer Registration (envisioned state & open items)

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| REG-EXP-001 | Fully digitize employer registration via a self-service portal; once registered, employers should not resubmit forms and can submit contributions by bulk CSV upload or manual entry keyed on employee NIS number, with the system auto-fetching employee details | Employer Registration | attested | `{01 - Discoveries/Discovery Questions/Challenges - Answered.docx, §2 Registration}` |
| REG-EXP-002 | Document the complete step-by-step approval workflow for employer and employee registration — all actors and the action each takes | Employer/Employee Registration — Approval | attested (partial answer on record: 4-level chain Intake→Inspector→Senior Inspector→Chief Inspector; per-level responsibilities not yet documented) | `{01 - Discoveries/FPD/NIS_Open_Questions_Register.xlsx, Registration — Employer #1 "Approval Workflow"}` |
| REG-EXP-003 | Document the exact sequence and ownership of internal compliance checks performed before an employer registration is approved | Employer Registration — Compliance | attested (raised, unanswered) | `{NIS_Open_Questions_Register.xlsx, #2 "Compliance Checks"}` |
| REG-EXP-004 | Provide a complete document checklist for employer registration broken down by entity type (sole trader, partnership, incorporated company, cooperation) | Employer Registration — Document Checklist | attested (committed by Records Officer, not yet delivered) | `{NIS_Open_Questions_Register.xlsx, #3 "Document Checklist"}` |
| REG-EXP-005 | Define all mandatory vs. optional fields on the employer registration Form R1 (field name, data type, max length, validation rules) and which fields appear upfront vs. in later workflow steps | Employer Registration — Form Fields | attested (committed, not yet delivered) | `{NIS_Open_Questions_Register.xlsx, #4 "Form R1 Fields"}` |
| REG-EXP-006 | Define the exact process, required documents, and whether a new registration number is generated when an employer's business changes hands | Employer Registration — Change of Ownership | attested (raised, procedure deferred) | `{NIS_Open_Questions_Register.xlsx, #5 "Change of Ownership"}` |
| REG-EXP-007 | Clarify whether a single employer can have multiple branches and, if so, whether branches get separate registration numbers or sub-codes — affects the employer data model | Employer Registration — Branch Registration | attested (raised, unanswered) | `{NIS_Open_Questions_Register.xlsx, #6 "Branch Registration"}` |
| REG-EXP-008 | Define what happens when an employer registration application is rejected — can they reapply immediately, and does a new ticket open or does the existing one remain open | Employer Registration — Rejection & Resubmission | attested (partial: existing ticket stays open, no time penalty, applicant corrects within same ticket — needs formal confirmation) | `{NIS_Open_Questions_Register.xlsx, #7 "Rejection & Resubmission"}` |
| REG-EXP-009 | Define the portal security-question setup: minimum number of questions, the NIS-approved question list, and answer character limits | Employer/Portal — Security | attested (shown in a Session 2 prototype; approved question list not yet provided) | `{NIS_Open_Questions_Register.xlsx, #8 "Security Questions"}` |
| REG-EXP-010 | Provide the full list of all R400-series form references with current revision dates, and confirm exactly what the R400F6 self-employed certificate should contain, what triggers its generation, and how it is delivered | Registration General — Forms & Certificates | attested (GM digital signature + ISO reference numbers confirmed required; full content list not yet confirmed) | `{NIS_Open_Questions_Register.xlsx, #9 "Forms & Certificates"}` |
| REG-EXP-011 | Define document storage requirements for uploaded registration documents: acceptable formats, max file size, total storage quota, retention period, and versioning | Registration General — Document Storage | attested (raised, unanswered) | `{NIS_Open_Questions_Register.xlsx, #10 "Document Storage"}` |
| REG-EXP-012 | Define the enforcement steps and inspector-investigation procedure for late employee registration (>1 year), and confirm whether a formal penalty exists | Employer Registration — Enforcement | attested (Session 1: late registration confirmed as requiring inspection; Records Officer said there SHOULD be a penalty but could not confirm one exists) | `{NIS_Open_Questions_Register.xlsx, #11 "Late Employee Registration"}` |
| REG-EXP-013 | Document the complete enforcement sequence NIS takes against an employer who fails to pay contributions, from first missed payment through court referral, including minimum notice periods at each step | Employer Registration — Enforcement (Non-Payment) | attested (Chapter 36:01 gives legal basis only; operational procedure — letters, notices, timelines, court-referral trigger — not documented) | `{NIS_Open_Questions_Register.xlsx, #12 "Enforcement Non-Payment"}` |
| REG-EXP-014 | Determine whether a compliance inspector can issue a formal notice to an employer entirely through the new digital system, or whether physical notice service is still legally required | Employer Registration — Enforcement (Digital Notices) | attested (raised, unanswered — if physical service is required, the compliance workflow must support printing/dispatch of notices) | `{NIS_Open_Questions_Register.xlsx, #13 "Enforcement Digital Notices"}` |

### Cluster B — Employee (Employed Person) Registration & NIS Number

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| REG-EXP-015 | Fully document the NIS number generation algorithm (exact structure, prefix rules, sequential logic, check digit, total length, leading-zero handling) and where the current logic is stored in NIMS — described as a critical blocker: Salesforce auto-generation cannot be built without it | Employee Registration — NIS Number | attested (committed by Systems Analyst) — corroborates certified as-is `REG-BR-4` (the legacy `CHK_FOR_UPDATE` procedure), whose existence closes part of this gap but whose full downstream design implication is still open | `{NIS_Open_Questions_Register.xlsx, #14 "NIS Number Generation"}` |
| REG-EXP-016 | Document all legacy NIS number formats (permanent, suspense, invalid, temporary) and confirm whether an old number remains searchable as a cross-reference once merged into a permanent number | Employee Registration — Legacy Numbers | attested (raised, unanswered) | `{NIS_Open_Questions_Register.xlsx, #15 "Legacy NIS Number Formats"}` |
| REG-EXP-017 | Hold a dedicated session on how suspense and invalid numbers are created, what data exists on them, and the global-transfer/merge process, including approximately how many exist and how many are linked to persons nearing pension age | Employee Registration — Suspense/Invalid Numbers | attested (explicitly requested by NIS's own Systems Analyst) | `{NIS_Open_Questions_Register.xlsx, #16 "Suspense / Invalid Numbers Dedicated Session"}` |
| REG-EXP-018 | Replicate NIMS's duplicate-prevention constraints exactly, with the system automatically checking for duplicates at application time (name match, DOB match, or both) and flagging/informing the applicant before human review, rather than relying on an inspector's manual pre-check | Employee Registration — Duplicate Prevention | attested | `{NIS_Open_Questions_Register.xlsx, #17 "Duplicate Prevention"}`; design implication corroborated by `{NIS_Edge_Case_Register (1).xlsx, Registration row "Duplicate registration (person/business)"}` |
| REG-EXP-019 | Fully define exception and rejection scenarios for employee registration (missing documents, invalid documents, deceased person's name, minor applicant, illegal-immigrant employment, judge/state-employee exception) and the approval authority for each | Employee Registration — Exceptions | attested (some exceptions confirmed — judge exception, call name, birth-cert requirement — full list and authority map needed) | `{NIS_Open_Questions_Register.xlsx, #18 "Exception & Rejection Scenarios"}` |
| REG-EXP-020 | Define validation rules for place of birth, country of birth, mother's maiden name, occupation code, and the full list of valid marital-status codes with corresponding required documents | Employee Registration — Field Validation | attested (fields confirmed required; specific validation/conditional logic not documented) | `{NIS_Open_Questions_Register.xlsx, #19 "Field Validation Rules"}` |
| REG-EXP-021 | Determine whether beneficiary and beneficiary-address fields should be captured at time of registration or only when a claim is made, and whether beneficiary data is tied to the registration record or a separate module | Employee Registration — Beneficiary Capture | attested (raised, unanswered) | `{NIS_Open_Questions_Register.xlsx, #20 "Beneficiary Capture"}` |
| REG-EXP-022 | Define the workflow for a contributor who submits proof of a name change (marriage certificate, deed poll, divorce decree, court order): how the name is updated, whether the old name is retained, and whether supervisor approval is required | Employee Registration — Name Change | attested (mentioned in Session 1; update process and history retention not detailed) | `{NIS_Open_Questions_Register.xlsx, #21 "Name Change Process"}` |
| REG-EXP-023 | Define the correction workflow and approval authority when a contributor disputes their contribution record (e.g. employer submitted under the wrong NIS number) | Employee Registration — Contribution Dispute | attested (raised, unanswered) | `{NIS_Open_Questions_Register.xlsx, #22 "Contribution Dispute / Correction"}` |
| REG-EXP-024 | Describe the refund workflow mechanics — who initiates it and through what process — for an employee working simultaneously for multiple employers whose second employer's deductions must be refunded | Employee Registration — Multiple Employers | attested (multiple-employer rule confirmed; refund workflow mechanics not described) | `{NIS_Open_Questions_Register.xlsx, #23 "Multiple Employers Refund Workflow"}` |
| REG-EXP-025 | Resolve NIMS data-migration approach for registration records: direct database access vs. NIS-provided extracts and a designated migration lead; confirm whether persons hold multiple permanent NIS numbers due to historical errors; define an enrichment strategy for legacy records missing data | Employee Registration — Data Migration | attested (raised, unanswered — duplicate permanent numbers and incomplete/corrupted records flagged as data-quality risks) | `{NIS_Open_Questions_Register.xlsx, #24 "Data Migration Legacy Records"}` |

### Cluster C — Self-Employed Registration

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| REG-EXP-026 | Hold a dedicated Compliance Division session to fully document the self-employed compliance-assessment process: assessment criteria, data captured during the R4A interview, back-of-form fields, and the specific criteria that can cause rejection at the compliance stage | Self-Employed Registration — Compliance Assessment | attested (committed to by Nigel Carter) | `{NIS_Open_Questions_Register.xlsx, #25 "Compliance Assessment Dedicated Session"}` |
| REG-EXP-027 | Define a remote/alternative provision for hinterland or interior-region self-employed persons who cannot easily access an NIS office for compliance assessment or contribution submission — no solution exists today | Self-Employed Registration — Remote Access | attested (challenge raised by Systems Analyst; no solution described) | `{NIS_Open_Questions_Register.xlsx, #26 "Hinterland / Remote Access"}` |
| REG-EXP-028 | Confirm whether the self-employed expected-annual-income/revenue field should validate against a minimum or maximum threshold, or accept any amount | Self-Employed Registration — Form Thresholds | attested (raised, unanswered) | `{NIS_Open_Questions_Register.xlsx, #27 "Self-Employed Form Field Thresholds"}` |
| REG-EXP-029 | Model the self-employed registration pathway so that Compliance Division bona-fide assessment happens *before* any NIS number is generated (not direct self-service registration), explicitly accommodating trades without a registered business (plumber, electrician, roadside vendor) and a private individual acting as an employer (e.g. a judge employing a housekeeper/gardener) as valid, expected cases rather than edge failures | Self-Employed / Employer Registration — Compliance-First Path | attested | `{NIS_Edge_Case_Register (1).xlsx, Registration rows "Self-employed must start at Compliance," "Trades without a registered business," "Domestic worker under an individual"}` |
| REG-EXP-030 | Decide, as an open policy question needing a legal/GM ruling, whether the new system should reject a self-employed contributor's payment when it is below their annually (January) re-assessed rate, given that today NIS accepts the lower payment in practice ("NIS doesn't refuse money") | Self-Employed Registration — Annual Assessment | inferred (edge-case register frames this as a to-be design implication of an as-is practice, not a direct stakeholder request) | `{NIS_Edge_Case_Register (1).xlsx, Registration row "Self-employed yearly income assessment"}` |

### Cluster D — Voluntary Contributor (VC) Registration

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| REG-EXP-031 | Confirm whether Voluntary Contributor eligibility verification (100 paid contributions within 2 years of ceasing employment) is automated against contribution history or manually reviewed by a records officer | VC Registration — Eligibility Verification | attested (eligibility criteria confirmed; verification method — automated vs. manual — not established) | `{NIS_Open_Questions_Register.xlsx, #28 "VC Eligibility Verification"}` |
| REG-EXP-032 | Define the format and length of a Voluntary Contributor number, assigned separately from the regular NIS number (different sequence, length, or prefix) | VC Registration — Number Format | attested (Miss Curtis noted a separate VC number is needed; format/generation logic not defined) | `{NIS_Open_Questions_Register.xlsx, #29 "VC Number Format"}` |
| REG-EXP-033 | Confirm VC approval routes directly to the General Manager (the standard Intake→Inspector→Senior→Chief chain does NOT apply) and define the physical handover process from Records to the GM | VC Registration — Approval Workflow | attested (routing to GM confirmed; handover process still open) | `{NIS_Open_Questions_Register.xlsx, #30 "VC Approval Workflow"}` |
| REG-EXP-034 | Define the exact calculation method behind "most consistent earnings" used for the VC contribution amount — the Records Officer confirmed it is not a simple average, but the precise method (modal, median, or other) was not defined, directly affecting the VC contribution amount the portal must display | VC Registration — Contribution Calculation | attested (raised, unanswered) | `{NIS_Open_Questions_Register.xlsx, #31 "VC Contribution Calculation"}` |
| REG-EXP-035 | Define the exact content of the rejection letter/certificate issued when a voluntary contributor's 1-year eligibility window has passed | VC Registration — Eligibility Window Rejection | attested (a certificate is issued; letter content/format not confirmed) | `{NIS_Open_Questions_Register.xlsx, #32 "VC Eligibility Window Rejection"}` |
| REG-EXP-036 | Fully map the workflow for a voluntary contributor wishing to cease voluntary status: who initiates it, what documents are needed, whether it returns to the GM, and the resulting system state change | VC Registration — Cessation of Status | attested (mentioned but not fully mapped) | `{NIS_Open_Questions_Register.xlsx, #33 "VC Cessation of Status"}` |
| REG-EXP-037 | Determine whether a voluntary contributor may increase their contribution amount and, if so, whether it requires a new income assessment and GM approval | VC Registration — Contribution Increase | attested (raised, unanswered — flagged as a post-registration workflow that may need its own screen and approval chain) | `{NIS_Open_Questions_Register.xlsx, #34 "VC Contribution Increase"}` |

### Cluster E — Registration General (cross-persona)

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| REG-EXP-038 | Confirm the full set of acceptable ID types for portal sign-up and which are mandatory vs. optional — TIN confirmed mandatory; Passport, National ID Card, Government EID, and Driver's Licence confirmed as valid types from a Session 2 prototype walkthrough, but the mandatory/optional breakdown is still needed | Registration General — Acceptable ID Types | attested | `{NIS_Open_Questions_Register.xlsx, #35 "Acceptable ID Types"}` |
| REG-EXP-039 | Preserve the one-NIS-number-per-person-for-life rule in the new system: a change of registration type (e.g. employed → self-employed) must update the existing record's status rather than issue a new number | Registration General — NIS Number Rule | attested (confirmed by Records Officer, Session 1) — corroborates `{NIS_Edge_Case_Register (1).xlsx, Registration row "Re-registration after status change"}` and its design implication ("logic must detect an existing person and branch to 'status change,' not 'new number'") | `{NIS_Open_Questions_Register.xlsx, #36 "NIS Number One Per Person"}` |
| REG-EXP-040 | Ensure the voluntary-contributor registration option appears only for existing NIS-number holders and must NOT appear on the first-time/new-user registration flow | Registration General — VC Flow Placement | attested (confirmed, Session 1) | `{NIS_Open_Questions_Register.xlsx, #37 "Voluntary Contributor Placement in Flow"}` |
| REG-EXP-041 | Support extended/accented character sets (Spanish/Portuguese tildes and accents, hyphens, multi-word names) and longer name fields for Brazilian, Venezuelan, Cuban, and Asian contributors — current NIMS truncates surnames at 20 characters and first names at 15, and cannot print special characters on cards/vouchers | Registration General — Extended Character Support | attested (confirmed by Systems Analyst, Session 1) — corroborates `{NIS_Edge_Case_Register (1).xlsx, Registration row "Long / hyphenated / foreign names"}` and its design implication ("Unicode support, longer fields, and printers that render special characters") | `{NIS_Open_Questions_Register.xlsx, #38 "Extended Character Support"}` |
| REG-EXP-042 | Provide the full ILO occupation-code and sector-code list (standard ILO classification or custom NIS list) needed to configure Salesforce registration-form picklists | Registration General — Occupation & Sector Codes | attested (committed by Systems Analyst) | `{NIS_Open_Questions_Register.xlsx, #39 "Occupation & Sector Codes"}` |
| REG-EXP-043 | Provide the full Role and Access Matrix — all NIS roles mapped to screens, fields, actions, and registration types they can process — needed for all Salesforce profile/permission-set configuration | Registration General — Role & Access Matrix | attested (committed, not yet delivered) — this is the same content the Excavator found unreadable in the as-is grant-cell layer (`ROLE_SECURITY_ACCESS_MATRIX - Registration.xlsx`; gap ledger item 4, still open) | `{NIS_Open_Questions_Register.xlsx, #40 "Role & Access Matrix"}` |
| REG-EXP-044 | Establish (or confirm none exist today) SLA requirements for registration case processing — maximum business days for employer registration to be approved or rejected — and, if introduced, define who sets them and the escalation rules on breach | Registration General — SLA Requirements | attested (raised, unanswered — SOW references SLAs exist but specifics unconfirmed) | `{NIS_Open_Questions_Register.xlsx, #41 "SLA Requirements"}` |
| REG-EXP-045 | Define the NIS Social Security Card's format, content, issuance process, and replacement fee, and decide whether the new system should issue only a digital NIS card/PDF certificate via email | Registration General — Card & Digital Certificate | attested (raised, unanswered) — corroborates as-is gap-ledger item 3 (`NIS Card Template.PNG`, not yet OCR'd) and `REG-FRM-5` | `{NIS_Open_Questions_Register.xlsx, #42 "NIS Social Security Card & Digital Certificate"}` |
| REG-EXP-046 | Obtain a legally reviewed and approved Privacy Policy and Terms of Use for the portal — not yet received; the portal cannot go live without it | Registration General — Privacy Policy | attested (partial — not yet received) | `{NIS_Open_Questions_Register.xlsx, #43 "Privacy Policy & Terms of Use"}` |
| REG-EXP-047 | Notify the applicant automatically at each registration stage (application received, documents verified, approved, NIS number issued) through defined channels, with fallback behavior if the applicant's email is invalid | Registration General — Notifications | attested (raised, unanswered — notification design and fallback logic must be defined for every trigger point) | `{NIS_Open_Questions_Register.xlsx, #44 "Notifications Registration Stages"}` |
| REG-EXP-048 | Decide whether the employer is automatically notified when a new employee's NIS number is issued, or whether the employee must collect it and inform the employer | Registration General — Employer Notification | attested (raised, unanswered) | `{NIS_Open_Questions_Register.xlsx, #45 "Employer Notified of New Employee NIS Number"}` |
| REG-EXP-049 | Resolve the multi-office data architecture question for registration: whether records are centralized in one Salesforce org or partitioned per office/region — all 13 offices confirmed as needing access; centralised-vs-distributed architecture still undecided | Registration General — Multi-Office Data Architecture | attested (partial) | `{NIS_Open_Questions_Register.xlsx, #46 "Multi-Office Data Architecture"}` |
| REG-EXP-050 | Provide the complete list of all 13 local offices (districts, regions covered, staff complement for the registration/records function) for Salesforce territory design, sharing rules, and case routing | Registration General — Office List | attested (committed, not yet delivered) | `{NIS_Open_Questions_Register.xlsx, #47 "13 NIS Offices Complete List"}` |
| REG-EXP-051 | Confirm the current method for transferring physical files between local offices and Georgetown, and whether the new system is expected to eliminate all physical file movement at go-live | Registration General — Physical File Transfer | attested (raised, unanswered) | `{NIS_Open_Questions_Register.xlsx, #48 "Physical File Transfer Between Offices"}` |
| REG-EXP-052 | Resolve the legal standing and technical requirements for a GM digital signature under Guyanese law (which standard — eIDAS, X.509, PKI — certificate authority, and signing platform), or consider removing the digital-signature requirement given existing security standards | Registration General — Digital Signature | attested (blocks the GM digital-signature build) | `{NIS_Open_Questions_Register.xlsx, #49 "Digital Signature Legal Standing"}` — also raised as `{cross-cutting EXP-023}` |
| REG-EXP-053 | Confirm whether any registration-related forms beyond those in the portal's downloadable section should be made available online, and share all form references | Registration General — Downloadable Portal Forms | attested (R1, R4A, and employee application forms already published in the NIS public website's Downloads section) | `{NIS_Open_Questions_Register.xlsx, #50 "Downloadable Portal Forms"}` |

### Cluster F — Document handling & registration edge cases (design implications)

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| REG-EXP-054 | Convert the current "Y flag" manual document-sighting practice (a human physically sights the original and files a certified paper copy, with no digital capture) into a genuine digital-upload-plus-verification-flag equivalent, and treat photo ID as identity-only while treating the birth certificate as the actual name-verification document | Registration General — Document Verification | inferred (edge-case register frames this as a to-be design implication of an as-is practice) — corroborates `{cross-cutting EXP-043}` | `{NIS_Edge_Case_Register (1).xlsx, Registration row "Document verification = original sighted"}` |
| REG-EXP-055 | Define a clean registration process for foreign nationals and for persons who entered the country illegally but subsequently gained employment — today handled "ad hoc" and explicitly flagged by NIS's own discovery participants as "above our pay grade," i.e. a genuine policy gap requiring a management/legal decision before design | Registration General — Foreign Nationals | attested (flagged verbatim as "above our pay grade") | `{NIS_Edge_Case_Register (1).xlsx, Registration row "Foreign nationals / illegal entrants employed"}` |
| REG-EXP-056 | Design a remote or representative signature-capture mechanism for rural and offshore (oil-rig) workers who cannot easily come in to sign or collect a card, with the captured signature transferable to NIS card issuance | Registration General — Remote/Offshore Workers | inferred (edge-case register design implication) | `{NIS_Edge_Case_Register (1).xlsx, Registration row "Rural and offshore (oil-rig) workers"}` |
| REG-EXP-057 | Provide a required, searchable alias/"call name" field distinct from the legal name, for persons widely known in the community by a name other than their registered one (noted as common in sugar-belt and mining areas) | Registration General — Aliases | attested | `{NIS_Edge_Case_Register (1).xlsx, Registration row "Aliases / call names"}` |
| REG-EXP-058 | Place the downstream forms an insured person may need over time (Form R400F13 replacement card, R400F23/R400F23A change of name/address, and their self-employed equivalents) as links on the insured person's self-service portal, now understood as a request to extend the existing self-service portal (certified as-is `REG-SYS-1`) rather than build a new one | Employee/Self-Employed Registration — Portal Self-Service | attested | `{outputs/registration/02_gap_ledger.md, item 7, citing Document flow for the insured person.docx and the self-employed equivalent}` |
| REG-EXP-059 | Provide the option for self-employed (and by extension other) registration-related fillable PDF forms to be either printed for physical submission or submitted digitally to NIS | Self-Employed Registration — Digital Submission | attested | `{outputs/registration/02_gap_ledger.md, item 8, citing Document flow for the self employed insured person.docx}` |
| REG-EXP-060 | Add a "Trade Name" field to the Employer registration form, and telephone (landline), cell phone, and email-address fields to the Self-Employed registration form — explicit change requests raised by NIS's own Systems Analyst (Daniel Thomas) in correspondence to a discovery-team analyst (Ana) | Employer/Self-Employed Registration — Field Additions | attested | `{outputs/registration/02_gap_ledger.md, item 9, citing Document Summary - Mandatory.txt}` |

### Cluster G — Registration approval & rejection workflow (proposed design)

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| REG-EXP-061 | Implement a persona-specific digital approval chain: a 2-tier chain for Employed Person registration with a late-registration investigation add-on (routed to Chief Inspector, Head Office Manager, or Assistant General Manager–Operations); multi-tier chains for Employer and Self-Employed that vary between Georgetown (5-tier) and local offices (3-tier); and General-Manager-as-sole-authority for Voluntary Contributor, with no delegation | Registration General — Approval Workflow (proposed) | attested | `{02 - Analysis and Design/Functional Analysis/Registration Module/NIS_Registration_Contributions_Approval_Matrix_and_flow.docx, "Role Based Approval Matrix for Registration Process"}` |
| REG-EXP-062 | Distinguish automated, non-permanent rejection triggers (system-detected duplicate name+DOB for Employed Person; duplicate business name+owner for Employer) from human-raised rejections (incomplete documents by a Records Clerk; formal Chief Inspector/Head Office Manager or Office Manager rejection) in the digital workflow's rejection-scenario design | Registration General — Rejection Scenarios (proposed) | attested | `{NIS_Registration_Contributions_Approval_Matrix_and_flow.docx, "Rejection Scenarios — Summary"}` |
| REG-EXP-063 | Route Voluntary Contributor rejections through two distinct gates: an automated system eligibility-gate-failure assessment, and a separate General Manager formal-disapproval step as sole authority | VC Registration — Rejection Scenarios (proposed) | attested | `{NIS_Registration_Contributions_Approval_Matrix_and_flow.docx, "Rejection Scenarios — Summary"}` |

### Cluster H — Envisioned future-state workflows (screen/process design)

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| REG-EXP-064 | Deliver an end-to-end digital Employer Registration workflow: portal account creation → R400F1 R1 online form with real-time field validation (TIN format, email, date, region/district lookup) → secure document upload (PDF/JPG/PNG, 5MB max) against a mandatory-document checklist → block-on-incomplete submission → Salesforce Case creation → district-based Compliance Inspector routing → Senior Inspector review (Georgetown only) → Chief Inspector/Office Manager approval → Records Section intake with a business-name + owner-name duplicate check → data entry and auto-generated 6-digit Employer Registration Number → Records Supervisor sign-off → GM-signed R400F2/R400F2-1 certificate generation and email dispatch — with a special carve-out for state-allowance employers (e.g. judges/magistrates), who require Form R1 plus ID only, no business registration | Employer Registration — Future State Workflow | attested | `{02 - Analysis and Design/Future State Workflows/NIS_Registration_Future_State_Workflow.xlsx, "Employer Registration" workflow}` |
| REG-EXP-065 | Deliver an end-to-end digital Employee (Employed Person) Registration workflow, including a bulk/CSV batch-submission channel for employer HR departments; name+DOB (+former name, +mother's name) duplicate detection ahead of Records Clerk review; an auto-generated NIS number (format: A/B prefix + 8 digits) issued on Records Supervisor sign-off; automatic routing to a Compliance Inspector for late registration (>1 year after employment start), with backdated employer contribution liability calculated at the full 14% rate for the outstanding period; and dual employee/employer email notification plus physical NIS Social Security Card dispatch | Employee Registration — Future State Workflow | attested | `{NIS_Registration_Future_State_Workflow.xlsx, "Employee (Employed Person) Registration" workflow}` |

---

## 2. External signal

All rows below were fetched **directly for this registration-scoped pass** from NIS Guyana's own
live website (`nis.org.gy`) — independently of `00_context.md` and the cross-cutting Listener's
`03_expectations.md`. No third-party news, blog, forum, or aggregator content was used. Capture
date for every row: **2026-07-08**.

| id | signal (current-system issue) | corroborates (intent id, if any) | {url} | capture date |
|---|---|---|---|---|
| REG-SIG-001 | NIS's own Downloads page presents registration forms exclusively as PDFs for offline completion ("Downloads are in pdf form," with printing instructions); an "Online Submission" option exists in the site navigation but is explicitly limited to electronic contribution *schedules*, not registration itself — no digital registration portal is referenced anywhere on the Downloads page | REG-EXP-001, REG-EXP-064, REG-EXP-065 (confirms the envisioned full digitization of registration describes genuinely unmet functionality, not something already delivered) | `{https://www.nis.org.gy/downloads}` | 2026-07-08 |
| REG-SIG-002 | NIS's own homepage describes only an "Online Contribution Checking System (O.C.C.S)," a "My Queries" discrepancy-reporting system, and GTT Mobile Money for self-employed payments — no self-service registration or account-creation function is described anywhere on the homepage for new employer, employee, self-employed, or voluntary-contributor registration | REG-EXP-001 | `{https://www.nis.org.gy}` | 2026-07-08 |
| REG-SIG-003 | NIS's own homepage instructs O.C.C.S. registrants that "your N.I.S. number does not include any '-' nor '/' nor spaces" — a live, NIS-published formatting caveat about the NIS number's structure, suggesting the number's exact format is a live source of user confusion even externally, not just an internal open question | REG-EXP-015 (NIS number generation algorithm/format still not fully documented internally) | `{https://www.nis.org.gy}` | 2026-07-08 |
| REG-SIG-004 | NIS's own FAQ answers a "How do I join NIS" question purely in terms of statutory age/earnings eligibility (self-employed vs. employed) and contains no description of the registration procedure itself, no mention of a portal, online account creation, or digital submission option | REG-EXP-001, REG-EXP-064, REG-EXP-065 | `{https://www.nis.org.gy/faq}` | 2026-07-08 |
| REG-SIG-005 | NIS's own Downloads page lists "R400F5 R0 — List of Employed Persons for Registration" as a directly downloadable public form | none (not an intent corroboration) — this is a lead for the Excavator/Auditor's still-open as-is gap-ledger item: `REG-FRM-3` records this form as "existence only... standalone document was not found/opened in this corpus" (gap ledger item 6). The Listener did not extract the form's field content — this is an external-signal pointer only, not a certified as-is source, and does not close the gap itself | `{https://www.nis.org.gy/downloads}` | 2026-07-08 |

---

## GATE — AWAITING HUMAN REVIEW

**Counts:** **65 intent items** (`REG-EXP-001`–`REG-EXP-065`), drawn from: the Registration section
(50 numbered items, #1–#50) of the cross-cutting-tagged `NIS_Open_Questions_Register.xlsx`; the
Registration-tagged rows of the cross-cutting-tagged `NIS_Edge_Case_Register (1).xlsx`; the
Registration section of `Challenges - Answered.docx`; four sentences folded in from
`outputs/registration/02_gap_ledger.md` §E (items 7–9, one item split into two rows); the proposed
approval/rejection design in `NIS_Registration_Contributions_Approval_Matrix_and_flow.docx`; and the
proposed screen/process design in `NIS_Registration_Future_State_Workflow.xlsx`. **5 external
signals** (`REG-SIG-001`–`REG-SIG-005`), every one fetched directly from NIS Guyana's own live
public website (`nis.org.gy` — Downloads page, homepage, FAQ) on 2026-07-08, tagged `mode:
external-signal`, `tier: review`, `attested-to-source-as-of-date`. **No third-party news, blog,
forum, or aggregator source was used anywhere in this pass.**

**What needs review:**
1. **`registration-module-brief.md` exclusion (new finding, needs a decision).** This Listener pass
   opened `MAD-NIS-Repo/BMAD Output/_bmad-output/planning-artifacts/registration-module-brief.md`
   (registry-tagged `intent`/`registration`, not BRD-named) and found its own header and referenced-
   documents list show it is a synthesis compiled directly from the actual Registration Module BRD
   (v1.3) and FRD. Reading it further was stopped once this was identified, and nothing from it is
   cited above. A human needs to decide: (a) confirm this file should be excluded going forward
   (recommended — it is a BRD derivative under a non-BRD name, and the guardrail's intent is that no
   BRD content, however repackaged, re-enters the pipeline), and (b) whether the Librarian's registry
   should be corrected to flag it, so no other capability's Listener/Excavator pass reads it either
   (the same BMAD output folder also contains `brief.md` and `prd.md`, not yet checked for the same
   issue).
2. Confirm the `00 - Planning/*` employer feature-module files (excluded per the Human Gate
   Decisions) should stay excluded, or should be scoped back in — they may contain registration-
   specific detail not captured elsewhere.
3. Confirm the `07 - Support Files/NIS Workshop Docs/Transcripts/*` scope note above (already read
   by the cross-cutting pass; no registration-specific content found) is an acceptable basis for not
   re-reading those five files in this pass.
4. `NIS_Open_Questions_Register.xlsx` and `NIS_Edge_Case_Register (1).xlsx` are registry-classified
   `capability: cross-cutting`, not `registration` — this pass read only their Registration-tagged
   rows/sections as directly relevant to this capability slice; confirm this is the right scope
   discipline (the cross-cutting Listener pass did not read either document at all, so there is no
   duplication, but the capability boundary is a judgment call worth confirming).
5. REG-EXP-030, REG-EXP-054, and REG-EXP-056 are tagged `inferred` — each is the edge-case register's
   own stated "design implication" of an as-is fact rather than a directly quoted stakeholder ask;
   confirm this paraphrase-of-an-inference framing is acceptable before these reach the Arbiter.
6. Every `external-signal` row is `tier: review` per the guardrail — none may be auto-carried; the
   Arbiter must hand-review each one. REG-SIG-005 in particular is a **lead for the Excavator/Auditor's
   gap ledger**, not an intent corroboration — flagged distinctly above so it is not mistaken for one.
7. No expectation or signal in this file has been merged into as-is fact or promoted to a to-be
   decision — both sections remain inputs only.

### Human gate decisions (recorded 2026-07-08)

1. **`registration-module-brief.md` and the entire `MAD-NIS-Repo/BMAD Output/_bmad-output/*` folder
   — excluded going forward.** Registry updated (see `00_source_registry.md`, "Human Gate Decisions"
   item 5A and the "Excluded" list) to treat this folder as equivalent to a BRD/Blue Prints folder,
   so no other capability's Listener/Excavator re-discovers the same problem file-by-file.
2. `00 - Planning/*` employer files stay excluded — confirmed, consistent with the standing decision.
3. Not re-reading the Workshop Docs transcripts (already checked by cross-cutting, no
   registration-specific content) — confirmed acceptable.
4. Reading only the Registration-tagged rows of the two cross-cutting-classified registers — confirmed
   as correct capability-boundary discipline.
5. REG-EXP-030/054/056 (inferred design-implication paraphrases) — confirmed acceptable framing.
6. External-signal `tier: review` handling — confirmed, no change needed (standing rule).
7. No merge of expectations/signals into as-is fact — confirmed correct, no action needed.

**GATE: APPROVED.**

**Summary:** This pass read the Registration-tagged sections of two cross-cutting discovery-Q&A
registers (50 open questions, ~20 registration-specific edge cases plus their as-is/to-be design
notes), the Registration section of the program-wide Challenges/pain-points document, two dedicated
Registration Module design artifacts (a proposed approval/rejection matrix and a proposed future-
state screen/process workflow for Employer and Employee registration), and four intent-leaning
sentences the Excavator had routed out of the certified as-is graph. It also opened, and then
deliberately stopped reading and excluded, a BMAD-tool "registration module brief" after discovering
it is compiled from actual BRD/FRD content under a non-BRD filename — flagged above as a new finding
requiring a human decision, not silently worked around. The external-signal section (5 items) draws
solely and freshly from NIS Guyana's own Downloads page, homepage, and FAQ, each corroborating (or,
in one case, flagging a gap-ledger lead rather than corroborating) specific intent items above. Both
streams remain held apart from the certified as-is graph and from each other, and are ready for
Arbiter review; the pipeline should not proceed past this gate until a human confirms the scope
notes and the `registration-module-brief.md` exclusion finding above.
