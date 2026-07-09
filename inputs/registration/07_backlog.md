# Backlog -- Registration

**Generated from `outputs/registration/06_tobe.json` (architect-approved).**

## Mapping Methodology

This backlog follows the standing convention: **capability -> epic**, **process -> feature**, **step -> story**, **touchpoint -> UX story**, **business rule -> acceptance criterion**. Unlike `cross-cutting` (whose `06_tobe.json` models each journey interaction as a single touchpoint node with no separate step node), the `registration` graph carries **real, explicit `step` sub-nodes** on three processes (`P_REG_ACCOUNT`, `P_ER_SUBMIT`, `P_VC_SUBMIT` -- each with actor/system/input/output/rules). Those steps map literally to **Stories**. Every touchpoint (all 18, including the four system-initiated notification touchpoints) maps to a **UX story** -- the channel/experience side of the interaction, carrying its own provenance. The remaining eight processes carry no explicit step sub-node in the graph; for those, the process description itself is the unit of work and only the UX story (from its triggering touchpoint, where one exists) is generated -- noted explicitly below rather than invented.

**Totals:** 8 epics, 11 features, 5 step-derived stories, 18 touchpoint-derived UX stories, 30 acceptance criteria.

## EPIC-C_ACCOUNT -- Self-service account creation & portal access

*Domain:* Registration (line of business) &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* REG-SYS-1/REG-01/BM-01A

Create and authenticate portal accounts for insured persons and employers (REG-SYS-1; REG-FRM-6..9), with bot/abuse mitigation on both create-account forms (REG-01). Authentication itself reuses the cross-cutting whole-of-government auth layer (BM-01A) — no bespoke NIS login is modelled here.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry REG-SYS-1/REG-PROC-9/10/REG-FRM-6..9; new-from-standard REG-01; reuse BM-01A | 05_decision_log.md | 2a REG-SYS-1/REG-FRM-6..9; §1 REG-PROC-9/10; 2d REG-01; 2d-x BM-01A |


### FEAT-P_REG_ACCOUNT -- Create portal account & authenticate

*Kind:* journey &nbsp;·&nbsp; *System:* portal &nbsp;·&nbsp; *Trigger:* User action — create account / sign in &nbsp;·&nbsp; *Trace:* REG-SYS-1/REG-01/BM-01A

Certified account-creation/login flows (REG-PROC-9/10; screens REG-FRM-6..9 on REG-SYS-1) with bot/abuse mitigation added to both create-account forms (REG-01). Authentication reuses the shared whole-of-government auth layer (BM-01A). The provisional esched.nis.org.gy domain (G-5) and the placeholder portal form codes (G-6) are NOT asserted here.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry REG-PROC-9/10, REG-FRM-6..9, REG-SYS-1; new-from-standard REG-01; reuse BM-01A | 05_decision_log.md | §1 REG-PROC-9/10; 2a REG-FRM-6..9/REG-SYS-1; 2d REG-01; 2d-x BM-01A; 2e G-5/G-6 |


**Stories (from process steps):**

| Story ID | Step | Actor | System | Input | Output | Provenance decision |
|---|---|---|---|---|---|---|
| STORY-P_REG_ACCOUNT-1 | Authenticate via shared government login | Applicant | authgw | Credentials | SSO token | carry REG-PROC-9/10, REG-FRM-6..9, REG-SYS-1; new-from-standard REG-01; reuse BM-01A |
| STORY-P_REG_ACCOUNT-2 | Create IP / ER portal account | Applicant | portal | Account details | Account created | carry REG-PROC-9/10, REG-FRM-6..9, REG-SYS-1; new-from-standard REG-01; reuse BM-01A |

**UX Stories (from triggering touchpoints):**

| UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|
| UX-T-EE1 | T-EE1 -- Create insured-person account & sign in | J-EE (Employed Person) | user | Self-service portal | Employed person creates a portal account (IP create-account screen REG-FRM-6, incl. NIS Number format A1234567, DOB YYYY/MM/DD, CAPTCHA) and authenticates via the shared whole-of-government login (BM-01A). | carry REG-FRM-6/REG-FRM-7/REG-SYS-1; reuse BM-01A |
| UX-T-ER1 | T-ER1 -- Create employer account & sign in | J-ER (Employer) | user | Self-service portal | Employer creates a portal account (ER create-account screen, REG-FRM-8) and authenticates via the shared whole-of-government login (BM-01A). Bot/abuse mitigation (REG-01) is added to the ER form, closing the as-is asymmetry where the insured-person form (REG-FRM-6) has a CAPTCHA and the employer form does not. | carry REG-FRM-8, REG-SYS-1; new-from-standard REG-01; reuse BM-01A |
| UX-T-SE1 | T-SE1 -- Create account & sign in | J-SE (Self-Employed Person) | user | Self-service portal | Self-employed applicant creates a portal account and authenticates via the shared whole-of-government login (BM-01A). Remote/hinterland applicants are served through the assisted-digital / offline-parity channel (BM-12). | carry REG-SYS-1; reuse BM-01A, BM-12 (REG-EXP-027/056 fold-in) |
| UX-T-VC1 | T-VC1 -- Sign in as an existing NIS holder | J-VC (Voluntary Contributor) | user | Self-service portal | Voluntary-contributor registration appears ONLY for existing NIS-number holders and never on the first-time/new-user flow (REG-EXP-040). Authentication reuses the shared whole-of-government login (BM-01A). | new-from-intent REG-EXP-040; reuse BM-01A |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Step | Acceptance criterion |
|---|---|---|---|---|
| AC-P_REG_ACCOUNT-1 | REG-FRM-6/REG-FRM-8 | validation | (process-level) | IP 'Create new account' captures Username / E-mail / Password / Confirm / Full Name / DOB (YYYY/MM/DD) / Mother's Maiden Name / Place of Birth / Current Location (country dropdown) / NIS Number (format A1234567) / Self-Employed (Yes/No, default No) + CAPTCHA; ER 'Create new account' captures Employer Registration Number / E-mail / Password / Confirm / Business Name / Address / Contact Person / Telephone / Position. |
| AC-P_REG_ACCOUNT-2 | REG-01 | validation | (process-level) | Apply bot/abuse mitigation (CAPTCHA, rate-limiting and/or risk-based challenge) to BOTH create-account forms — closing the certified as-is asymmetry where the employer form (REG-FRM-8) has no CAPTCHA while the insured-person form (REG-FRM-6) does. |
| AC-P_REG_ACCOUNT-3 | BM-01A/REG-01 | policy | Authenticate via shared government login | Portal authentication uses the shared, Keycloak-based whole-of-government auth layer (cross-cutting BM-01A); registration builds no bespoke NIS login/SSO. REG-01 is a separate pre-authentication abuse control, not an identity system. |

## EPIC-C_EMPLOYER_REG -- Employer registration & Employer-Number issuance

*Domain:* Registration (line of business) &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* REG-02/REG-PROC-6/REG-03

Register an employer end-to-end online (REG-02) — the certified paper R400F1 flow (REG-PROC-2/6) extended to a full digital transaction — with electronic TIN/Business-Registration verification (REG-03 → BM-02) and a new Trade Name field (REG-EXP-060).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-02; new-from-standard REG-03; carry REG-PROC-2/6, REG-BR-2 | 05_decision_log.md | 2d REG-02/REG-03; §1 REG-PROC-2/6; 2a REG-BR-2; 2f REG-EXP-060 |


### FEAT-P_ER_SUBMIT -- Submit & validate employer registration

*Kind:* journey &nbsp;·&nbsp; *System:* core &nbsp;·&nbsp; *Trigger:* User action — submit employer registration &nbsp;·&nbsp; *Trace:* REG-02/REG-03/REG-BR-2

Extend the certified paper R400F1 flow (REG-PROC-2/6) to a full online registration transaction (REG-02), capturing the new Trade Name field (REG-EXP-060), verifying TIN and Business Registration electronically (REG-03 → BM-02), and uploading/flagging the required documents (REG-BR-2 / REG-07). Opens a registration case.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-02/REG-EXP-060; new-from-standard REG-03/REG-07; carry REG-PROC-6/REG-BR-2 | 05_decision_log.md | 2d REG-02/REG-03/REG-07; 2f REG-EXP-060; §1 REG-PROC-6; 2a REG-BR-2 |


**Stories (from process steps):**

| Story ID | Step | Actor | System | Input | Output | Provenance decision |
|---|---|---|---|---|---|---|
| STORY-P_ER_SUBMIT-1 | Verify TIN & Business Registration electronically | System | interop | TIN, Business Registration number | Verified identifiers | new-from-intent REG-02/REG-EXP-060; new-from-standard REG-03/REG-07; carry REG-PROC-6/REG-BR-2 |
| STORY-P_ER_SUBMIT-2 | Upload & verification-flag required documents | Applicant | core | Document scans | Verification-flagged documents | new-from-intent REG-02/REG-EXP-060; new-from-standard REG-03/REG-07; carry REG-PROC-6/REG-BR-2 |

**UX Stories (from triggering touchpoints):**

| UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|
| UX-T-ER2 | T-ER2 -- Submit employer registration online | J-ER (Employer) | user | Self-service portal | Employer completes the R400F1 R1 registration online (REG-02), with a new Trade Name field (REG-EXP-060); TIN and Business Registration/Incorporation certificate are verified electronically via the interoperability layer (REG-03 → BM-02) instead of attaching paper; required documents (REG-BR-2) are uploaded and verification-flagged (REG-07). | new-from-intent REG-02, REG-EXP-060; new-from-standard REG-03/REG-07; carry REG-PROC-6/REG-BR-2 |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Step | Acceptance criterion |
|---|---|---|---|---|
| AC-P_ER_SUBMIT-1 | REG-02 | policy | (process-level) | The self-service portal is extended from account-creation-only to completing the employer registration transaction online, so an Employer Registration Number can be requested and issued digitally rather than 100% on paper (REG-EXP-001/064). |
| AC-P_ER_SUBMIT-2 | REG-EXP-060 | validation | (process-level) | Add a 'Trade Name' field to the employer registration form (explicit change request, REG-EXP-060). |
| AC-P_ER_SUBMIT-3 | REG-BR-2 | validation | (process-level) | Required documents per registration type (TIN certificate, Business Registration/Incorporation certificate, ID, birth certificate) form the administrative gate (REG-BR-2). |
| AC-P_ER_SUBMIT-4 | REG-03/BM-02 | validation | Verify TIN & Business Registration electronically | Verify the TIN and Business Registration/Incorporation certificate electronically via the cross-cutting once-only interoperability layer (BM-02) at R400F1 submission, instead of attaching paper certificates. REG-03 is the registration-specific instantiation of BM-02 (folded, not a separate capability). |
| AC-P_ER_SUBMIT-5 | REG-07 | validation | Upload & verification-flag required documents | Digital-upload-plus-verification-flag replaces the manual 'Y-flag' original-sighting practice, scored against an evidence standard (REG-07 / GPG45). |

## EPIC-C_EMPLOYEE_REG -- Employed-person registration & NIS-number issuance

*Domain:* Registration (line of business) &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* REG-02/REG-BR-4/REG-EXP-039

Register an employed person end-to-end online (REG-02; REG-EXP-065), issuing one NIS number for life (REG-EXP-039) via the certified check-digit algorithm (REG-BR-4), and exposing downstream self-service forms (REG-FRM-1/2).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-02, REG-EXP-039; carry REG-PROC-3, REG-BR-4, REG-FRM-1/2 | 05_decision_log.md | 2d REG-02; 2f REG-EXP-039; §1 REG-PROC-3; 2a REG-BR-4/REG-FRM-1/2 |


### FEAT-P_EE_SUBMIT -- Submit employed-person registration & generate NIS number

*Kind:* journey &nbsp;·&nbsp; *System:* core &nbsp;·&nbsp; *Trigger:* User action — submit employed-person registration &nbsp;·&nbsp; *Trace:* REG-02/REG-BR-4/REG-EXP-039/REG-05

Extend the certified insured-person flow (REG-PROC-3) to a full online registration (REG-02; REG-EXP-065). Generate the NIS number via the certified CHK_FOR_UPDATE check-digit algorithm (REG-BR-4), preserve one NIS number per person for life (REG-EXP-039), and run capture-time validation and duplicate detection (REG-05) with an extended-character / alias data model (REG-08).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-02/REG-05/REG-08/REG-EXP-039; carry REG-PROC-3, REG-BR-4 (SME-certified) | 05_decision_log.md | 2d REG-02/REG-05/REG-08; 2f REG-EXP-039; §1 REG-PROC-3; 2a REG-BR-4 |


_No explicit step sub-node for this feature in the graph -- process description is the unit of work; see UX story / acceptance criteria below._

**UX Stories (from triggering touchpoints):**

| UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|
| UX-T-EE2 | T-EE2 -- Submit employed-person registration online | J-EE (Employed Person) | user | Self-service portal | Employed person submits registration online (REG-02, REG-EXP-065). The system generates the NIS number via the certified CHK_FOR_UPDATE check-digit algorithm (REG-BR-4) and preserves one NIS number per person for life (REG-EXP-039); real-time field validation and name+DOB duplicate detection run at capture (REG-05), with extended/accented characters, longer name fields and a searchable alias field (REG-08). | new-from-intent REG-02/REG-05/REG-08/REG-EXP-039; carry REG-PROC-3/REG-BR-4 (SME-certified) |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Step | Acceptance criterion |
|---|---|---|---|---|
| AC-P_EE_SUBMIT-1 | REG-BR-4 | derivation | (process-level) | The NIS number is generated using the certified CHK_FOR_UPDATE (Luhn-style) check-digit algorithm (REG-BR-4, SME-certified, exact match to cross-cutting BR-17). |
| AC-P_EE_SUBMIT-2 | REG-EXP-039 | policy | (process-level) | One NIS number per person for life: a change of registration type (employed → self-employed) UPDATES the existing record's status and never issues a new number; logic must detect an existing person and branch to 'status change' (REG-EXP-039). |
| AC-P_EE_SUBMIT-3 | REG-05 | validation | (process-level) | Enforce field-level validation at capture — live check-digit, documented PICTURE formats (e.g. SSN CHAR X(9), DATE_OF_BIRTH DATE DD-MMM-YYYY), and automated name+DOB duplicate matching flagged before human review (REG-05). Distinct from national biometric de-dup (BM-03, deferred). |
| AC-P_EE_SUBMIT-4 | REG-08 | validation | (process-level) | Support full Unicode/UTF-8 and longer name fields (remove the 20-char surname / 15-char first-name truncation) and a distinct searchable alias/'call name' field (REG-08). |

### FEAT-P_EE_SELFSERVE -- Serve downstream insured-person self-service forms

*Kind:* journey &nbsp;·&nbsp; *System:* portal &nbsp;·&nbsp; *Trigger:* User action — request downstream form &nbsp;·&nbsp; *Trace:* REG-FRM-1/REG-FRM-2/REG-EXP-058

Place the downstream forms an insured person needs over time on the self-service portal — replacement card R400F13 (REG-FRM-1) and change of name/address R400F23A (REG-FRM-2) — as an extension of the existing portal (REG-02, REG-EXP-058).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry REG-FRM-1/REG-FRM-2; new-from-intent REG-02 (REG-EXP-058) | 05_decision_log.md | 2a REG-FRM-1/REG-FRM-2; 2d REG-02; REG-EXP-058 |


_No explicit step sub-node for this feature in the graph -- process description is the unit of work; see UX story / acceptance criteria below._

**UX Stories (from triggering touchpoints):**

| UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|
| UX-T-EE3 | T-EE3 -- Access downstream self-service forms | J-EE (Employed Person) | user | Self-service portal | Registered insured person self-serves the downstream forms they may need over time — replacement card R400F13 (REG-FRM-1) and change of name/address R400F23A (REG-FRM-2) — placed on the portal (REG-02, REG-EXP-058). | carry REG-FRM-1/REG-FRM-2; new-from-intent REG-02 (REG-EXP-058) |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Step | Acceptance criterion |
|---|---|---|---|---|
| AC-P_EE_SELFSERVE-1 | REG-FRM-1/REG-FRM-2/REG-EXP-058 | policy | (process-level) | R400F13 (replacement card) and R400F23A (change of name/address) are offered as self-service forms on the insured person's portal, understood as extending REG-SYS-1 rather than building a new channel (REG-EXP-058). |

## EPIC-C_SELFEMP_REG -- Self-employed registration (compliance-first)

*Domain:* Registration (line of business) &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* REG-PROC-4/REG-EXP-029

Register a self-employed person on the certified flow (REG-PROC-4), modelled so Compliance-Division bona-fide assessment precedes number generation (REG-EXP-029), with new contact fields (REG-EXP-060) and digital-or-print submission (REG-EXP-059). Carries the C100F1A/F200F1 contributions boundary forward (E-28/E-29, G-7).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-EXP-029, REG-02; carry REG-PROC-4 (+E-28/E-29 → G-7) | 05_decision_log.md | 2f REG-EXP-029/060; 2d REG-02; §1 REG-PROC-4; 2e G-7 |


### FEAT-P_SE_SUBMIT -- Submit self-employed registration (compliance-first)

*Kind:* journey &nbsp;·&nbsp; *System:* core &nbsp;·&nbsp; *Trigger:* User action — submit self-employed registration &nbsp;·&nbsp; *Trace:* REG-02/REG-EXP-029/REG-EXP-060

Extend the certified self-employed flow (REG-PROC-4) to online submission (REG-02; digital-or-print per REG-EXP-059), capturing new landline/cell/email fields (REG-EXP-060) and sequenced so Compliance-Division assessment precedes number generation (REG-EXP-029). The C100F1A/F200F1 contributions-boundary reference (E-28/E-29) is carried forward for the contributions slice / Weaver (G-7), not resolved here.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-EXP-029/REG-EXP-060, REG-02; carry REG-PROC-4 (+E-28/E-29 → G-7); reuse BM-12 | 05_decision_log.md | 2f REG-EXP-029/060; 2d REG-02; §1 REG-PROC-4; 2e G-7; 2d-x BM-12 |


_No explicit step sub-node for this feature in the graph -- process description is the unit of work; see UX story / acceptance criteria below._

**UX Stories (from triggering touchpoints):**

| UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|
| UX-T-SE2 | T-SE2 -- Submit self-employed registration (compliance-first) | J-SE (Self-Employed Person) | user | Self-service portal | Self-employed applicant submits registration (REG-02), which is modelled so Compliance-Division bona-fide assessment happens BEFORE any NIS number is generated (REG-EXP-029) — accommodating trades with no registered business. New landline/cell/email fields are captured (REG-EXP-060); forms may be submitted digitally or printed (REG-EXP-059). The C100F1A/F200F1 contributions-boundary reference (E-28/E-29, G-7) is carried forward, not resolved here. | new-from-intent REG-EXP-029/REG-EXP-060, REG-02; carry REG-PROC-4 (+E-28/E-29 → G-7) |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Step | Acceptance criterion |
|---|---|---|---|---|
| AC-P_SE_SUBMIT-1 | REG-EXP-029 | routing | (process-level) | Model the self-employed pathway so Compliance-Division bona-fide assessment happens BEFORE any NIS number is generated — accommodating trades without a registered business (plumber, electrician, roadside vendor) and a private individual acting as employer (e.g. a judge employing a housekeeper) as valid cases (REG-EXP-029). Exact compliance criteria need SME confirmation (REG-EXP-026, deferred). |
| AC-P_SE_SUBMIT-2 | REG-EXP-060 | validation | (process-level) | Add landline, cell-phone and email-address fields to the self-employed registration form (explicit change request, REG-EXP-060). |
| AC-P_SE_SUBMIT-3 | BM-12 | policy | (process-level) | Remote/hinterland and offshore self-employed applicants are served through the cross-cutting assisted-digital / offline-parity channel (BM-12; REG-EXP-027/056), not a registration-specific mechanism. |

### FEAT-P_SE_COMPLIANCE -- Assess self-employed compliance (bona-fide)

*Kind:* journey &nbsp;·&nbsp; *System:* officeapp &nbsp;·&nbsp; *Trigger:* User action — compliance assessment &nbsp;·&nbsp; *Trace:* REG-EXP-029/REG-PROC-4

Compliance Division assesses the self-employed applicant's bona-fide status on the certified flow (REG-PROC-4) before number generation (REG-EXP-029). The assessment criteria, R4A interview data, and rejection criteria still require a dedicated SME session (REG-EXP-026, deferred).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-EXP-029; carry REG-PROC-4 | 05_decision_log.md | 2f REG-EXP-029; §1 REG-PROC-4; REG-EXP-026 (deferred) |


_No explicit step sub-node for this feature in the graph -- process description is the unit of work; see UX story / acceptance criteria below._

**UX Stories (from triggering touchpoints):**

| UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|
| UX-T-OFF3 | T-OFF3 -- Assess self-employed compliance (bona-fide) | J-OFF (Registration Officer / Inspector) | user | Office application | Compliance Division assesses the self-employed applicant's bona-fide status BEFORE any NIS number is generated (REG-EXP-029), on the certified self-employed flow (REG-PROC-4). The exact compliance criteria still need SME confirmation (REG-EXP-026, deferred). | new-from-intent REG-EXP-029; carry REG-PROC-4 |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Step | Acceptance criterion |
|---|---|---|---|---|
| AC-P_SE_COMPLIANCE-1 | REG-EXP-029 | eligibility | (process-level) | A self-employed registration cannot generate a number until Compliance Division confirms bona-fide status (REG-EXP-029). The specific pass/reject criteria are deferred to SME (REG-EXP-026/028/030). |

## EPIC-C_VC_REG -- Voluntary-contributor registration

*Domain:* Registration (line of business) &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* REG-PROC-5/REG-BR-1/REG-EXP-040

Register an existing NIS-number holder as a voluntary contributor on the certified VC flow (REG-PROC-5) with the SME-certified eligibility rule (REG-BR-1) and the flow-placement constraint that the option appears only for existing holders (REG-EXP-040). Eligibility automation reuses the cross-cutting rules engine (BM-05).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry REG-PROC-5, REG-BR-1 (SME-certified); new-from-intent REG-EXP-040; reuse BM-05 | 05_decision_log.md | §1 REG-PROC-5; 2a REG-BR-1; 2f REG-EXP-040; 2d-x BM-05 |


### FEAT-P_VC_SUBMIT -- Submit voluntary-contributor registration & check eligibility

*Kind:* journey &nbsp;·&nbsp; *System:* core &nbsp;·&nbsp; *Trigger:* User action — submit VC registration &nbsp;·&nbsp; *Trace:* REG-BR-1/REG-PROC-5/REG-EXP-040

Register an existing NIS-number holder as a voluntary contributor on the certified VC flow (REG-PROC-5), routed to the General Manager. The VC option appears only for existing holders (REG-EXP-040). The SME-certified eligibility rule (REG-BR-1) is checked; automating the check against contribution history reuses the cross-cutting rules engine (BM-05).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry REG-PROC-5, REG-BR-1 (SME-certified); new-from-intent REG-EXP-040; reuse BM-05 | 05_decision_log.md | §1 REG-PROC-5; 2a REG-BR-1; 2f REG-EXP-040; 2d-x BM-05 |


**Stories (from process steps):**

| Story ID | Step | Actor | System | Input | Output | Provenance decision |
|---|---|---|---|---|---|---|
| STORY-P_VC_SUBMIT-1 | Verify VC eligibility against contribution history | System | rulesengine | Contribution history | Eligibility result | carry REG-PROC-5, REG-BR-1 (SME-certified); new-from-intent REG-EXP-040; reuse BM-05 |

**UX Stories (from triggering touchpoints):**

| UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|
| UX-T-VC2 | T-VC2 -- Submit voluntary-contributor registration | J-VC (Voluntary Contributor) | user | Self-service portal | Existing holder submits VC registration; eligibility (≥100 paid contributions + apply within 1 year, REG-BR-1, SME-certified) is checked — automating this check against contribution history reuses the cross-cutting rules-as-code engine (BM-05, REG-EXP-031). VC registration routes directly to the General Manager per the certified VC flow (REG-PROC-5). | carry REG-PROC-5, REG-BR-1 (SME-certified); reuse BM-05 (REG-EXP-031 fold-in) |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Step | Acceptance criterion |
|---|---|---|---|---|
| AC-P_VC_SUBMIT-1 | REG-BR-1 | eligibility | (process-level) | Voluntary-contributor eligibility: at least 100 paid contributions AND application within 1 year (SME-certified 2026-07-08; corroborates cross-cutting BR-27/BR-28). |
| AC-P_VC_SUBMIT-2 | REG-EXP-040 | policy | (process-level) | The VC registration option appears ONLY for existing NIS-number holders and must NOT appear on the first-time/new-user flow (REG-EXP-040). |
| AC-P_VC_SUBMIT-3 | BM-05/REG-BR-1 | eligibility | Verify VC eligibility against contribution history | Automating the VC-eligibility check (≥100 contributions + 1-year deadline) is the registration-specific instance of cross-cutting rules-as-code (BM-05, REG-EXP-031); today it is a manual paper self-declaration on the R400F1 VC form. Whether it is automated vs manual is confirmed under REG-EXP-031. |

## EPIC-C_REG_APPROVAL -- Registration approval, case-tracking & issuance

*Domain:* Registration (line of business) &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* REG-PROC-7/8/REG-04

Route applications through the certified approval hierarchy (REG-PROC-7) and issue certificates/cards (REG-PROC-8), instrumented with digital case-tracking and SLA/turnaround visibility (REG-04). Case tracking reuses the cross-cutting case-management platform (BM-09); per-stage notifications reuse BM-10.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry REG-PROC-7/8; new-from-intent REG-04; reuse BM-09/BM-10 | 05_decision_log.md | §1 REG-PROC-7/8; 2d REG-04; 2d-x BM-10; REG-EXP-002/044/061 |


### FEAT-P_REG_CASE -- Track registration case & SLA status

*Kind:* journey &nbsp;·&nbsp; *System:* casemgmt &nbsp;·&nbsp; *Trigger:* User action — view / work case &nbsp;·&nbsp; *Trace:* REG-04

Instrument the certified approval hierarchy (REG-PROC-7) with digital case-tracking and SLA/turnaround visibility (REG-04) so an applicant or officer can see where a submitted application sits, rather than the paper file being the only record. Reuses the cross-cutting case-management platform (BM-09). The persona-specific chain designs (REG-EXP-061/062/063) inform this layer but are not composed as firm rules.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent REG-04; carry REG-PROC-7; reuse BM-09 | 05_decision_log.md | 2d REG-04; §1 REG-PROC-7; REG-EXP-002/044/061 |


_No explicit step sub-node for this feature in the graph -- process description is the unit of work; see UX story / acceptance criteria below._

**UX Stories (from triggering touchpoints):**

| UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|
| UX-T-ER3 | T-ER3 -- Track application & SLA status | J-ER (Employer) | user | Self-service portal | Employer sees where the submitted registration currently sits in the approval hierarchy and the turnaround status (REG-04), rather than the paper file being the only record of progress. | new-from-intent REG-04 |
| UX-T-OFF1 | T-OFF1 -- Work registration queue & route through the hierarchy | J-OFF (Registration Officer / Inspector) | user | Office application | Officer works the registration case queue with end-to-end status/SLA visibility (REG-04) and routes each application through the certified approval hierarchy — Inspector (s.31) → Senior Inspector (Georgetown only) → Chief Inspector/Office Manager/Supervisor → Records Officer (REG-PROC-7). | carry REG-PROC-7; new-from-intent REG-04 |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Step | Acceptance criterion |
|---|---|---|---|---|
| AC-P_REG_CASE-1 | REG-04/REG-PROC-7 | policy | (process-level) | Every registration application is tracked as a single case end-to-end with visible status through the certified approval hierarchy — Inspector (s.31) → Senior Inspector (Georgetown only) → Chief Inspector/Office Manager/Supervisor → Records Officer (REG-PROC-7). This instruments the chain; it does not replace the hierarchy (a policy/statutory question out of scope). |
| AC-P_REG_CASE-2 | REG-04/REG-EXP-044 | policy | (process-level) | SLA/turnaround requirements for registration case processing (max business days, escalation on breach) are surfaced where they exist; whether SLAs exist today and who sets them is deferred to SME (REG-EXP-044). |

### FEAT-P_REG_APPROVE -- Approve registration, generate number & issue certificate/card

*Kind:* journey &nbsp;·&nbsp; *System:* core &nbsp;·&nbsp; *Trigger:* User action — officer approves &nbsp;·&nbsp; *Trace:* REG-PROC-8/REG-BR-4/REG-EXP-039/REG-09

On approval through the hierarchy, generate the NIS/Employer number via the certified CHK_FOR_UPDATE algorithm (REG-BR-4), preserving one number per person for life (REG-EXP-039); generate the GM-signed R400F2/R400F6 certificate/card (REG-PROC-8) and issue it as a physical and/or digital verifiable credential (REG-09). Emits the applicant/employer notifications via the cross-cutting notification hub (BM-10).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry REG-PROC-8, REG-BR-4 (SME-certified); new-from-intent REG-EXP-039, REG-09; reuse BM-10 | 05_decision_log.md | §1 REG-PROC-8; 2a REG-BR-4; 2f REG-EXP-039; 2d REG-09; 2d-x BM-10 |


_No explicit step sub-node for this feature in the graph -- process description is the unit of work; see UX story / acceptance criteria below._

**UX Stories (from triggering touchpoints):**

| UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|
| UX-T-OFF4 | T-OFF4 -- Approve, generate number & issue certificate/card | J-OFF (Registration Officer / Inspector) | user | Office application | Records Officer/Supervisor approves; the system generates the NIS/Employer number via the certified CHK_FOR_UPDATE check-digit algorithm (REG-BR-4), preserving one number per person for life (REG-EXP-039); the GM-signed R400F2/R400F6 certificate/card is generated (REG-PROC-8) and issued as a physical and/or digital credential (REG-09). Emits the applicant notifications. | carry REG-PROC-8, REG-BR-4 (SME-certified); new-from-intent REG-EXP-039, REG-09 |

**System-initiated UX stories (notification/status touchpoints emitted by this feature):**

| UX Story ID | Touchpoint | Journey | Description |
|---|---|---|---|
| UX-T-ER4 | T-ER4 -- Registration status & Employer-Number notification | J-ER -- Register my business & get an Employer Number online | System-initiated per-stage notification (received, verified, approved, number issued) and delivery of the GM-signed R400F2 certificate — as a digital certificate where adopted (REG-09). Reuses the cross-cutting notification channel (BM-10). Emitted by the approval process. |
| UX-T-EE4 | T-EE4 -- Status & NIS-number-issued notification | J-EE -- Register as an employed person & get my NIS number | System-initiated per-stage notification and NIS-number-issued confirmation; the employer may also be notified when a new employee's number is issued (REG-EXP-048). Reuses cross-cutting BM-10. Emitted by the approval process. |
| UX-T-SE3 | T-SE3 -- Compliance & registration status notification | J-SE -- Register as self-employed (compliance-first) | System-initiated notification of compliance-assessment outcome and per-stage registration status. Reuses cross-cutting BM-10. Emitted by the approval process. |
| UX-T-VC3 | T-VC3 -- VC eligibility / GM-decision notification | J-VC -- Register as a Voluntary Contributor | System-initiated notification of the eligibility outcome and the General Manager's decision. Reuses cross-cutting BM-10. Emitted by the approval process. |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Step | Acceptance criterion |
|---|---|---|---|---|
| AC-P_REG_APPROVE-1 | REG-BR-4 | derivation | (process-level) | Generate the NIS/Employer number with the certified CHK_FOR_UPDATE check-digit algorithm (REG-BR-4, SME-certified). |
| AC-P_REG_APPROVE-2 | REG-PROC-8 | policy | (process-level) | The R400F2 letter encloses R400F5/R400F5A and per-employee R400F4, and issues R400F6 cards; the certificate is GM-signed (REG-PROC-8). Existence of R400F5/F5A/F6 is carried; their field/layout content is unsourced (G-4). |
| AC-P_REG_APPROVE-3 | REG-09 | policy | (process-level) | Issue the NIS credential as a physical card and/or a digital NIS card / verifiable digital certificate (QR-PDF or W3C VC) via email/portal (REG-09). Whether digital replaces or supplements the physical card, and its legal weight, is a policy decision (REG-EXP-045); the physical card layout is unsourced (G-1). |

## EPIC-C_REG_DATA -- Registration data model, capture-time validation & reference data

*Domain:* Registration data & documents &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* REG-05/REG-06/REG-08/BM-07

The registration data model (18 legacy IP_*/ER_* schemas REG-DE-13..30, image-verified) with capture-time validation (check-digit, PICTURE formats, name+DOB / business-name+owner duplicate matching — REG-05), governed reference data (ISO 3166 for countries + the 11 lookup tables — REG-06), and an extended-character / longer-name / alias data model (REG-08). Reuses the cross-cutting MDM canonical model (BM-07) and the RBAC access matrix (BM-08 / REG-DE-12).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry REG-DE-13..30, REG-BR-3/5; new-from-intent REG-05/REG-08; new-from-standard REG-06; reuse BM-07/BM-08 | 05_decision_log.md | §1 REG-DE-13..30/REG-BR-3/5; 2a REG-DE-1..12; 2d REG-05/REG-06/REG-08; 2d-x BM-07/BM-08 |


### FEAT-P_REG_DATA_GOV -- Govern registration reference data & capture validation

*Kind:* independent &nbsp;·&nbsp; *System:* mdm &nbsp;·&nbsp; *Trigger:* Scheduled / governance action &nbsp;·&nbsp; *Trace:* REG-05/REG-06/REG-08/BM-07

Govern the registration reference/lookup tables (REG-DE-1..11) — adopt ISO 3166 for countries and a governed, versioned reference-data model (REG-06) — and define the capture-time validation rules (REG-05) and the extended-character / alias data model (REG-08) enforced by the submission processes. Reuses the cross-cutting MDM canonical model (BM-07). Row content of the 11 tables is unsourced (G-3); the RBAC grant cells are unsourced (G-2).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry REG-DE-1..30, REG-BR-3/5; new-from-standard REG-06; new-from-intent REG-05/REG-08; reuse BM-07 | 05_decision_log.md | 2a REG-DE-1..12; §1 REG-DE-13..30/REG-BR-3/5; 2d REG-05/REG-06/REG-08; 2d-x BM-07; 2e G-2/G-3 |


_No explicit step sub-node for this feature in the graph -- process description is the unit of work; see UX story / acceptance criteria below._

_No triggering or emitted touchpoint for this feature -- back-office/governance deliverable; no UX story generated from the graph._

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Step | Acceptance criterion |
|---|---|---|---|---|
| AC-P_REG_DATA_GOV-1 | REG-06 | policy | (process-level) | Adopt recognised code-list standards where they exist (ISO 3166-1 for COUNTRIES-TXT first) and move the 11 flat-.TXT lookup tables (REG-DE-1..11) to a governed, versioned reference-data model. The 10 Guyana/NIS-specific tables need their own governance model. Row content is unsourced (G-3). |
| AC-P_REG_DATA_GOV-2 | REG-05 | validation | (process-level) | Define capture-time validation for the legacy IP_*/ER_* schemas (REG-DE-13..30): live check-digit (CHK_FOR_UPDATE), PICTURE-format enforcement, and name+DOB / business-name+owner duplicate matching at application time (REG-05). |
| AC-P_REG_DATA_GOV-3 | REG-BR-3/REG-BR-5 | policy | (process-level) | Printed forms carry ISO reference numbers and a revision date (REG-BR-3); the asterisk-index convention documents single and composite indexes on the legacy schemas (REG-BR-5). |

## EPIC-C_REG_DOCS -- Registration document verification & credentials

*Domain:* Registration data & documents &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* REG-BR-2/REG-07/REG-09

Verify required documents per registration type (REG-BR-2), replacing the manual 'Y-flag' sighting with a scored digital-upload-plus-verification-flag equivalent (REG-07 / GPG45), and issue the NIS Social Security Card (REG-FRM-5 / R400F6) as a physical and/or digital verifiable credential (REG-09). Electronic third-party verification reuses BM-02 (REG-03).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry REG-BR-2, REG-FRM-3/4/5 (existence-only); new-from-standard REG-07; new-from-intent REG-09; reuse BM-02 | 05_decision_log.md | 2a REG-BR-2/REG-FRM-3/4/5; 2d REG-07/REG-09/REG-03; REG-EXP-045/054 |


### FEAT-P_REG_DOCVERIFY -- Verify registration documents

*Kind:* journey &nbsp;·&nbsp; *System:* core &nbsp;·&nbsp; *Trigger:* User action — verify documents &nbsp;·&nbsp; *Trace:* REG-BR-2/REG-07/REG-03

Verify the required documents per registration type (REG-BR-2), replacing the manual 'Y-flag' original-sighting practice with a scored digital-upload-plus-verification-flag equivalent (REG-07 / GPG45) — photo ID treated as identity-only, birth certificate as name-verification. Third-party registry verification (TIN, Business Registration) reuses the interoperability layer (REG-03 → BM-02).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry REG-BR-2; new-from-standard REG-07/REG-03 (fold BM-02) | 05_decision_log.md | 2a REG-BR-2; 2d REG-07/REG-03; REG-EXP-054 |


_No explicit step sub-node for this feature in the graph -- process description is the unit of work; see UX story / acceptance criteria below._

**UX Stories (from triggering touchpoints):**

| UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|
| UX-T-OFF2 | T-OFF2 -- Verify submitted documents | J-OFF (Registration Officer / Inspector) | user | Office application | Officer verifies the required documents per registration type (REG-BR-2). The manual 'Y-flag' original-sighting practice is replaced by a digital-upload-plus-verification-flag equivalent scored against an evidence standard (REG-07); TIN and Business Registration are verified electronically via the interoperability layer (REG-03 → BM-02). | carry REG-BR-2; new-from-standard REG-07/REG-03 (fold BM-02) |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Step | Acceptance criterion |
|---|---|---|---|---|
| AC-P_REG_DOCVERIFY-1 | REG-BR-2 | validation | (process-level) | Required documents per registration type (TIN certificate, Business Registration/Incorporation certificate, ID, birth certificate) are the certified administrative gate (REG-BR-2, triple-corroborated). |
| AC-P_REG_DOCVERIFY-2 | REG-07 | validation | (process-level) | Replace the manual 'Y-flag' original-sighting control with a digital-upload-plus-verification-flag equivalent scored against an evidence standard (REG-07 / GOV.UK GPG45); photo ID = identity-only, birth certificate = name-verification. Evidence tiers per document class need architect/SME scoping. |

## GATE -- AWAITING HUMAN REVIEW

This backlog was generated mechanically from `outputs/registration/06_tobe.json` (architect-approved). Review for: (1) the step->story / touchpoint->UX-story mapping, faithful to the graph's explicit step sub-nodes on P_REG_ACCOUNT/P_ER_SUBMIT/P_VC_SUBMIT and its 18 touchpoint nodes elsewhere; (2) epic/feature/story/UX-story/AC completeness against the 5/5/18/8/11/10/8 node counts in `06_tobe.json` `meta`; (3) that every item's provenance table traces to a decision-log id and source citation. Approve to release for sprint planning, or return with corrections -- corrections to rule/content route back through the decision log.
