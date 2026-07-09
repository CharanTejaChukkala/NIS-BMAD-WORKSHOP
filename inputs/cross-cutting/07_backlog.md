# Backlog -- Cross-Cutting Foundational Spine

**Generated from `outputs/cross-cutting/06_tobe.json` (rebuild r2, architect-approved).**

## Mapping Methodology

This backlog follows the standing convention: **capability -> epic**, **process -> feature**, **step -> story**, **touchpoint -> UX story**, **business rule -> acceptance criterion**. The `06_tobe.json` schema models each journey interaction as a single `touchpoint` node (it carries seq/initiator/channel/description) -- there is no separate `step` node distinct from it. To honor both mappings without inventing a node that does not exist in the graph, each touchpoint that triggers a feature yields **two** backlog items from the same node: a functional **Story** (the backend/process-side step -- what the process must do when this touchpoint fires) and a **UX story** (the channel/experience-side of the same interaction -- what the user sees and does). Both carry the touchpoint's own provenance. Processes with no triggering touchpoint (back-office/system deliverables) yield a feature with acceptance criteria but no story/UX-story pair, noted explicitly below.

**Totals:** 15 epics, 17 features, 21 triggering-touchpoint story/UX-story pairs (from 22 touchpoint nodes total, including system-initiated ones), 37 acceptance criteria.

## EPIC-C_AUTH -- Whole-of-government authentication

*Domain:* Platform foundations &nbsp;·&nbsp; *Reuse tier:* country &nbsp;·&nbsp; *Trace:* BM-01A

Authenticate NIS digital channels against Guyana's shared, Keycloak-based whole-of-government auth layer (SSO token); no bespoke NIS login. Distinct from biometric identity/de-dup (BM-03, deferred).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-standard BM-01A | 05_decision_log.md | 2d BM-01A |

### FEAT-P_AUTH -- Authenticate via shared government login

*Kind:* journey &nbsp;·&nbsp; *System:* authgw &nbsp;·&nbsp; *Trigger:* User action — sign in &nbsp;·&nbsp; *Trace:* BM-01A

Authenticate the user against Guyana's shared, Keycloak-based whole-of-government authentication layer; integrate with the shared token, do not build a bespoke NIS login.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-standard BM-01A | 05_decision_log.md | 2d BM-01A |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T1 | UX-T1 | T1 -- Authenticate via shared government login | J1 (Insured Contributor) | user | Self-service portal | User signs in through Guyana's shared, Keycloak-based whole-of-government authentication layer (SSO token), not a bespoke NIS login. | new-from-standard BM-01A |
| STORY-T5 | UX-T5 | T5 -- Authenticate via shared government login | J2 (Employer) | user | Self-service portal | Employer signs in via the shared whole-of-government authentication layer (BM-01A). | new-from-standard BM-01A |
| STORY-T21 | UX-T21 | T21 -- Authenticate via shared government login | J8 (Beneficiary / Pensioner) | user | Self-service portal | Beneficiary/pensioner signs in through Guyana's shared, Keycloak-based whole-of-government authentication layer (SSO token), not a bespoke NIS login. | new-from-standard BM-01A |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_AUTH-1 | BM-01A | policy | NIS digital channels authenticate against the shared, Keycloak-based whole-of-government authentication layer (a common login/SSO token across participating Guyana government services). NIS does not build a bespoke login/SSO. Does not resolve biometric identity/de-dup (BM-03, deferred). |

## EPIC-C_SELFSERVICE -- Online self-service access

*Domain:* Platform foundations &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* BM-01

Let insured contributors, beneficiaries and employers see and act on their own records, statements and statuses online — no self-service exists anywhere in the 357-node as-is graph.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-01 | 05_decision_log.md | 2d BM-01; EXP-001/006/009/056 |

### FEAT-P_SELFSERVE_STATUS -- Serve record, statement & status online

*Kind:* journey &nbsp;·&nbsp; *System:* portal &nbsp;·&nbsp; *Trigger:* User action — view record &nbsp;·&nbsp; *Trace:* BM-01

Assemble and render the user's own contributions, statements and statuses in the self-service portal (contribution record for the insured contributor; entitlement and claim/voucher status for the beneficiary).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-01, EXP-006/056 | 05_decision_log.md | 2d BM-01; EXP-006/009/056 |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T2 | UX-T2 | T2 -- View contribution statement & gaps | J1 (Insured Contributor) | user | Self-service portal | Read-only view of posted contributions and contribution gaps for the authenticated contributor. | new-from-intent BM-01 |
| STORY-T22 | UX-T22 | T22 -- View benefit entitlement position | J8 (Beneficiary / Pensioner) | user | Self-service portal | Beneficiary sees a single real-time benefit-entitlement position across claim and coupon channels (BM-14) alongside their s.19 benefit types, without an office visit. | new-from-intent BM-14/BM-01; carry BEN-1..8 |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_SELFSERVE_STATUS-1 | BM-01/BM-08 | policy | Users see only their own records; access is scoped to the authenticated identity and to the RBAC policy. |
| AC-P_SELFSERVE_STATUS-2 | EXP-039/056 | policy | Provide self-service status visibility (voucher at NIS / posted / dispatched / on hold; outstanding query + document needed) to remove unnecessary office visits. |

## EPIC-C_INTEROP -- Registry interoperability (once-only)

*Domain:* Platform foundations &nbsp;·&nbsp; *Reuse tier:* country &nbsp;·&nbsp; *Trace:* BM-02

API-based verification against external registries (GRA TIN, Commercial Registry) and internal cross-registration (Medical Section) so the citizen is not the integration layer.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-standard BM-02 | 05_decision_log.md | 2d BM-02; EXP-052; SIG-002 |

### FEAT-P_INTEROP_VERIFY -- Verify external registry data once-only

*Kind:* journey &nbsp;·&nbsp; *System:* interop &nbsp;·&nbsp; *Trigger:* User action — register / verify &nbsp;·&nbsp; *Trace:* BM-02

Verify TIN (GRA) and Business Registration (Commercial Registry) electronically at the point of employer registration; also fix the internal Medical-Section cross-registration slice (SIG-002).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-standard BM-02 | 05_decision_log.md | 2d BM-02; EXP-052; SIG-002 |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T6 | UX-T6 | T6 -- Register business (once-only verified) | J2 (Employer) | user | Self-service portal | Employer registers; TIN and Business Registration are verified electronically via the interoperability layer instead of attaching paper certificates. | new-from-standard BM-02; carry FRM-2 |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_INTEROP_VERIFY-1 | BM-02 | validation | Verify TIN and Business Registration electronically via the interoperability layer instead of requiring an attached paper certificate (once-only data reuse). |
| AC-P_INTEROP_VERIFY-2 | BM-02/SIG-002 | routing | Internal Medical-Section cross-registration is the immediately-actionable slice, independent of the external GRA/Commercial-Registry data-sharing agreement. |

## EPIC-C_MDM -- Master data management & canonical model

*Domain:* Platform foundations &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* BM-07/BM-16

Single governed source of truth for contribution rates and organisational reference data; canonical IP master with TIN folded in; baseline data-flow mapping feeds it. Masters the canonical/reference entities immediately (S-11).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-07, BM-16 | 05_decision_log.md | 2d BM-07/BM-16; EXP-007/011/012/015/057 |

### FEAT-P_MDM_GOVERN -- Govern canonical master data

*Kind:* journey &nbsp;·&nbsp; *System:* mdm &nbsp;·&nbsp; *Trigger:* User action — govern master data &nbsp;·&nbsp; *Trace:* BM-07

Maintain a single governed source of truth for contribution rates and organisational reference data; fold TIN into the IP master record. Canonical/reference entities master here immediately (S-11).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-07 | 05_decision_log.md | 2d BM-07; EXP-007/011/012 |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T19 | UX-T19 | T19 -- Govern master data & entity model | J7 (System Administrator) | user | Office application | Administrator governs the canonical entity model — single source of truth for contribution rates and organisational reference data; TIN folded into the IP master. | new-from-intent BM-07 |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_MDM_GOVERN-1 | BM-07 | derivation | Each reference concept (a contribution rate, the office list) has exactly one canonical, governed master; duplicate legacy representations (e.g. TB_CONTRIB vs LIST_OF_CONTRIBUTION_VALUES) reconcile to it. |
| AC-P_MDM_GOVERN-2 | EXP-012 | policy | TIN is a direct field on the canonical IP master record, eliminating the separate legacy linking file. |

### FEAT-P_ARCH_BASELINE -- Baseline current-state data-flow mapping

*Kind:* independent &nbsp;·&nbsp; *System:* mdm &nbsp;·&nbsp; *Trigger:* Scheduled / discovery deliverable &nbsp;·&nbsp; *Trace:* BM-16

Produce the current-state, end-to-end data-flow map (registration, contributions, benefits incl. bank interfaces and manual handoffs) and the ERD for the ~106 in-use NIMS tables as the prerequisite for target-state design.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-16, EXP-057/015 | 05_decision_log.md | 2d BM-16; EXP-015/057 |

_No triggering touchpoint for this feature -- back-office/system deliverable; no story/UX-story pair generated from the graph._

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_ARCH_BASELINE-1 | BM-16/EXP-057 | policy | A baseline (current-state) data architecture — entity catalogue, application/data matrix, data-flow and lifecycle diagrams — is a documented prerequisite before target-state data architecture is designed (TOGAF ADM Phase C). |

## EPIC-C_RBAC -- Role-based access control & security

*Domain:* Platform foundations &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* BM-08/EXP-024

Populate and enforce an RBAC policy over benefit/contribution data — the as-is REF23 access matrix is empty (zero access-control facts attested) — and govern Internal Audit's full, unrestricted audit-trail access (moved here from analytics per architect gate S-10).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-08 | 05_decision_log.md | 2d BM-08; EXP-010; G-11 |
| new-from-intent EXP-024/026 (audit-trail access, moved from C_ANALYTICS per S-10) | 05_decision_log.md | 2f EXP-024/026; 2d BM-11 |

### FEAT-P_RBAC -- Administer & enforce RBAC and audit-access policy

*Kind:* journey &nbsp;·&nbsp; *System:* authgw &nbsp;·&nbsp; *Trigger:* User action — administer access &nbsp;·&nbsp; *Trace:* BM-08

Populate and enforce the role-based access-control matrix (closing the empty REF23_Security_Access_Matrix) and govern Internal Audit's full audit-trail access; requires the live NIMS RBAC config read out (G-11).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-08 | 05_decision_log.md | 2d BM-08; EXP-010; G-11 |
| new-from-intent EXP-024/026 (audit-trail access, moved from C_ANALYTICS per S-10) | 05_decision_log.md | 2f EXP-024/026; 2d BM-11 |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T20 | UX-T20 | T20 -- Administer RBAC & audit-access policy | J7 (System Administrator) | user | Office application | Administrator populates and enforces the role-based access-control matrix (closing the empty REF23 access matrix) and governs Internal Audit's full audit-trail access (moved here per S-10). | new-from-intent BM-08; EXP-024/026 audit access (S-10) |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_RBAC-1 | BM-08/G-11 | policy | Every access to benefit/contribution data is governed by a populated, enforced RBAC policy; the as-is REF23 access matrix has structure only (zero populated values) — gap G-11 keeps the live-config read-out open. |
| AC-P_RBAC-2 | EXP-024/026 | policy | Internal Audit has full, unrestricted preview access to audit-trail/database-activity information; logs are time-stamped, user-attributed and exportable for investigation. Access is governed as an RBAC policy (moved here from analytics per architect gate S-10). |

## EPIC-C_RULES -- Rules-as-code / configurable statutory rules

*Domain:* Platform foundations &nbsp;·&nbsp; *Reuse tier:* country &nbsp;·&nbsp; *Trace:* BM-05

Computable, machine-readable engine for statutory rates/thresholds/deadlines alongside the legal text — directly answers contradiction C-4 and configurability asks.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-05, EXP-037/038/039 | 05_decision_log.md | 2d BM-05; 2f EXP-037..039; C-4 |

### FEAT-P_RULES_CONFIG -- Configure & publish computable statutory rules

*Kind:* journey &nbsp;·&nbsp; *System:* rulesengine &nbsp;·&nbsp; *Trigger:* User action — configure rule &nbsp;·&nbsp; *Trace:* BM-05

Maintain statutory rates, thresholds, ceilings and deadlines as computable, versioned rules alongside the legal text; every change audit-tracked. Flagship remedy for contradiction C-4.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-05, EXP-037/038/039 | 05_decision_log.md | 2d BM-05; 2f EXP-037..039; C-4 |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T18 | UX-T18 | T18 -- Configure computable statutory rules | J7 (System Administrator) | user | Office application | Administrator maintains configurable rates, ceilings and deadlines as computable rules alongside the legal text, every change audit-tracked. | new-from-intent BM-05, EXP-037/038/039 |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_RULES_CONFIG-1 | EXP-037/BR-3 | policy | The late-payment contribution interest rate (commercial-bank overdraft rate + 1%) is a configurable, audit-tracked value maintained by an administrator, not hardcoded. |
| AC-P_RULES_CONFIG-2 | EXP-038 | policy | Benefit/contribution ceilings (e.g. monthly $280,000 / weekly $64,615, unchanged since 2020) are system-configurable to accommodate future Parliament-approved changes. |
| AC-P_RULES_CONFIG-3 | BM-05/C-4 | derivation | Each operative statutory rate/threshold/deadline is published as a computable, versioned rule alongside its legal text so a divergence like C-4 (14-day statute vs 1-month practice) cannot pass unnoticed. |

## EPIC-C_NOTIFY -- Multi-channel notifications

*Domain:* Platform foundations &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* BM-10

SMS/mobile + email notification of claim/appeal deadlines, receipt confirmation and per-stage status — reduces time-bar risk under either C-4 figure.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-10 | 05_decision_log.md | 2d BM-10; EXP-030/031 |

### FEAT-P_NOTIFY -- Send deadline & status notifications

*Kind:* independent &nbsp;·&nbsp; *System:* notify &nbsp;·&nbsp; *Trigger:* Event / schedule — deadline or status change &nbsp;·&nbsp; *Trace:* BM-10

Push SMS/mobile + email notifications of statutory deadlines, receipt confirmations, per-stage registration status and contribution reminders.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-10, EXP-030/031 | 05_decision_log.md | 2d BM-10; EXP-030/031 |

_No triggering touchpoint for this feature -- back-office/system deliverable; no story/UX-story pair generated from the graph._

**System-initiated UX stories (notification/status touchpoints emitted by this feature):**

| UX Story ID | Touchpoint | Journey | Description |
|---|---|---|---|
| UX-T4 | T4 -- Deadline & status notification | J8 -- View entitlement, claim benefits & track status online | System-initiated reminder of a statutory claim/appeal deadline and receipt/status confirmation. Emitted by the notification process. |
| UX-T8 | T8 -- Contribution / compliance reminder | J2 -- Register & remit via self-service | System-initiated reminder of due or overdue contributions. Emitted by the notification process. |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_NOTIFY-1 | BM-10/EXP-030/031 | policy | Notify at each registration stage (received, verified, approved, NIS number issued) and ahead of statutory claim/appeal/contribution deadlines, with defined fallback if a channel is invalid. (Timing/frequency/opt-out remain an open design decision — EXP-030, deferred.) |

## EPIC-C_ANALYTICS -- Analytics, actuarial & fraud monitoring

*Domain:* Platform foundations &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* BM-11

Continuous data-analytics/actuarial + fraud monitoring between the statutory 5-year reviews, with threshold-based anomaly alerting. (Auditor audit-trail access moved to C_RBAC per architect gate S-10.)

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-11 | 05_decision_log.md | 2d BM-11; EXP-027/008 |

### FEAT-P_ANALYTICS -- Monitor analytics, actuarial & fraud

*Kind:* journey &nbsp;·&nbsp; *System:* analytics &nbsp;·&nbsp; *Trigger:* User action — monitor / review &nbsp;·&nbsp; *Trace:* BM-11

Continuous data-analytics/actuarial + fraud monitoring between the statutory 5-year reviews, with self-service reporting and threshold-based anomaly/fraud alerting. (Internal Audit's audit-trail access grant moved to C_RBAC per S-10; analytics still reads activity to detect anomalies.)

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-11, EXP-027 | 05_decision_log.md | 2d BM-11; EXP-025/027 |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T14 | UX-T14 | T14 -- Review audit trail & monitor analytics | J5 (Internal Auditor) | user | Office application | Auditor self-serves reports and reviews fraud/actuarial dashboards; the time-stamped, user-attributed audit-trail access consumed here is governed by the RBAC policy (moved to C_RBAC per architect gate S-10). | new-from-intent BM-11; audit-trail access via RBAC (EXP-024/026) |

**System-initiated UX stories (notification/status touchpoints emitted by this feature):**

| UX Story ID | Touchpoint | Journey | Description |
|---|---|---|---|
| UX-T15 | T15 -- Anomaly / fraud alert | J5 -- Oversee, monitor & detect anomalies | Threshold-based alert on unusual activity volume or high-privilege data change. Emitted by the analytics process. |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_ANALYTICS-1 | BM-11/EXP-027 | routing | Raise a real-time alert to auditors on threshold-based anomalies (unusual activity volume or data change by high-privilege accounts) rather than relying on after-the-fact access control. |

## EPIC-C_CASE -- Case management & status tracking

*Domain:* Platform foundations &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* BM-09

Single case-based tracking for the statutory claims/appeal cascade end-to-end — targets NIS's own multi-year stuck-case failure mode.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-09 | 05_decision_log.md | 2d BM-09; EXP-003; SIG-006/007 |

### FEAT-P_CASE -- Manage claim / appeal case & status

*Kind:* journey &nbsp;·&nbsp; *System:* casemgmt &nbsp;·&nbsp; *Trigger:* User action — work case &nbsp;·&nbsp; *Trace:* BM-09

Single case-based tracking for the statutory claims/appeal cascade end-to-end, with queue and claimant status visibility.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-09, EXP-003 | 05_decision_log.md | 2d BM-09; EXP-003; SIG-006/007 |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T9 | UX-T9 | T9 -- Work case & status queue | J3 (NIS Officer) | user | Office application | Officer works the claims/appeal case queue with end-to-end status tracking, replacing paper-form handoffs. | new-from-intent BM-09 |
| STORY-T3 | UX-T3 | T3 -- Check claim, voucher & query status | J8 (Beneficiary / Pensioner) | user | Self-service portal | Claimant checks voucher status (at NIS / posted / dispatched / on hold) and any outstanding query on a claim and the document needed to resolve it. | new-from-intent EXP-039 (via BM-09); BM-01 |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_CASE-1 | BM-09/EXP-003 | policy | Every benefit/appeal request is tracked as a single case end-to-end with visible status, targeting the multi-year stuck-case failure mode NIS self-reports (SIG-006/007). |

## EPIC-C_DISPUTE -- Data correction & dispute resolution

*Domain:* Platform foundations &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* BM-15

Tracked, audited correction/dispute workflow with a named decision authority — wrong-NIS-number correction, employer cessation, record merge/de-dup, extended-name support.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-15, EXP-044..047 | 05_decision_log.md | 2d BM-15; 2f EXP-044..047 |

### FEAT-P_DISPUTE -- Resolve data-correction / dispute case

*Kind:* journey &nbsp;·&nbsp; *System:* casemgmt &nbsp;·&nbsp; *Trigger:* User action — correct / dispute &nbsp;·&nbsp; *Trace:* BM-15

Tracked, audited correction/dispute workflow with a named decision authority — wrong-NIS-number correction, employer cessation coverage, record merge/de-dup, and extended/accented name support.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-15, EXP-044..047 | 05_decision_log.md | 2d BM-15; 2f EXP-044..047 |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T10 | UX-T10 | T10 -- Correct record / resolve dispute | J3 (NIS Officer) | user | Office application | Officer applies a data correction or works a dispute case (wrong NIS number, employer cessation, de-dup) with a named authority and full audit trail. | new-from-intent BM-15, EXP-044..047 |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_DISPUTE-1 | EXP-044 | validation | Support extended/accented character sets in names (tildes, accents, hyphens, multi-word); do not truncate. |
| AC-P_DISPUTE-2 | BM-15/EXP-045/046/047 | policy | Correction/dispute cases (wrong NIS number, duplicate records, employer cessation) are tracked with a named correction authority and a full audit trail. (Who holds authority for EXP-046/047 needs an SME decision — deferred.) |

## EPIC-C_PAYDATA -- Payment-data integrity & entitlement view

*Domain:* Platform foundations &nbsp;·&nbsp; *Reuse tier:* core &nbsp;·&nbsp; *Trace:* BM-13/BM-14

Non-truncating structured payee-name standard (ISO 20022 lesson) plus a single real-time entitlement view across claim + coupon channels checked at issuance.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-standard BM-13; new-from-intent BM-14 | 05_decision_log.md | 2d BM-13/BM-14; EXP-054/055 |

### FEAT-P_PAYEE_CAPTURE -- Capture payee & payment data

*Kind:* journey &nbsp;·&nbsp; *System:* core &nbsp;·&nbsp; *Trigger:* User action — capture payee / issue voucher &nbsp;·&nbsp; *Trace:* BM-13

Capture full, non-truncating payee/company names for voucher/payment; track voucher status.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-standard BM-13, EXP-054/039 | 05_decision_log.md | 2d BM-13; EXP-054; 2f EXP-039 |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T11 | UX-T11 | T11 -- Capture payee & issue payment | J3 (NIS Officer) | user | Office application | Officer captures the full, non-truncating payee/company name and issues a voucher only after a single-entitlement check. | new-from-standard BM-13; new-from-intent BM-14 |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_PAYEE_CAPTURE-1 | BM-13/EXP-054 | validation | Payee/company-name fields are structured and long enough (ISO 20022 lesson: up to 140 chars) to retain full legal names, aliases and company names without truncation — removing the bank-rejection cause. No wholesale ISO 20022 messaging adoption required. |
| AC-P_PAYEE_CAPTURE-2 | EXP-039 | policy | Voucher status (at NIS / dispatched / on hold) is a tracked field visible to staff and claimants. |

### FEAT-P_ENTITLEMENT_VIEW -- Single entitlement view at issuance

*Kind:* journey &nbsp;·&nbsp; *System:* core &nbsp;·&nbsp; *Trigger:* User action / system — pre-issuance check &nbsp;·&nbsp; *Trace:* BM-14

Surface a single real-time benefit-entitlement position across claim and coupon channels, checked automatically at issuance and viewable by the beneficiary. Sequenced after BM-07 unifies claim/coupon under one entitlement key.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| new-from-intent BM-14, EXP-055 | 05_decision_log.md | 2d BM-14; EXP-055 |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T11 | UX-T11 | T11 -- Capture payee & issue payment | J3 (NIS Officer) | user | Office application | Officer captures the full, non-truncating payee/company name and issues a voucher only after a single-entitlement check. | new-from-standard BM-13; new-from-intent BM-14 |
| STORY-T22 | UX-T22 | T22 -- View benefit entitlement position | J8 (Beneficiary / Pensioner) | user | Self-service portal | Beneficiary sees a single real-time benefit-entitlement position across claim and coupon channels (BM-14) alongside their s.19 benefit types, without an office visit. | new-from-intent BM-14/BM-01; carry BEN-1..8 |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_ENTITLEMENT_VIEW-1 | BM-14/EXP-055 | validation | Before issuing a coupon or claim payment, check the claimant's prior use (claim vs coupon) against the single two-year entitlement cycle; block a full-value issue when only a repairs-only value remains. Depends on BM-07 unifying claim/coupon under one entitlement key. |

## EPIC-C_GOV -- Fund governance & reporting

*Domain:* Statutory & governance &nbsp;·&nbsp; *Reuse tier:* country &nbsp;·&nbsp; *Trace:* PROC-1/BR-1..14

Cap. 36:01 Fund receipts/disbursements, interest & waiver, offence penalties, disclosure, penalty cap, annual report (s.36) and actuarial review (s.37).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry PROC-1, BR-1..14, REG-19/20 | 02_certified.md | cap36-01-fulltext.txt ss.15-55, s.33/36/37 |

### FEAT-P_GOVERN_FUND -- Administer Fund governance & reporting

*Kind:* journey &nbsp;·&nbsp; *System:* core &nbsp;·&nbsp; *Trigger:* User action — governance cycle &nbsp;·&nbsp; *Trace:* PROC-1/BR-1..14

Administer statutory Fund receipts and disbursements, penalties, disclosure and the reporting/actuarial cycle. Statutory content carried verbatim from Cap. 36:01.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry PROC-1, BR-1..14, REG-19/20 | 02_certified.md | cap36-01-fulltext.txt ss.15-55, s.33/36/37 |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T16 | UX-T16 | T16 -- Administer governance cycle & reporting | J6 (NIS Board & Executive) | user | Office application | Board/Executive administer Fund receipts and disbursements and produce statutory reports. | carry PROC-1, BR-1..14 |

**System-initiated UX stories (notification/status touchpoints emitted by this feature):**

| UX Story ID | Touchpoint | Journey | Description |
|---|---|---|---|
| UX-T17 | T17 -- Annual report / actuarial review due | J6 -- Govern the Fund | System-initiated reminder of the s.36 annual report (by 30 June) and the s.37 5-yearly actuarial review. Emitted by the governance process. |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_GOVERN_FUND-1 | BR-1/BR-2 | policy | Fund receipts (s.33) and disbursements (s.33) are administered per statute; the Board maintains the Fund. |
| AC-P_GOVERN_FUND-2 | BR-3/BR-4 | calculation | Interest on overdue contributions is 1% over the commercial-bank overdraft rate (ss.43-44); the General Manager may waive it. |
| AC-P_GOVERN_FUND-3 | BR-5/BR-7/BR-11 | policy | False-statement offence: penalty $100,000 + 6 months (s.41(4)(c)); improper disclosure: $50,000 + 6 months (s.30); non-compliance: $30,000 + $5,000/day (s.51(3)). |
| AC-P_GOVERN_FUND-4 | BR-6 | policy | Recovery of overpaid/wrongly-paid benefit is limited to 3 months / 12 months per s.42(3). |
| AC-P_GOVERN_FUND-5 | REG-19/REG-20 | policy | An annual report is produced by 30 June (s.36) and an actuarial review of the Fund at least every 5 years (s.37). |

## EPIC-C_CONTRIB_FW -- Contribution & registration framework

*Domain:* Statutory & governance &nbsp;·&nbsp; *Reuse tier:* country &nbsp;·&nbsp; *Trace:* BR-21..43/DE-85

Statutory classification, contribution thresholds/rates/ceilings, VC eligibility, and the registration/compliance forms (Schedule A Forms 1-2, Employer/Self-Employed).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry BR-21..43, FRM-1/2/4/47; change DE-85 (C-2) | 05_decision_log.md | 2a; Classification & Contributions Regs; DE-85 |

### FEAT-P_REG_CONTRIB -- Register & classify contributors; compute contributions

*Kind:* journey &nbsp;·&nbsp; *System:* core &nbsp;·&nbsp; *Trigger:* User action — register / submit schedule &nbsp;·&nbsp; *Trace:* BR-21..43/DE-85

Classify insurable persons, register employers/self-employed/voluntary contributors, and compute contributions against configured statutory rates/ceilings. Statutory content carried from Cap. 36:01; DE-85 adopted in its C-2 split-row form.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry BR-14/21..43, FRM-1/2/4/47; change DE-85 (C-2), FRM-3 field #37 (C-1) | 05_decision_log.md | 2a; Classification Regs; DE-85; 2c C-1/C-2 |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T6 | UX-T6 | T6 -- Register business (once-only verified) | J2 (Employer) | user | Self-service portal | Employer registers; TIN and Business Registration are verified electronically via the interoperability layer instead of attaching paper certificates. | new-from-standard BM-02; carry FRM-2 |
| STORY-T7 | UX-T7 | T7 -- Submit & classify contributions | J2 (Employer) | user | Self-service portal | Employer submits the contribution schedule; the system classifies insurable persons and computes contributions against configured rates/ceilings. | carry BR-21..43, DE-85 (change, C-2) |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_REG_CONTRIB-1 | BR-21..25 | eligibility | Persons under 16 or 65+ are insurable for industrial benefit only (Classification Regs reg 3(3)); wage/earnings classification thresholds ($7.50 / $5.00, reg 25(4) cross-ref) apply. |
| AC-P_REG_CONTRIB-2 | BR-14 | eligibility | Voluntary-contributor eligibility per s.15 (BR-14). |
| AC-P_REG_CONTRIB-3 | DE-85/C-2/G-19 | calculation | Contribution = insurable earnings × the statutory rate for the period; the penalty-% for the 1997 period is represented as the C-2 split rows (1.79% / 1.88%) from the authoritative raw dump. ('Various' 2007/2012/2017-19 spans remain open — G-19, deferred.) |
| AC-P_REG_CONTRIB-4 | C-1 | validation | Employer registration field #37 'Email Address of Employer' is Optional (C-1 resolution); the conflicting Required value is dropped. |

## EPIC-C_BENEFIT_FW -- Benefit entitlement framework

*Domain:* Statutory & governance &nbsp;·&nbsp; *Reuse tier:* country &nbsp;·&nbsp; *Trace:* BEN-1..8/BR-61..114

s.19 benefit-type definitions and the operative benefit eligibility/rate rules (OAP, invalidity, survivor, sickness, maternity, funeral, industrial, constant attendance) with their value tables.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry BEN-1..8, BR-61..114, DE-95/98/99/100/102 | 05_decision_log.md | 2a; s.19; Benefit Regs; REF value tables |

### FEAT-P_BENEFIT_DETERMINE -- Determine benefit entitlement

*Kind:* journey &nbsp;·&nbsp; *System:* core &nbsp;·&nbsp; *Trigger:* User action — submit / assess claim &nbsp;·&nbsp; *Trace:* BEN-1..8/BR-61..114

Assess benefit eligibility and compute awards against the s.19 benefit-type definitions and the operative Benefit-Regulation rules and value tables. Statutory content carried verbatim from Cap. 36:01. Full row-by-row certification of DE-98/99/100 remains open (G-14, deferred).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry BEN-1..8, BR-61..114, DE-95/98/99/100/102 | 05_decision_log.md | 2a; s.19; Benefit Regs pp.164-274; REF value tables |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T13 | UX-T13 | T13 -- Determine benefit & adjudicate appeal | J4 (Statutory Adjudicator) | user | Office application | Adjudicator applies statutory eligibility/rate rules, decides, and runs the appeal cascade (GM → Appeal Tribunal → Commissioner) within statutory deadlines. | carry BR-44..114, BR-56; change FRM-35 (C-4) |

**System-initiated UX stories (notification/status touchpoints emitted by this feature):**

| UX Story ID | Touchpoint | Journey | Description |
|---|---|---|---|
| UX-T12 | T12 -- Claim ready for determination | J4 -- Determine claims & run the appeal cascade | Validated claim with assembled contribution/medical history lands in the adjudication queue. Emitted by the benefit-determination process. |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_BENEFIT_DETERMINE-1 | BEN-1..8 | eligibility | s.19 defines the benefit types (BEN-1..8): old-age, invalidity, survivor's, sickness, maternity, funeral, industrial (injury/disablement/death), constant attendance. |
| AC-P_BENEFIT_DETERMINE-2 | BR-61/62/65/66 | calculation | Old-age pension: 150/750-contribution qualifying structure; rate 30%/40% + 1% per 50 contributions, cap 60%, floor 40% of min wage (BR-61/62). Invalidity: 150/250 qualifying, 30% + 1%/50, cap 60% (BR-65/66). |
| AC-P_BENEFIT_DETERMINE-3 | BR-69/75/78/81 | calculation | Sickness: 3-day wait, up to 26 weeks, 70% ÷ 6 (BR-75). Maternity grant: $2,000 (BR-78). Constant attendance: $200/day, up to 26 weeks (BR-81). Survivor's: widow >45/incapable/pregnant/child, $5/wk; widower >55; 6-month-marriage exclusion (BR-69). |
| AC-P_BENEFIT_DETERMINE-4 | DE-95/98/99/100/102/G-14 | policy | Benefit value % tables (DE-95/98/99/100/102) corroborate the statute (DE-95↔BR-70, DE-98↔BR-62/66); full row-by-row certification of DE-98/99/100 is still open (G-14, deferred). |

## EPIC-C_ADJUD -- Statutory claims determination & appeals

*Domain:* Statutory & governance &nbsp;·&nbsp; *Reuse tier:* country &nbsp;·&nbsp; *Trace:* PROC-3/4/BR-44..56

Claim-determination deadlines and the appeal cascade (General Manager → Appeal Tribunal → Commissioner), medical certification, and the C-4 deadline pair (statutory vs operative).

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry PROC-3/4, BR-44..50, BR-56, FRM-48..51; change FRM-35 (C-4) | 05_decision_log.md | 2a/2c; Determination-of-Claims + Appeal Rules Regs |

### FEAT-P_ADJUDICATE_APPEAL -- Adjudicate claim & run appeal cascade

*Kind:* journey &nbsp;·&nbsp; *System:* casemgmt &nbsp;·&nbsp; *Trigger:* User action — adjudicate / appeal &nbsp;·&nbsp; *Trace:* PROC-3/4/BR-44..56

Apply claim-determination deadlines and run the appeal cascade (GM → Appeal Tribunal → Commissioner), with medical certification. Contradiction C-4 is represented surfaced-not-merged: the statutory 14-day deadline (BR-56, carry) and the operative 1-month practice (FRM-35, change) are BOTH present as distinct rules.

**Provenance:**

| Decision | Source file | Locator |
|---|---|---|
| carry PROC-3/4, BR-44..50, BR-56, FRM-48..51; change FRM-35 (C-4) | 05_decision_log.md | 2a BR-56; 2c C-4; Determination-of-Claims + Appeal Rules Regs |

**Stories & UX Stories (from journey touchpoints):**

| Story ID | UX Story ID | Touchpoint | Journey (Persona) | Initiator | Channel | Description | Provenance decision |
|---|---|---|---|---|---|---|---|
| STORY-T13 | UX-T13 | T13 -- Determine benefit & adjudicate appeal | J4 (Statutory Adjudicator) | user | Office application | Adjudicator applies statutory eligibility/rate rules, decides, and runs the appeal cascade (GM → Appeal Tribunal → Commissioner) within statutory deadlines. | carry BR-44..114, BR-56; change FRM-35 (C-4) |

**Acceptance criteria (from business rules):**

| AC ID | Ref | Type | Acceptance criterion |
|---|---|---|---|
| AC-P_ADJUDICATE_APPEAL-1 | BR-56/C-4 | policy | STATUTORY (letter of the law): sickness/injury/constant-attendance claims must be made not later than fourteen days (Claims and Payments Regs reg 14(1)(a)); the General Manager may extend to a maximum of 6 months for documented geographic hardship. Retained distinctly per the surfaced-not-merged guardrail. |
| AC-P_ADJUDICATE_APPEAL-2 | FRM-35/C-4 | eligibility | OPERATIVE PRACTICE (operational guide, treated as the current as-is practice per C-4): claim must be submitted within 1 month; claimant disqualified after 6 months. Diverges from the 14-day statute above; both kept distinct, never merged — flagged as the flagship candidate for rules-as-code (BM-05). |
| AC-P_ADJUDICATE_APPEAL-3 | BR-45/46/48/49/50 | routing | Appeal cascade deadlines: General Manager decision 14 days (BR-45); appeal to next stage within 2 months, max 4 months (BR-46); Commissioner within 3 months (BR-48). Commissioner is a President-appointed attorney of ≥10 years (BR-49); ad-hoc Commissioner per BR-50. |

## GATE -- AWAITING HUMAN REVIEW

This backlog was generated mechanically from `outputs/cross-cutting/06_tobe.json` (architect-approved, rebuild r2). Review for: (1) the step->story / touchpoint->UX-story dual-mapping convention documented above (adopted because the graph models one touchpoint node per journey interaction, with no separate step node); (2) epic/feature/story/AC completeness against the 15/17/22/37 node counts; (3) that every item's provenance table traces to a decision-log id and source citation. Approve to release for sprint planning, or return with corrections -- corrections to rule/content route back through the decision log.