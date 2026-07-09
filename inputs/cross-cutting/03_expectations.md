GATE: APPROVED

# 03 — Expectations: cross-cutting (Listener)

Two independent streams, kept strictly separate and never merged into as-is fact or a decided
design. Both are inputs to the Arbiter only.

- **Intent** — stakeholder/consultant-expressed desired capabilities, pain points, and
  envisioned-state requests, drawn from the `mode: intent` / `capability: cross-cutting` discovery
  transcripts, minutes of meeting, and discovery-Q&A artifacts identified in
  `outputs/00_source_registry.md` (as narrowed by the 2026-07-08 Human Gate Decisions — planning/PM
  overhead and four specific sales/proposal files under `07 - Support Files/NIS Workshop Docs/`
  excluded), plus one item folded in from the Excavator's `02_gap_ledger.md`.
- **External signal** — current-system issues NIS has published about itself, on NIS Guyana's own
  live website only (`nis.org.gy`), fetched independently for this pass (not copied from the
  Scout's `00_context.md`, which is orientation only and is never cited as evidence here).

**Scoped re-run note (2026-07-08b).** A human reviewer caught a scope error in the first Listener
pass (mirrored from an earlier Excavator pass): the exclusion below was misapplied to the *entire*
`07 - Support Files/NIS Workshop Docs/` folder, sweeping its `Transcripts` subfolder out of scope
along with the sales/proposal material. The human's actual approved exclusion
(`outputs/00_source_registry.md`, "Human Gate Decisions," item 1) names only four specific files —
`Digital Transformation Plan for NIS Guyana Benefits and Cont.docx`, `NIS Guyana-KSquare
Proposal_Internal Copy.pptx`, `Solution Approach NIS Guyana.docx`, `Talking Points.docx` (plus the
separately-listed `07 - Support Files/Digital Transformation - NIS Guyana-Final Without
cost.pptx`) — and says nothing about the `Transcripts` subfolder, which the registry independently
classifies `mode: intent / class: transcript / capability: cross-cutting / confidence: high`. This
pass reads the five files in that subfolder (`Summary.docx`, `Transcript 1.docx`–`Transcript
4.docx`) and folds their expectations in as **Cluster K** below, closing that scope gap. Every
other exclusion recorded in the original pass (planning/PM overhead, BRD/Blue Prints family, `Old -
Disregard`) is unaffected and still stands.

Per the Human Gate Decisions, the following cross-cutting-classified folders were **not** read for
the original pass (excluded as planning/PM/sales overhead, not stakeholder intent): `00 -
Planning/*`, `08 - Project Management/*` (outside the already-excluded BRD subfolder), the four
named sales/proposal files under `07 - Support Files/NIS Workshop Docs/*` and `07 - Support
Files/Digital Transformation - NIS Guyana-Final Without cost.pptx`, and `MAD-NIS-Repo/Project
Management/*`. `Discovery/Reference Files/Old - Disregard/*` and the BRD/Blue Prints family remain
excluded per the standing guardrails. That pass therefore drew on the Discovery Questions artifacts
(`01 - Discoveries/Discovery Questions/*`, `01 - Discoveries/FPD/*`, `01 - Discoveries/Project
Artifacts/*`) and a representative sample of the Discovery Session transcripts and MoM under
`NIS - External/Discovery/Meeting Minutes/` (mirrored at `MAD-NIS-Repo/Meeting Transcripts` and
`MAD-NIS-Repo/MoM` — same content, one path cited per item). Given the volume (17 transcripts + 14
MoM), sessions were sampled for genuinely program-wide (cross-cutting) subject matter —
integration/database architecture, finance/digitization/audit — rather than opened exhaustively;
benefit- and registration-specific sessions are left for those capabilities' own Listener passes.
This scoped re-run adds the five `NIS Workshop Docs/Transcripts/*` files on top of that sample.

---

## 1. Intent

### Cluster A — Program-wide digital transformation vision (self-service, case management)

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-001 | Fully digitize employer/contributor registration via a self-service portal (Salesforce Experience Cloud); once registered, employers should not need to resubmit forms and can submit contributions by bulk CSV upload or manual entry keyed on employee NIS number, with the system auto-fetching employee details | Registration (cross-cutting portal vision) | attested | `{01 - Discoveries/Discovery Questions/Challenges - Answered.docx (duplicate: NIS Paint Points solutions.docx), §2 Registration}` |
| EXP-002 | Replace physical form submission and manual staff verification with digital submission plus Salesforce Approval Processes/Flows, giving officers single-action approve/reject and triggering real-time in-app and email notifications to both employer and employee | Registration / cross-cutting workflow | attested | `{Challenges - Answered.docx, §2 Registration — Key Limitations}` |
| EXP-003 | Streamline benefits processing into a single case-based tracking model in Salesforce covering every benefit request end-to-end, replacing today's combination of manual steps and partial system support | Benefits (cross-cutting case model) | attested | `{Challenges - Answered.docx, §3 Benefits Processing}` |
| EXP-004 | Automate eligibility-rule evaluation via Salesforce Flows/decision logic and consolidate today's partially-automated, partially-manual rule enforcement into a single configurable business-rule framework | Benefits (cross-cutting rule engine) | attested | `{Challenges - Answered.docx, §3 Benefits Processing — Key Limitations}` |
| EXP-005 | Replace manual, book-based coupon generation with system-generated digital coupons carrying unique IDs, delivered via portal/email with real-time eligibility validation at issuance and a full audit trail | Benefits — Coupon Management | attested | `{Challenges - Answered.docx, §4 Coupon Management}` |
| EXP-006 | Replace manually signed/collected/mailed vouchers with digitally generated, tracked voucher records; give claimants self-service status tracking to eliminate "frequent unnecessary visits" and replace manual inter-department handoffs with automated workflow routing | Benefits/Contributions — Voucher & Payment | attested | `{Challenges - Answered.docx, §5 Voucher and Payment Processing}` |
| EXP-007 | Replace the legacy system's structural data limitations (e.g. inability to store complete names, abbreviation-driven inconsistencies, bank-data mismatches) with a flexible, centralized, well-defined data model in Salesforce | Cross-cutting — Data Management | attested | `{Challenges - Answered.docx, §6 Data Management and System Constraints}` |
| EXP-008 | Give the Debt Management Unit (described as "managed manually by a new unit") a dedicated Salesforce module with automated tracking objects, alerts, and real-time dashboards/reports | Debt Management (cross-cutting infrastructure) | attested | `{Challenges - Answered.docx, §8 Debt Management}` |
| EXP-009 | Replace manual, single-channel communication with automated multi-channel communication and self-service tracking/status visibility delivered through the Experience Cloud portal, to close the stated "lack of transparency" | Cross-cutting — Communication & UX | attested | `{Challenges - Answered.docx, §9 Communication and User Experience}` |
| EXP-010 | Standardize security/compliance controls program-wide: encryption at rest (Salesforce Shield Platform Encryption) for National ID/TIN, bank details, and personal information; TLS in transit for all Salesforce↔portal, Salesforce↔NIMS, and Salesforce↔bank exchanges; audit trails and field-history tracking; role-based access and governance controls | Cross-cutting — Security & Compliance | attested | `{Challenges - Answered.docx, §10 Security and Compliance}` |

### Cluster B — Data, integration & migration architecture

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-011 | Consolidate the new system onto a single database with schemas segregated by line of business (Registration, Benefits/Claims, Contributions, Financial), replacing the current single-file-based OpenVMS/Powerhouse NIMS application | Cross-cutting — Data Architecture | attested | `{MAD-NIS-Repo/MoM/MoM_Discovery_Session5_NIS_May22_2026.docx (duplicate path: NIS - External/Discovery/Meeting Minutes/MoM/...), §1.3/Decisions Taken #1}` |
| EXP-012 | Incorporate TIN as a direct field on the new IP-Master-equivalent record, eliminating the separate IP10 linking file the legacy system needed only because of Powerhouse re-compilation limits | Cross-cutting — Data Architecture | attested | `{MoM_Discovery_Session5_NIS_May22_2026.docx, §1.5/Decisions Taken #2}` |
| EXP-013 | Add biometric (fingerprint and/or facial recognition) capture and verification for pensioner "proof of life" — described by NIS's own Systems Analyst as a "long-standing need" and a "wish list" feature, motivated by elderly pensioners unable to sign and by the current ad hoc WhatsApp-video process for overseas pensioners' life certificates | Cross-cutting — Identity & Pensioner Verification | attested | `{MoM_Discovery_Session5_NIS_May22_2026.docx, §1.7 Biometrics}` |
| EXP-014 | Migrate the legacy flat-file NIMS data to PostgreSQL via API while retaining legacy NIMS through Phase 1 go-live and beyond; design a delta-capture approach for updated (not just new) records, which NIS's own Systems Analyst could not confirm is possible from the current flat-file structure — flagged by EK Digital as a key data-consistency risk with no solution path identified at time of writing | Cross-cutting — Data Migration & Sync | attested | `{NIS - External/Discovery/Meeting Minutes/MoM/MoM_Discovery_Session16_NIS_June17.docx, §4 Data Migration & Data Sync}` |
| EXP-015 | Produce a full entity-relationship mapping / ERD for the ~106 confirmed in-use NIMS tables (of ~538 total) as a prerequisite for integration design — a prior NIS commitment to deliver this remained unfulfilled as of Session 16 | Cross-cutting — Data Architecture | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §5 Database Tables, Relationships & Reference Data}` |
| EXP-016 | Resolve, as a Phase 1 architecture decision, whether the new system replaces the NIMS cashier/contribution screens outright, integrates with them, or runs in parallel during a transition period | Cross-cutting — Integration Architecture | inferred | `{NIS_Open_Questions_Register.xlsx / NIS Questions session 2.docx, item N-17 "NIMS Integration Architecture"}` |
| EXP-017 | Support bulk employee onboarding via Excel/CSV template upload with validations and error reporting, with secure file upload (antivirus scan, encrypted storage) and access segregation between employers for shared/multi-employer employee data | Cross-cutting — Employer Portal Data Handling | attested | `{01 - Discoveries/FPD/NIS Discovery Session - Questionnaire.xlsx, rows 76-77 "Future State — Architecture/Infrastructure & End-to-End Security"}` |

### Cluster C — Security, privacy & data sovereignty

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-018 | Confirm and enforce data residency: all NIS data (and specifically all PII, physical/digital copies, and metadata from document digitization) must remain on an NIS on-premises data store in Guyana; Salesforce (Experience Cloud) is to act only as a system of engagement holding tokens (UUID/status/case IDs), retrieving actual data via a tokenized MuleSoft call-out rendered to the browser and never persisted there | Cross-cutting — Data Sovereignty | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §6 Document Digitization Approach}` |
| EXP-019 | Formally assess and clear, before adoption, the data-sovereignty implication of offshore (India) OCR/enrichment processing of PII-bearing scanned documents via secured VDI/VPN — this may require a formal data-processing agreement and Government of Guyana / NIS Board approval beyond the standard vendor contract | Cross-cutting — Data Sovereignty (risk) | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §6 Document Digitization Approach}` |
| EXP-020 | Confirm data residency/jurisdiction requirements for cloud hosting before Salesforce org provisioning — legal/compliance sign-off requested but not yet obtained as of the open-questions register | Cross-cutting — NFR: Security & Access | inferred | `{NIS_Open_Questions_Register.xlsx, item N-01 "Data Residency & Sovereignty"}` |
| EXP-021 | Define password policy (complexity, minimum length, expiry, lockout, session timeout) and authentication requirements (single-factor vs. MFA, and which second factor) for the new portal — a Session 1 prototype showed a 12-character minimum, but expiry/lockout/timeout/MFA were not yet confirmed | Cross-cutting — NFR: Security & Access | attested | `{NIS_Open_Questions_Register.xlsx, items N-02 "Password & Session Policy", N-05 "Authentication & MFA"}` |
| EXP-022 | Determine which ISO standard(s) NIS is pursuing (9001, 27001, or other) and the resulting document-traceability requirements the new system must support | Cross-cutting — NFR: Security & Access | inferred | `{NIS_Open_Questions_Register.xlsx, item N-03 "ISO Certification Requirements"}` |
| EXP-023 | Define the legal standing and technical standard (eIDAS, X.509, PKI) for a GM digital signature on registration certificates — required per ISO reference-number retention, but no certificate authority or signing platform has been confirmed | Registration / cross-cutting — Digital Signature | attested | `{NIS_Open_Questions_Register.xlsx, item N-04 "Digital Signature Technical Requirements"; also R400F6 discussion}` |

### Cluster D — Audit & compliance oversight

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-024 | Give NIS Internal Audit full, unrestricted preview access to all audit-trail/database-activity information — the Chief Management Auditor described the current audit menu as "kind of limited" | Cross-cutting — Audit | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §7 Audit Management}` |
| EXP-025 | Provide self-service report generation for auditors directly from the database, removing today's dependency on requesting every report from the Systems Analyst/IT team, "often under time pressure" | Cross-cutting — Audit | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §7 Audit Management}` |
| EXP-026 | Provide forensic audit support: time-stamped, user-attributed logs (who changed which record, when, and login duration) exportable for use in criminal investigations alongside the Guyana Police Force / CID, motivated by a cited past incident of a high-privilege internal user illegally manipulating the database via legitimate access, detected only via whistleblower report plus a manual IT activity pull | Cross-cutting — Audit / Fraud Detection | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §7 Audit Management}` |
| EXP-027 | Add automated, threshold-based anomaly/fraud-pattern detection with real-time alerts to auditors for unusual activity volume or data changes by high-privilege accounts, rather than relying solely on access control after the fact | Cross-cutting — Audit / Fraud Detection | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §7 Audit Management}` |
| EXP-028 | Support a manual external-verification workflow (e.g. requesting a birth certificate from the General Registrar's Office to resolve a registration identity dispute) by letting auditors log the request, track its status, and attach the response to the case record — full system integration with the General Registrar is explicitly out of scope | Cross-cutting — Audit / External Verification | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §7 Audit Management}` |
| EXP-029 | Define data retention and legal-hold rules for audit reports (not yet defined by NIS as of Session 16) | Cross-cutting — Audit / Data Retention | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §7 Audit Management}` |

### Cluster E — Notifications & communication

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-030 | Confirm notification channels, timing before due date, frequency, and opt-out rules for contribution/registration reminders — channels (email + in-app) are confirmed, but timing/frequency/opt-out require a dedicated notification-design session | Cross-cutting — Notifications | attested | `{NIS_Open_Questions_Register.xlsx, item under "Notifications — Contributions & Reminders"}` |
| EXP-031 | Notify the applicant automatically at each registration stage (application received, documents verified, approved, NIS number issued) through confirmed channels, with defined fallback behavior if the applicant's email is invalid | Registration / cross-cutting — Notifications | inferred | `{NIS Discovery Session - Questionnaire.xlsx / NIS_Open_Questions_Register.xlsx, "Notifications — Registration Stages"}` |
| EXP-032 | Confirm the email-gateway configuration — whether Salesforce sends notification email directly or must route through NIS's existing nis.org.gy domain infrastructure (SPF/DKIM implications) | Cross-cutting — NFR: Communication | inferred | `{NIS_Open_Questions_Register.xlsx, item N-14 "Email Gateway Configuration"}` |

### Cluster F — Finance & payment channel integration

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-033 | Retain Sage as-is for Phase 1 (legacy Sage ACT Pack 1 cannot expose REST/SOAP) but automate the CSV export from Salesforce instead of today's manual export; a future Sage upgrade (e.g. Sage 300) to enable API integration is a possible later option | Cross-cutting — Finance Integration | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §1 Sage Integration}` |
| EXP-034 | Enable auto-import of the weekly MMG (self-employed mobile-money) transaction report by having MMG drop its batch file into a shared NIS/ENet path in Phase 1 (replacing today's manual entry by Finance); investigate MMG's own API for a direct Phase 2/3 integration with auto-generated digital receipts — Phase 1 leaves how contributors receive a payment receipt without an office visit as an open design gap | Contributions/Finance — cross-cutting payment channel | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §2 Finance Module — MMG}` |
| EXP-035 | Allow employers/insured persons to capture bank-transfer payment details (amount, transaction number) directly in the portal for later reconciliation against bank batch files, given no near-term prospect of a digital feed from Republic Bank | Contributions/Finance — cross-cutting payment channel | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §2 Finance Module — Bank Transfers}` |
| EXP-036 | Ensure accounting-code mapping between the cashier/financial system and Sage matches exactly end-to-end — confirmed by NIS's Finance Officer as a hard constraint whose mismatch causes the CSV import to fail | Cross-cutting — Finance Integration (constraint) | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §2 Finance Module — Note: Accounting Code Mapping}` |
| EXP-037 | Make the late-payment contribution interest rate (currently commercial-bank overdraft rate + 1%) a configurable value maintained by a system administrator in the Salesforce back end, with every change captured in the audit trail | Contributions/Finance — cross-cutting configurability | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §3 Penalty Scheduler & Contribution Interest}` |
| EXP-038 | Make benefit/contribution payment ceilings (e.g. monthly $280,000 / weekly $64,615, unchanged since 2020) a system-configurable value rather than hardcoded, to accommodate future Parliament-approved changes | Benefits/Contributions — cross-cutting configurability | attested | `{MoM_Discovery_Session5_NIS_May22_2026.docx, §2.7 Desired Enhancements; Decisions Taken #1}` |
| EXP-039 | Add voucher-status tracking (at NIS / dispatched / on hold) as a database field/UI element so claimants and staff can check status without calling in | Benefits/Contributions — cross-cutting voucher tracking | attested | `{MoM_Discovery_Session5_NIS_May22_2026.docx, §2.7 Desired Enhancements; Decisions Taken #3}` |

### Cluster G — Document digitization & records management

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-040 | Digitize NIS's large physical record set (~5 million copies for the first batch, some 40-50 years old and handwritten) via a defined pipeline: physical prep → scan (~300 DPI) → real-time QC (double-punch, ~99.9% accuracy target) → encrypted staging (AES-256) → metadata indexing + OCR + AI enrichment → packaging (PDF/A, TIFF) → MuleSoft handoff → DMS → Salesforce intake/search | Cross-cutting — Document Digitization | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §6 Document Digitization Approach}` |
| EXP-041 | Establish a chain-of-custody register with designated custodians and security controls for confidential physical records moving between NIS and any external scanning location | Cross-cutting — Records Management | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §6 Document Digitization Approach}` |
| EXP-042 | Select a Document Management System (DMS) product and confirm storage location (on-prem vs. ENet DC) — both open at time of Session 16 | Cross-cutting — Records Management | attested | `{MoM_Discovery_Session16_NIS_June17.docx, §6 Document Digitization Approach}` |
| EXP-043 | Replace today's "Y flag" document-verification practice (a human physically sights the original and files a certified paper copy, with no digital capture) with a digital-capture equivalent | Registration / cross-cutting — Document Verification | inferred | `{01 - Discoveries/Project Artifacts/NIS_Edge_Case_Register (1).xlsx, row "Document verification = original sighted"}` |

### Cluster H — Cross-cutting data quality / contributor lifecycle

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-044 | Support extended/accented character sets in names (Spanish/Portuguese tildes and accents, hyphens, multi-word names) for Brazilian, Venezuelan, Cuban, and Asian contributors — current NIMS truncates these | Cross-cutting — Data Quality | attested | `{NIS_Open_Questions_Register.xlsx / NIS Questions session 2.docx, "Extended Character Support"}` |
| EXP-045 | Provide a mechanism to merge/de-duplicate contributor records where duplicates exist in the system | Cross-cutting — Data Quality | inferred | `{NIS_Scenario_Based_Discovery_Questions.xlsx, scenario "If duplicate contributor records exist in the system, how are they merged?"}` |
| EXP-046 | Provide a defined correction workflow when an employer submits contributions under the wrong NIS number, including who has authority to approve the correction | Contributions / cross-cutting — Data Correction | attested (raised, unanswered) | `{NIS_Open_Questions_Register.xlsx, "Contribution Dispute / Correction"; also NIS_Scenario_Based_Discovery_Questions.xlsx "Data Correction" scenarios}` |
| EXP-047 | Define what happens to an employee's NIS coverage/benefit eligibility if their employer goes bankrupt or ceases trading before paying owed contributions | Contributions / cross-cutting — Employer Risk | attested (raised, unanswered) | `{NIS_Open_Questions_Register.xlsx, "Employer Bankruptcy / Cessation"}` |

### Cluster I — Non-functional requirements (performance, reporting, DR)

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-048 | Confirm peak concurrent user volumes (employers, self-employed, voluntary contributors, staff) for Salesforce capacity planning and Apex governor-limit assessment | Cross-cutting — NFR: Performance | inferred | `{NIS_Open_Questions_Register.xlsx, item N-06 "Peak Concurrent User Volumes"}` |
| EXP-049 | Design for degraded/offline-mode operation at NIS offices with intermittent or mobile-only connectivity (connectivity situation not yet confirmed across the 13-14 local offices) | Cross-cutting — NFR: Infrastructure | attested | `{NIS_Open_Questions_Register.xlsx, item N-07 "Office Connectivity"}` |
| EXP-050 | Define Disaster Recovery / Business Continuity requirements (RTO/RPO) — not discussed beyond a passing mention of "backup" | Cross-cutting — NFR: DR/BCP | attested | `{NIS_Open_Questions_Register.xlsx, item N-08 "Disaster Recovery & BCP"}` |
| EXP-051 | Catalogue and replicate all standard NIMS reports NIS staff currently use (contribution receipts, employer payment history, schedule summaries, error reports, compliance reports) plus all statutory reports generated for government agencies, ILO, and actuarial teams | Cross-cutting — NFR: Reporting | attested | `{NIS_Open_Questions_Register.xlsx, item N-16 "Standard Reports Catalogue"}` |
| EXP-052 | Confirm which external system integrations (GRA for TIN validation, National Registration for ID verification, Deeds Registry for business-registration verification) are in scope for Phase 1 vs. Phase 2 | Cross-cutting — NFR: Integration | attested | `{NIS_Open_Questions_Register.xlsx, item N-13 "External System Integrations"}` |

### Cluster J — Target-state data model (folded in from Excavator gap ledger)

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-053 | Target-state PII data model: migrate current NIMS PII structures to a Salesforce Public Sector Solutions (PSS) object model plus a PostgreSQL persistence layer — routed by the Excavator out of the as-is graph as forward-looking design content within an otherwise as-is document | Cross-cutting — Data Model (to-be) | inferred (Excavator characterization, not independently re-read by the Listener) | `{outputs/cross-cutting/02_gap_ledger.md, item 4 "Mixed-mode document — only part used as as-is", citing NIS - PII Data Model.docx, Parts 2-3}` |

### Cluster K — Workshop transcripts (scoped re-run: `NIS Workshop Docs/Transcripts`)

Five files, previously wrongly excluded (see "Scoped re-run note" above), now read: `Summary.docx`
(an independently-authored "Current State Assessment" write-up) and `Transcript 1.docx`–`Transcript
4.docx` (raw Teams transcripts of two discovery workshop sessions — a Benefits/coupon walkthrough,
duplicated verbatim across `Transcript 1.docx`/`Transcript 2.docx`, and a data-flow/debt-management
Q&A, duplicated verbatim across `Transcript 3.docx`/`Transcript 4.docx`; each pair appears to be two
recordings of the same session rather than two distinct sessions).

`Summary.docx` corroborates — almost verbatim, section for section — the same pain points already
captured as EXP-001 through EXP-010 (manual paper-based registration, partially-automated benefits
processing, manual triplicate coupon books at "50-60 coupons every day," manually signed/mailed
vouchers, structural data limitations, an immature Debt Management unit, manual single-channel
communication, and inconsistently-enforced security controls). It is cited here as an independent
corroborating source rather than re-stated as new expectation rows, to avoid padding the table with
duplicate content already attested by `Challenges - Answered.docx`.

The two transcript pairs surface concrete, previously-uncaptured detail folded in below as EXP-054
through EXP-058.

| id | expectation | journey | attested? | {file, locator} |
|---|---|---|---|---|
| EXP-054 | Widen the voucher/payee-name capture so full legal names, "also known as" aliases, and full company names are retained without abbreviation — the current voucher's limited name field forces staff to truncate names (e.g. "John Finance Limited" → "JFL," or a person's name to a single initial), and "certain banks... won't accept it," causing rejected payments | Benefits/Contributions — Voucher & Payment (extends EXP-006/EXP-007) | attested | `{07 - Support Files/NIS Workshop Docs/Transcripts/Transcript 1.docx (verbatim duplicate: Transcript 2.docx), Benefits Officer & Reynold Sebastian exchange, ~1:48:38-1:50:54}` |
| EXP-055 | Track, per spectacle-benefit entitlement cycle, whether a claimant's prior use was via a "claim" or a "coupon" (both draw on the same two-year entitlement) — today staff must manually check claim history, and the current system can issue a full-value coupon in error when a claimant is only entitled to a repairs-only value within an active two-year window, i.e. a real cited overpayment risk | Benefits — Coupon Management (extends EXP-005) | attested | `{Transcript 1.docx (verbatim duplicate: Transcript 2.docx), Benefits Officer, ~1:51:07-1:53:46}` |
| EXP-056 | Let claimants check, online, not only voucher status (at NIS / posted / dispatched) but also the status of any outstanding "query" against a claim — what the query is and what document is needed to resolve it — so they are not "wasting time coming here" for a voucher that is already posted or a claim with an unresolved exception | Benefits/Contributions — Voucher & Payment / Self-Service Status (extends EXP-006/EXP-039) | attested | `{Transcript 1.docx (verbatim duplicate: Transcript 2.docx), Benefits Officer, ~1:55:44-1:57:16}` |
| EXP-057 | Produce a current-state, end-to-end data-flow map for registration, contributions, and benefits — where data is stored, what interfaces exist to the bank, and where "man-in-the-middle" manual handoffs occur — explicitly requested by the delivery team as the input needed to design the target-state data/system architecture diagram | Cross-cutting — Data Architecture (extends EXP-011/EXP-015) | attested | `{07 - Support Files/NIS Workshop Docs/Transcripts/Transcript 3.docx (verbatim duplicate: Transcript 4.docx), Reynold Sebastian, ~0:03-1:32}` |
| EXP-058 | Formalize and hand over NIS's existing debt-determination eligibility rules and procedure documentation for the Debt Management unit (categories cited: self-employed persons, employers, with outstanding contributions) so they can be codified as system-enforced rules rather than a manual, undocumented-to-the-delivery-team determination — NIS staff confirmed a manual/procedure exists but had not yet shared it as of this session | Debt Management (extends EXP-008) | attested | `{Transcript 3.docx (verbatim duplicate: Transcript 4.docx), Training Manager / Computer Operations Manager / Reynold Sebastian exchange, ~1:51:07-1:54:08}` |

**Note on completeness.** This is a representative sample of the ~85 rows / ~330 files the registry
tags `intent`/`cross-cutting` — prioritizing the discovery-Q&A artifacts (small, dense, entirely
in scope), two Discovery Session MoMs chosen specifically for program-wide subject matter
(Integration/Database Architecture; Finance, Digitization & Audit), and (this scoped re-run) the
five genuine `NIS Workshop Docs/Transcripts` files that a prior scope error had wrongly excluded.
The remaining 15 Discovery Session transcripts and 12 MoM files, plus the screen-design, wireframe,
and BMAD-tool artifacts flagged `REVIEW` in the registry, were not opened this pass — if the Arbiter
or a later capability slice needs additional cross-cutting intent coverage, a further scoped
Listener re-run can open the remainder.

---

## 2. External signal

All rows below were fetched **directly for this pass** from NIS Guyana's own live website
(`nis.org.gy`) — independently of the Scout's `00_context.md`, which is orientation only and is
never itself cited as a source. No third-party news, blog, forum, or aggregator content was used.
Capture date for every row: **2026-07-08**. This scoped re-run's five newly-read files were internal
workshop transcripts and did not surface any additional NIS-published external signal; no new rows
were added here.

| id | signal (current-system issue) | corroborates (intent id, if any) | {url} | capture date |
|---|---|---|---|---|
| SIG-001 | NIS's own FAQ states a Disablement Benefit claim cannot proceed without the employer submitting the IB1 accident/earnings statement form — "nothing can be done" without it, i.e. an employer-side manual-document dependency blocks claims | none in this cross-cutting set (benefits-capability relevant) | `{https://www.nis.org.gy/faq}` | 2026-07-08 |
| SIG-002 | NIS's FAQ states Invalidity Benefit recipients cannot access Medical Care unless they separately register with the NIS Medical Section — a manual, disconnected cross-registration step between benefit types | none in this cross-cutting set (benefits-capability relevant) | `{https://www.nis.org.gy/faq}` | 2026-07-08 |
| SIG-003 | NIS's FAQ states pensioners must periodically submit life certificates, and "new books are only prepared and issued upon submission" — a manual, paper-cycle renewal process | EXP-013 (biometric "proof of life" wish-list explicitly motivated by this same life-certificate/signature friction) | `{https://www.nis.org.gy/faq}` | 2026-07-08 |
| SIG-004 | NIS's FAQ states a lost/damaged/destroyed NIS Card requires an office visit and a fee (GYD $200, free only for pensioners) to replace | corroborates the open "NIS Card Replacement Details" item underlying EXP-006's voucher/self-service framing (fee, documents, processing time, and replacement cap were all confirmed as unanswered in the internal Open Questions Register) | `{https://www.nis.org.gy/faq}` | 2026-07-08 |
| SIG-005 | NIS's FAQ states an employee whose contributions were deducted past age 60 must personally identify the error and claim a refund — no proactive system-side detection is described | EXP-046 / EXP-045 (data-correction and duplicate/erroneous-record handling expectations) | `{https://www.nis.org.gy/faq}` | 2026-07-08 |
| SIG-006 | NIS's 47th Anniversary Address states a specific widow's death-benefit claim "is still at the out of town office in Berbice. Three years later it is still in the Local Office" — cited by NIS itself as a service failure | EXP-056 (self-service query/status visibility, extended in this re-run) as well as EXP-006 | `{https://www.nis.org.gy/47th_anniversary_address}` | 2026-07-08 |
| SIG-007 | NIS's 47th Anniversary Address states a pensioner's contribution-record error (781 contributions recorded but a grant paid instead of a pension) remains uncorrected despite a written request | EXP-046 (contribution-record dispute/correction workflow, currently "Open" in the internal register) | `{https://www.nis.org.gy/47th_anniversary_address}` | 2026-07-08 |
| SIG-008 | NIS's 47th Anniversary Address states only about 50% of pensioners visiting the Pension Section were aware they could receive pensions by direct bank transfer, and sets a goal of 90% direct-deposit enrollment | EXP-009 (automated multi-channel communication / transparency vision) | `{https://www.nis.org.gy/47th_anniversary_address}` | 2026-07-08 |
| SIG-009 | NIS's 47th Anniversary Address states reduced-paper-usage progress (a 27% cut in the printed-stationery budget, with a further 50% reduction hoped for) and a goal of providing email/computers to all staff toward "a more digital environment and less paper" | EXP-001 / EXP-002 (paper-to-digital registration and workflow vision) | `{https://www.nis.org.gy/47th_anniversary_address}` | 2026-07-08 |
| SIG-010 | NIS's own Contact Us page lists 14 local offices plus a Georgetown head office, telephone numbers per office, and two online systems (a login-based Contributions Check and `esched.nis.org.gy` electronic schedule submission) — but lists **no email address and no live-chat channel** on that page, despite the homepage separately referencing a "live chat platform" | EXP-030 / EXP-032 (notification-channel and email-gateway configuration items, currently unresolved in the internal register) | `{https://www.nis.org.gy/contact_us}` | 2026-07-08 |
| SIG-011 | NIS's own Contact Us page shows a Mobile Money payment option displayed for contributors, corroborating that MMG is an existing, live self-employed payment channel that the new system must integrate with (not a hypothetical future channel) | EXP-034 (MMG batch-file auto-import / API investigation) | `{https://www.nis.org.gy/contact_us}` | 2026-07-08 |

---

## GATE — AWAITING HUMAN REVIEW

**Counts:** **58 intent items** (`EXP-001`–`EXP-058`, five more than the previously-gated 53 — `EXP-
054`–`EXP-058` are new in this scoped re-run — plus EXP-053 folded in from the Excavator's gap
ledger rather than independently re-read) drawn from 11 internal discovery-intent documents
(`Challenges - Answered.docx` / duplicate `NIS Paint Points solutions.docx`, `NIS Questions session
2.docx` / `NIS_Open_Questions_Register.xlsx`, `NIS_Scenario_Based_Discovery_Questions.xlsx`, `NIS
Discovery Session - Questionnaire.xlsx`, `NIS_Edge_Case_Register (1).xlsx`,
`MoM_Discovery_Session5_NIS_May22_2026.docx`, `MoM_Discovery_Session16_NIS_June17.docx`, and — new
this pass — `NIS Workshop Docs/Transcripts/Summary.docx`, `Transcript 1.docx`–`Transcript 4.docx`),
clustered into eleven candidate journeys/capability areas (the original ten, plus this pass's new
**Cluster K — Workshop transcripts**). **11 external signals** (`SIG-001`–`SIG-011`, unchanged by
this pass — the five newly-read files were internal workshop transcripts and produced no additional
NIS-published external signal), every one fetched directly from NIS Guyana's own live public website
(`nis.org.gy` — FAQ, 47th Anniversary Address, Contact Us page) on 2026-07-08, tagged `mode:
external-signal`, `tier: review`, `attested-to-source-as-of-date`; **no third-party news, blog,
forum, or aggregator source was used anywhere in this pass or the prior one.**

**This scoped re-run closes the Workshop-Docs-Transcripts scope gap** flagged in the first Listener
pass's own gate item 1: the original exclusion of the entire `07 - Support Files/NIS Workshop
Docs/*` folder (including its `Transcripts` subfolder) was broader than the human's actual approved
exclusion of four named sales/proposal files (`outputs/00_source_registry.md`, Human Gate Decisions,
item 1). The five `Transcripts` files are registry-classified genuine discovery `intent` content and
have now been read; their expectations are folded in as EXP-054–EXP-058 (Cluster K) above, with
`Summary.docx` noted as a corroborating-but-duplicate source of the already-captured Cluster A items
rather than re-stated as new rows.

**What needs review:**
1. Confirm this corrected reading of the Human Gate Decision (four named sales/proposal files
   excluded, `Transcripts` subfolder in scope) is itself now right — if any further correction is
   needed, that is another scoped Listener re-run.
2. This remains a **sample**, not an exhaustive read, of the 31 Discovery Session transcripts/MoM
   files tagged cross-cutting — confirm the two MoM sessions selected (Integration/Database
   Architecture; Finance, Digitization & Audit) plus the five newly-added workshop transcripts are
   adequate, or direct a wider re-run.
3. EXP-053 (PII data model to-be) was folded in from the Excavator's own gap-ledger characterization
   rather than independently re-read by the Listener — flag if independent verification is wanted
   before this reaches the Arbiter.
4. EXP-054–EXP-058 are drawn from raw, unedited Teams auto-transcripts (informal speech, occasional
   transcription noise) rather than a polished discovery document — confirm the attested paraphrase
   in each row fairly represents what the speaker meant before this reaches the Arbiter.
5. Every `external-signal` row is `tier: review` per the guardrail — none may be auto-carried; the
   Arbiter must hand-review each one, and any corroboration noted above is a lead for that review,
   not a conclusion.
6. No expectation or signal in this file has been merged into as-is fact or promoted to a to-be
   decision — both sections remain inputs only.

**Summary:** This scoped re-run read the five previously-wrongly-excluded files under `07 - Support
Files/NIS Workshop Docs/Transcripts/` (a "Current State Assessment" summary plus two duplicated
discovery-workshop transcript pairs covering Benefits/coupon processing and data-flow/debt-
management discussion) and folded five new, previously-uncaptured expectation items (EXP-054–
EXP-058, Cluster K) into the existing 53-item intent table, while noting the `Summary.docx` content
as a corroborating duplicate of Cluster A rather than padding the table with restated rows. The
external-signal section is unchanged (11 items, all `tier: review`, all from NIS's own public
channels). Both streams remain held apart from the certified as-is graph and from each other, and
are ready for Arbiter review; the pipeline should not proceed past this gate until a human confirms
the corrected scope and the new items above.
