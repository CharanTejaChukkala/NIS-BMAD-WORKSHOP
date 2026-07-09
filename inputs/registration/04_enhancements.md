GATE: APPROVED

# 04 — Enhancements: registration (Benchmarker)

**Mode: `enhancement`. Status: `candidate` for every row below.** Nothing in this file is an
extracted fact, a certified as-is item, or a decision. Each row is a candidate gap-closing idea,
gap-analysed against `outputs/registration/02_certified.md` (67 nodes / 68 edges, GATE: APPROVED)
and its companion `02_gap_ledger.md` / `02_contradictions.md`, and benchmarked against a **cited**
current digital-public-service or social-security-ICT standard. Per CLAUDE.md and the standing
guardrail, **an enhancement with no cited benchmark source is invalid and is not included here.**

**Reconciliation pass (2026-07-08).** `outputs/registration/03_expectations.md` (Listener) had not
been produced when `REG-01`–`REG-06` were first written; it now exists (65 intent items
`REG-EXP-001`–`REG-EXP-065` across 8 clusters, plus 5 external signals `REG-SIG-001`–`REG-SIG-005`,
GATE: APPROVED) and has been read in full for this pass. Two things changed as a result:

1. **`REG-01` through `REG-06` are unchanged in substance** (same enhancement, same original as-is
   gap, same benchmark source, same rationale) — per the launch instruction, nothing already gated is
   duplicated or removed. Where a genuine, specific expectation or external signal independently
   points at the same gap, that id has been **appended to the "addresses" cell** as a stakeholder-
   intent cross-reference, strengthening (not replacing) the original as-is citation. Not every row
   got a cross-reference — `REG-01` and `REG-03` found no genuine, specific match in the expectations
   set and are left exactly as originally written rather than force one.
2. **Three new candidates (`REG-07`–`REG-09`) were researched and added** for gaps the expectations
   file surfaces that none of `REG-01`–`REG-06` already covered. Several other expectations items are
   genuine registration-specific instantiations of **already-decided cross-cutting** candidates
   (`BM-10`, `BM-12`, `BM-15`) and are recorded as cross-references, not new rows, per the standing
   guardrail against duplicating cross-cutting work — and, per this pass's specific instruction,
   Keycloak/shared-authentication (`BM-01A`) and biometric/national-ID de-duplication (`BM-03`) are
   not re-proposed anywhere below either.

**Do-not-re-propose guardrails observed (both passes):**
- **Whole-of-government Keycloak-based shared auth ("super site")** was already decided in
  cross-cutting as `BM-01A`. Nothing below proposes a bespoke NIS login/SSO for the registration
  portal; where a registration-specific authentication gap surfaced, it is framed as "integrate with
  the existing shared auth layer" (see REG-01's rationale) rather than a new identity system.
- **Biometric/national-ID de-duplication** is cross-cutting `BM-03`, a deferred national-level
  initiative outside this project's authority. Not re-proposed here. The registration-specific
  angle that touches identity — the NIS-number `CHK_FOR_UPDATE` check-digit algorithm (`REG-BR-4`)
  and the unopened `NIS Card Template.PNG` — is addressed below only as a **data-validation-at-entry**
  concern (REG-05), which is a different, narrower, NIS-controllable problem than national
  biometric de-duplication, and is explicitly scoped that way in its rationale. This reconciliation
  pass found one further expectations-file item that sits close to this boundary — automated
  name+DOB / business-name+owner duplicate-matching at application time (`REG-EXP-018`,
  `REG-EXP-062`, `REG-EXP-065`) — and has folded it into REG-05 (an application of the same
  data-quality-at-entry discipline to a matching rule rather than a field-format rule), explicitly
  distinguished in REG-05's updated rationale from `BM-03`'s national biometric initiative.
- **Cross-cutting `BM-01` (self-service portal), `BM-02` (API interoperability / once-only), `BM-05`
  (rules-as-code), `BM-07` (MDM), `BM-08` (RBAC), `BM-10` (SMS/notification channel), `BM-12`
  (assisted-digital/offline parity), `BM-13` (payee-name standard), `BM-15` (dispute/correction
  workflow)** were checked against every registration-specific finding (both passes) before any new
  row was written. Findings that are **direct instantiations** of an already-decided cross-cutting
  candidate are recorded as **cross-references, not new enhancements** (see "Cross-references to
  existing cross-cutting enhancements" section, expanded this pass with three further items).

**Baseline characterised (per the launch brief, consistent with the certified graph):** registration
is largely paper/PDF application forms (`R400F1`, `R400F4`, `R400F4A`, plus the newly-found
`R400F13`/`R400F23A`) processed through a manual approval hierarchy (Inspector → Senior Inspector →
Chief Inspector/Office Manager/Supervisor → Records Officer, `REG-PROC-7`); a recently-discovered
online portal (`REG-SYS-1`, `REG-PROC-9/10`, `REG-FRM-6..9`) that handles **account creation/login
only**, not the underlying NIS-Number/Employer-Registration-Number issuance itself; an employer
account-signup form with no CAPTCHA/bot-abuse control (`REG-FRM-8`) while the equivalent
insured-person form has one (`REG-FRM-6`); an unpopulated RBAC/security access matrix (`REG-DE-12`);
and 18 legacy `IP_*`/`ER_*` table schemas (`REG-DE-13..30`) with typed fields but no evidenced
data-validation/quality-assurance layer at the point of capture.

---

| id | enhancement | addresses (as-is gap) | benchmark source (URL) | rationale |
|---|---|---|---|---|
| REG-01 | Add bot/abuse mitigation (rate-limiting, risk-based challenge, and/or CAPTCHA) to the employer "Create new account" self-service form, matching the control already present on the equivalent insured-person form | `REG-FRM-8` — the Auditor's pass-2 image verification positively confirms the ER "Create new account" screen has **no CAPTCHA**: "the button immediately after Position, confirming the Excavator's 'genuinely end of form'" (`02_certified.md`, image6-7 detail), whereas the IP account-creation screen (`REG-FRM-6`) does have one. This is an as-is asymmetry between two sibling forms on the same portal (`REG-SYS-1`), not a request to build new authentication — per the standing guardrail this is framed as a control gap on one specific existing form, not a new identity system, and is independent of the shared Keycloak whole-of-government auth layer decided in cross-cutting `BM-01A` (that layer covers who a user authenticates *as*; this gap is about unauthenticated bulk account-creation abuse *before* any login exists). **Reconciliation pass (2026-07-08):** no genuine, specific match found in `03_expectations.md`'s 65 intent items or 5 external signals — none mentions bot/abuse mitigation, CAPTCHA, or account-creation fraud specifically; left exactly as originally written rather than force a cross-reference | OWASP Automated Threats to Web Applications, OAT-019 "Account Creation": https://owasp.org/www-project-automated-threats-to-web-applications/assets/oats/EN/OAT-019_Account_Creation ; OWASP Authentication Cheat Sheet (registration-endpoint hardening guidance): https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html | OWASP names bulk automated account creation as a named, catalogued threat (OAT-019) precisely because an employer-facing signup form with no bot-abuse control is a soft target for bulk fraudulent employer accounts (which, in a contributory scheme, is a direct path to fabricated payroll/contribution records). The Auditor found this asymmetry by direct image comparison of two sibling forms on the same as-is portal — it is not a stated design decision anywhere in the corpus, so nothing indicates it was deliberately omitted. Candidate only — a small, low-risk fix to an existing form, but still a human decision on which control (CAPTCHA vs. risk-scoring vs. rate-limit) and whether it is bundled with the shared-auth integration work already scoped under `BM-01A`. |
| REG-02 | Extend the existing self-service portal (currently account-creation/login only) to complete the full employer/employee/self-employed **registration transaction itself** — i.e. let a new NIS Number or Employer Registration Number actually be requested and issued online, not only an account created for someone who already has one | Gap-ledger item 1 (`02_gap_ledger.md`, section A): the Excavator's own "important finding carried to the gate" states that `REG PROCESS - AS IS.docx` / `REG-SYS-1`, "despite being titled and registry-flagged as THE as-is registration process, does not depict how a person obtains an NIS Number or Employer Registration Number in the first place... it depicts the downstream self-service portal account creation for someone who already holds one." The actual number-issuing path remains 100% paper (`REG-PROC-3/6/7/8`, R400F1/F4/F4A). This directly extends cross-cutting **`BM-01`** (the foundational decision to build a self-service portal) to a registration-specific scope decision the certified graph itself surfaces: today's portal stops one step short of registration. **Cross-referenced against stakeholder intent (2026-07-08 reconciliation):** directly matches `REG-EXP-001` (fully digitize employer registration via a self-service portal — no resubmission, bulk-CSV or manual contribution submission), and the two dedicated future-state workflow designs `REG-EXP-064` (end-to-end digital Employer Registration workflow) and `REG-EXP-065` (end-to-end digital Employee Registration workflow, including a bulk/CSV batch-submission channel for employer HR departments) — both describe exactly the portal-extension-to-full-registration-transaction this row proposes; also corroborated by `REG-EXP-058` (place downstream self-service forms — replacement-card `R400F13`, change-of-name/address `R400F23`/`R400F23A` — on the insured person's portal, now understood as extending `REG-SYS-1` rather than building a new one) and `REG-EXP-059` (offer self-employed forms as either printed-for-physical-submission or digital-submission); and independently reinforced by three of the Listener's own fresh external-signal fetches confirming the gap is still live today: `REG-SIG-001` (NIS's own Downloads page offers registration forms only as PDFs, with no digital registration portal referenced anywhere on it), `REG-SIG-002` (NIS's own homepage describes no self-service registration/account-creation function for any of the four personas), and `REG-SIG-004` (NIS's own FAQ answers "How do I join NIS" purely in eligibility terms, with no registration procedure, portal, or online-submission option described) | GovStack Registration Building Block specification (defines registration as "any approval/licence/certificate issued by a public entity as a result of a request/declaration made by a user," designed as an end-to-end digital transaction, not an account-management add-on): https://registration.govstack.global/ ; ISSA Guidelines on Administrative Solutions for Coverage Extension, Guideline 11 "Facilitating the registration process": https://www.issa.int/guidelines/ext/213309 | The certified graph shows NIS already operates a working self-service portal shell (`REG-SYS-1`) — the harder, riskier "build a portal from nothing" decision is effectively already made and in production for account management. GovStack's Registration Building Block and ISSA's Guideline 11 both describe the standard next step for exactly this situation: extending an existing digital front door to cover the registration transaction itself, rather than treating account creation and registration as two permanently separate channels (one digital, one paper). This does not duplicate cross-cutting `BM-01` (which established the portal decision); it is the registration-specific "what should the portal actually do" scope question the Arbiter/Composer will need to answer for this slice. The reconciliation pass shows this is no longer only an as-is-baseline inference — it is now the delivery team's own explicitly documented future-state design (`REG-EXP-064`/`REG-EXP-065`) and NIS's own live public website independently confirms (`REG-SIG-001/002/004`) the gap has not yet been closed. Candidate only. |
| REG-03 | Apply the shared once-only/API interoperability layer (cross-cutting `BM-02`) specifically to the employer registration document set — verify the Tax Identification Number and Business Registration/Incorporation Certificate electronically at the point of `R400F1`/`R400F4A` submission instead of requiring the applicant to physically attach paper certificates | `REG-BR-2` (Required documents per registration type — TIN certificate, business registration/incorporation certificate, ID, birth certificate; triple-corroborated across `REGISTRATION FORMS NIS.docx`, the R400F1 required-docs box, and FRM-46) and `REG-PROC-6`/`REG-PROC-7` (the paper forms and their required-attachment checklists). **This is a direct instantiation of cross-cutting `BM-02`, not a new candidate** — logged here so the registration-specific evidence (the exact document set and form fields) is on record for the Arbiter, cross-referenced rather than duplicated per the launch guardrail. **Reconciliation pass (2026-07-08):** no genuine, specific match found in `03_expectations.md` for the electronic cross-registry verification angle specifically — `REG-EXP-004` (document checklist) and `REG-EXP-011` (document storage requirements) are adjacent but address a different question (what/how documents are collected, not whether they are electronically verified against GRA/the Commercial Registry); left exactly as originally written rather than force a cross-reference that isn't genuinely there | ISSA Guidelines on ICT, Section B.1 Interoperability, Guideline 31 "E-government services" (already cited by cross-cutting `BM-02`): https://www.issa.int/guidelines/ict/174582 ; GovStack Information Mediation Building Block (the GovStack component specifically designed for cross-registry, consent-based document/attribute verification of exactly this kind — TIN, business-registration status — without the citizen hand-carrying paper): https://specs.govstack.global/ | Cross-cutting `BM-02` already establishes the case for once-only data reuse at a foundational level and references NIS's own delivery team scoping question (cross-cutting `EXP-052`, GRA/Registry integration). This row exists only to record the specific registration-slice evidence (exactly which two documents, on exactly which two forms) so the eventual GRA/Commercial-Registry integration work item can be scoped concretely against `REG-BR-2` rather than in the abstract. **No independent Arbiter decision is requested here beyond what `BM-02` already asks for** — flag for the Arbiter to fold into `BM-02`'s disposition rather than double-count. |
| REG-04 | Digital case-tracking and SLA/turnaround visibility for the registration approval hierarchy (Inspector, s.31 → Senior Inspector, Georgetown only → Chief Inspector/Office Manager/Supervisor → Records Officer), so an applicant (or NIS front-line staff) can see where a submitted `R400F4A` currently sits, rather than the paper file being the only record of progress | `REG-PROC-7` (certified `auto`, "Inspector (s.31) → Senior Inspector (Georgetown only) → Chief Inspector/Office Mgr/Supervisor → Records Officer") and `REG-ACT-5..8` — a four-tier, geographically-constrained (Senior Inspector step is Georgetown-only) manual sign-off chain with no digital case-tracking, queue-visibility, or turnaround-time commitment attested anywhere in the certified graph. **Distinct from cross-cutting `BM-09`**, which addresses the statutory claims/appeal cascade (General Manager → Appeal Tribunal → Commissioner → High Court) — this is the registration-specific internal approval chain, a different process with different actors and no equivalent existing candidate. **Cross-referenced against stakeholder intent (2026-07-08 reconciliation):** directly matches `REG-EXP-002` (document the complete step-by-step approval workflow — all actors and actions — a 4-level chain already partially confirmed as Intake→Inspector→Senior Inspector→Chief Inspector), `REG-EXP-044` (establish, or confirm none exist today, SLA requirements for registration case processing, including escalation rules on breach), `REG-EXP-061` (a proposed persona-specific digital approval-chain design: 2-tier for Employed Person with a late-registration add-on, Georgetown-5-tier/local-3-tier for Employer and Self-Employed, GM-sole-authority with no delegation for Voluntary Contributor), `REG-EXP-062`/`REG-EXP-063` (a proposed rejection-scenario design distinguishing automated system-detected rejections from human-raised ones, including a separate VC gate), and `REG-EXP-033` (VC approval routes directly to the GM, bypassing the standard chain entirely — a distinct routing pattern any case-tracking layer would need to model); also corroborated by `REG-EXP-051` (confirm whether the new system is expected to eliminate physical file movement between local offices and Georgetown at go-live — a direct downstream consequence of making this chain digital and trackable) and by the future-state workflow documents `REG-EXP-064`/`REG-EXP-065`, which name the exact routing steps (district-based Compliance Inspector, Senior Inspector Georgetown-only, Chief Inspector/Office Manager, Records Supervisor sign-off) this candidate would make queryable | GOV.UK Service Standard, point 14 "Operate a reliable service": https://www.gov.uk/service-manual/service-standard/point-14-operate-a-reliable-service ; GovStack Workflow Building Block specification (defines "Activities" and "Processes" as trackable, API-exposed workflow state — the standard DPI pattern for making an internal multi-step approval chain visible/queryable rather than a black-box paper routing): https://workflow.govstack.global/ | A four-tier sign-off chain with a geography-specific bottleneck (only Georgetown has a Senior Inspector) is exactly the kind of process GOV.UK's "reliable service" standard and GovStack's Workflow building block are designed to make visible and measurable — today the certified graph shows no attested mechanism for an applicant to know whether their `R400F4A` is with the Inspector, stuck waiting for the Georgetown-only Senior Inspector step, or already at Records. This does not require replacing the approval hierarchy itself (a policy/statutory question outside Benchmarker scope) — only instrumenting it. The reconciliation pass shows the delivery team has independently already designed persona-specific approval chains and rejection-scenario logic (`REG-EXP-061`–`REG-EXP-063`) that this candidate's tracking/visibility layer would sit underneath — reinforcing that this is a "how do we make the already-designed chain visible," not "should a chain exist" question. Candidate only — needs a decision on whether this is delivered inside the same portal extension as REG-02 or as a separate internal case-management tool. |
| REG-05 | Introduce field-level data-validation rules (format, range, and check-digit enforcement) at the point of data capture for the legacy `IP_*`/`ER_*` schemas — e.g. actively enforcing the `CHK_FOR_UPDATE` check-digit algorithm (`REG-BR-4`) and the documented `PICTURE` formats (e.g. `SSN CHAR X(9)`, `DATE_OF_BIRTH DATE DD-MMM-YYYY`) at entry, not only as a downstream generation routine | `REG-DE-13..30` (all 18 legacy tables, image-verified field-for-field, `TYPE`/`SCALE`/`PICTURE` documented per field) — the certified graph attests the *shape* of every field but no source anywhere describes an input-validation or data-quality-assurance layer enforcing that shape at capture; `REG-BR-4` documents that a check-digit algorithm exists, but not that it is validated live against every registration transaction across every channel (paper re-keying and the portal). This is narrower than cross-cutting `BM-07` (MDM/canonical-entity consolidation across tables) — REG-05 is about validating a single record correctly at the moment of entry, not reconciling duplicate concepts across tables, so it is written as its own row rather than folded into `BM-07`. **Cross-referenced against stakeholder intent (2026-07-08 reconciliation):** directly matches `REG-EXP-015` (fully document and enforce the NIS-number generation algorithm — corroborating `REG-BR-4`'s `CHK_FOR_UPDATE` procedure as a live, named blocker: "Salesforce auto-generation cannot be built without it"), `REG-EXP-020` (define validation rules for place/country of birth, mother's maiden name, occupation code, and marital-status codes), `REG-EXP-005` (define mandatory/optional fields, data types, max lengths, and validation rules for the employer R1 form), and `REG-EXP-064` (the future-state design explicitly calling for real-time field validation — TIN format, email, date, region/district lookup — at the point of online submission); also corroborated by `REG-SIG-003` (NIS's own live homepage publishes a formatting caveat about the NIS number's structure — "no '-' nor '/' nor spaces" — independent evidence the number's exact format is a live source of confusion even externally, not only an internal open question). **A related but distinct finding is folded into this row rather than written separately:** `REG-EXP-018`/`REG-EXP-062`/`REG-EXP-065` (automatically check for duplicates — name+DOB match for Employed Person, business-name+owner match for Employer — at application time, flagging before human review instead of relying on an inspector's manual pre-check; corroborated by `{NIS_Edge_Case_Register (1).xlsx, Registration row "Duplicate registration (person/business)"}`) is the same "validate the record correctly before it is saved" data-quality-at-entry discipline REG-05 already targets, applied to a duplicate-matching rule rather than a field-format rule. **This is explicitly distinct from cross-cutting `BM-03`** (a national-level biometric/national-ID de-duplication initiative, deferred and outside this project's authority): REG-05's scope is narrower — automating an existing, NIS-controlled demographic (name+DOB) matching rule NIMS's manual process already applies, not building new biometric infrastructure | ISSA Guidelines on ICT, Guideline 63 "Implement Master Data Quality Management" (data profiling, cleansing, standardization and quality metrics/monitoring as an ICT-unit-owned discipline): https://ww1.issa.int/guidelines/ict/174611 ; ISSA Guidelines on Service Quality, Guideline 13 "Data quality": https://www.issa.int/guidelines/sq/278563 | Both cited ISSA guideline sets treat data-quality enforcement as an active, ongoing ICT discipline (profiling, cleansing, standardisation, monitoring) rather than a one-time schema design — the certified registration schemas document *what* a field should look like but the graph is silent on *whether* anything checks that a new `IP_MASTER`/`ER_MASTER` record actually matches it before being saved. Given the number-generation algorithm (`REG-BR-4`) is itself SME-certified as load-bearing, validating it live (rather than only being able to compute it correctly) closes a plausible silent-data-corruption path. The reconciliation pass shows this row is now reinforced by the delivery team's own explicit request for field-validation rules and, per `REG-EXP-018`, an explicit intent to automate duplicate-checking as well — widening this row's scope slightly to cover both format and duplicate-matching validation as the same underlying discipline. Candidate only — needs the live NIMS data-entry layer inspected to confirm what validation, if any, already runs (a scoped technical discovery item, not assumed either way). |
| REG-06 | Adopt an internationally recognised code-list standard where one exists (starting with ISO 3166-1 for `COUNTRIES-TXT`) and move the 11 registration reference/lookup tables from unmanaged flat `.TXT` files to a governed, versioned reference-data model | `REG-DE-1..11` (`COUNTRIES-TXT`, `MARITAL_STATUS-TXT`, `OCCUPATION_CLASSIFICATIONS-TXT`, `REGIONS_OF_GUYANA-TXT`, `SECTOR_CODES-TXT`, `WARDS_DISTRICTS_IN_GUYANA-TXT`, `ILO_INDUSTRIAL_CLASSES-TXT`, etc.) — all 11 are attested only `verified-indirect`/existence-only as flat text files with no cited versioning, ownership, or standards-alignment; gap-ledger item B/14 confirms none of the 11 files' row content has even been sampled, and the underlying descriptor document could not be re-surfaced. The portal's own "Current Location" field is also confirmed (image-verified) to use a **free-text country dropdown seeded from an unspecified list** ("Afghanistan" shown as the example), reinforcing that country data is not demonstrably standards-aligned today. **Cross-referenced against stakeholder intent (2026-07-08 reconciliation):** directly matches `REG-EXP-042` (provide the full ILO occupation-code and sector-code list needed to configure Salesforce registration-form picklists — the clearest stakeholder-side corroboration that `REG-DE-1..11`'s ungoverned flat-file code lists need exactly the governed-reference-data treatment this row proposes), `REG-EXP-020` (marital-status codes and occupation/country-of-birth fields needing a defined, validated code list), and `REG-EXP-050` (provide the complete list of the 13 local offices — districts and regions covered — for territory design, directly implicating the `REGIONS_OF_GUYANA-TXT`/`WARDS_DISTRICTS_IN_GUYANA-TXT` reference tables this row already names) | ISO 3166 — Country Codes (the international standard for representing country names as codes, directly applicable to `COUNTRIES-TXT`, `REG-DE-1`): https://www.iso.org/iso-3166-country-codes.html ; UK Data Standards Authority, Standards Catalogue (the live cross-government model for endorsing, cataloguing, and governing shared reference-data standards rather than leaving each system to maintain its own flat list): https://www.gov.uk/government/publications/data-standards-authority-standards-catalogue | Where an international standard already exists for a code list NIS independently maintains (countries being the clearest case — ILO industrial/occupation classifications also have international equivalents worth checking against), reusing it removes an entire class of drift/typo/versioning risk a bespoke flat `.TXT` file carries with no attested owner or update process. The UK's Data Standards Authority model — a governed catalogue of endorsed reference-data standards rather than ad hoc per-system lists — is the benchmark for *how* to run this as an ongoing practice, not just a one-off country-list swap. The reconciliation pass shows the delivery team independently needs exactly this reference-data content (`REG-EXP-042`, `REG-EXP-050`) to configure the new system's picklists/territory model — this is no longer only an ICT-hygiene inference, it is a concrete, named delivery blocker. Candidate only — the other 10 tables (marital status, sectors, regions, wards/districts, ILO classes) are Guyana-specific or NIS-specific and would need their own governance model, not necessarily an external ISO standard; scope is a Composer/architect decision. |
| REG-07 | Convert the current manual "Y-flag" document-sighting practice (a human physically sights the original document and files a certified paper copy, with no digital capture) into a genuine digital-upload-plus-verification-flag equivalent — the applicant uploads a document image or scan, a defined evidence-check standard scores/flags it as verified, and photo ID is treated as identity-only while the birth certificate is treated as the actual name-verification document | `REG-EXP-054` (Cluster F — an inferred to-be design implication of an as-is practice per `{NIS_Edge_Case_Register (1).xlsx, Registration row "Document verification = original sighted"}`, corroborating `{cross-cutting EXP-043}`). No independent node in the certified `registration` as-is graph describes the "Y-flag" sighting mechanic directly, but it sits on top of the certified paper-attachment baseline `REG-BR-2` (required-documents list) and `REG-PROC-6`/`REG-PROC-7` (the paper forms and their attachment checklists) — this row is a genuinely new candidate the expectations file surfaces, distinct from REG-03 (which addresses electronic *cross-registry* verification of the TIN/business-registration certificate against GRA/the Commercial Registry): REG-07 is the narrower "how is the human sighting-and-certifying step itself replaced" question for identity/name-verification documents specifically, not third-party registry lookups | GOV.UK Good Practice Guide 45 (GPG45), "How to prove and verify someone's identity" — the UK government's standard framework for scoring documentary evidence (including scanned/digital evidence) as part of identity proofing, explicitly covering how physical sighting of an original can be replaced by a scored digital-evidence check: https://www.gov.uk/government/publications/identity-proofing-and-verification-of-an-individual | The as-is "Y-flag" practice (a staff member physically sights an original and certifies a paper copy) is a manual control with no digital trace — it cannot be audited or reproduced later, and does not scale to a self-service portal. GPG45 is the standard reference framework governments use to define exactly this substitution: what evidence quality is needed, and how a digital/scanned document can be scored and verified as a genuine identity-proofing step without a human physically holding the original. NIS's own edge-case register already frames photo ID as identity-only and the birth certificate as the actual name-verification document — a design distinction GPG45's evidence-scoring approach can be mapped onto directly. Candidate only — needs a decision on which document classes require which evidence tier, a Composer/architect scoping question. |
| REG-08 | Adopt full Unicode/UTF-8 character encoding and materially longer name-field lengths (removing the legacy 20-character surname / 15-character first-name truncation), and add a distinct, searchable alias/"call name" field separate from the legal name | `REG-EXP-041` (Registration General — Extended Character Support, attested by NIS's own Systems Analyst: current NIMS truncates surnames at 20 characters and first names at 15, and cannot print special characters on cards/vouchers for Brazilian, Venezuelan, Cuban, and Asian contributors — corroborated by `{NIS_Edge_Case_Register (1).xlsx, Registration row "Long / hyphenated / foreign names"}`) and `REG-EXP-057` (Registration General — Aliases, attested: a required, searchable alias/"call name" field distinct from the legal name, noted as common in sugar-belt and mining areas) — neither gap is independently attested in the certified `registration` as-is graph (both surface only via the expectations file), but both describe the same underlying as-is limitation: a rigid, single-field, Latin-character, length-capped legal-name data model | W3C, "Personal names around the world" (the standard internationalization reference for why single-field, length-capped, Latin-only name models fail real-world users, and for when a separate purpose-specific field — e.g. an alias — is the right design rather than forcing everything into "first name"/"last name"): https://www.w3.org/International/questions/qa-personal-names ; GOV.UK Design System, "Names" pattern (current cross-government guidance to support all characters a user may need to enter in a name field): https://design-system.service.gov.uk/patterns/names/ | Both cited sources converge on the same two remedies NIS's own Systems Analyst and edge-case register independently ask for: (1) support the full character range and length real names require rather than truncating or transliterating them, and (2) where a single legal-name field genuinely cannot serve every purpose (here, a community "call name" distinct from the registered legal name), add a specific extra field for that purpose rather than overloading the legal-name field. This is a concretely evidenced, stakeholder-named gap (a Systems Analyst naming exact truncation limits and citing named nationalities affected) rather than a generic internationalization aspiration. Candidate only — a data-model and card/voucher-printing change, not a policy decision. |
| REG-09 | Introduce a digital NIS card / verifiable digital certificate (e.g. a QR-code-bearing PDF or a W3C Verifiable Credential) issued and delivered via email/portal, as an option alongside or a first step ahead of the physical NIS Social Security Card | `REG-EXP-045` (Registration General — Card & Digital Certificate, attested, raised unanswered: "define the NIS Social Security Card's format, content, issuance process, and replacement fee, and decide whether the new system should issue only a digital NIS card/PDF certificate via email" — corroborates as-is gap-ledger item 3, the still-unopened `NIS Card Template.PNG`, and `REG-FRM-5`). **This does not close the original Benchmarker pass's logged research gap** (the physical card's field content remains unsourced — `NIS Card Template.PNG` still has not been OCR'd/inspected, per the gap ledger's "still open" disposition) — REG-09 is a distinct, now-attested question ("should the new system issue a digital card/certificate at all") that does not depend on first knowing the physical card's exact layout | W3C Verifiable Credentials Data Model v2.0 (W3C Recommendation, 2025) — the current standard data model for issuing, holding, and verifying tamper-evident digital credentials, directly applicable to a digital NIS card/certificate use case: https://www.w3.org/TR/vc-data-model-2.0/ | `REG-EXP-045` shows this is now an explicit, unanswered stakeholder question, not only a Benchmarker inference — and it is answerable independently of the still-open physical-card-content research gap, since a digital credential's content (holder name, NIS number, issuance date, issuer signature) is a design decision the Arbiter/architect can make without first OCR-ing the legacy card template. The W3C VC standard is the current reference architecture for exactly this kind of tamper-evident, portable digital credential, distinct from MOSIP/biometric national-ID infrastructure already logged as cross-cutting `BM-03` — this candidate is about credential *format and delivery*, not identity de-duplication. Candidate only — needs a decision on whether a digital credential replaces, or merely supplements, the physical card, and what legal weight (if any) Guyanese law requires the physical card to retain. |

---

## Cross-references to existing cross-cutting enhancements (not new rows)

Per the launch instruction, the following registration-specific findings are **direct instantiations**
of an enhancement already proposed at the foundational/cross-cutting level. They are recorded here for
traceability only — the Arbiter should treat them as registration-slice evidence strengthening the
existing cross-cutting row, not as independent candidates requiring a second disposition:

- **`REG-DE-12`** (Role/Security Access Matrix — Registration: structure extracted, grant cells
  unreadable/unpopulated; `02_certified.md` tiers it `review · verified-structure-only`; cross-
  referenced explicitly in the node note as "known gap") → **cross-cutting `BM-08`** (populate and
  enforce RBAC, closing the empty `REF23_Security_Access_Matrix`). Same underlying pattern (an
  extracted-but-empty access matrix) at the registration-specific instance; no new benchmark needed
  beyond `BM-08`'s ISSA Guidelines on ICT, Section B.2 "Data Security and Privacy" citation. Also now
  directly matched by `REG-EXP-043` (provide the full Role and Access Matrix — this is the same
  content the Excavator found unreadable in the as-is grant-cell layer).
- **`REG-BR-1`** (VC eligibility: ≥100 paid contributions + apply within 1 year, currently a paper
  self-declaration on the R400F1 VC form, checked manually) → **cross-cutting `BM-05`** (rules-as-code
  — a computable rules engine for statutory rates/thresholds/deadlines). Automating this specific
  eligibility check at the point of VC application is the registration-specific application of the
  same rules-engine candidate `BM-05` already proposes; not written as a separate row. Also now
  directly matched by `REG-EXP-031` (confirm whether VC eligibility verification is automated against
  contribution history or manually reviewed).
- **`REG-DE-13..30`** (18 legacy `IP_*`/`ER_*` table schemas, structurally sound but siloed, with the
  cross-cutting Auditor's own flagged `DE-77`/`DE-85` reconciliation pattern) → **cross-cutting `BM-07`**
  (MDM programme and canonical entity model). REG-05 above is narrower (validation-at-entry) and is
  written as its own row; the broader "these are 18 more siloed legacy tables needing one canonical
  model" observation is already `BM-07`'s scope and is not duplicated.
- **Employer/self-employed portal signup (`REG-FRM-6/8`) authentication** — the underlying identity
  and session-management layer for whichever channel ultimately serves registration is **cross-cutting
  `BM-01A`** (shared Keycloak-based whole-of-government auth). No registration-specific login/SSO is
  proposed anywhere in this file; REG-01 above is scoped narrowly to a pre-authentication bot-abuse
  control, which is a different concern from *who* a user authenticates as.
- **New this reconciliation pass — `REG-EXP-047`** (notify the applicant automatically at each
  registration stage) and **`REG-EXP-048`** (decide whether the employer is automatically notified when
  a new employee's NIS number is issued) → **cross-cutting `BM-10`** (SMS/mobile notification channel
  for statutory deadlines and claim/registration status). These are the registration-specific
  instantiation of the same notification-channel candidate already proposed cross-cuttingly; not
  written as a separate row here.
- **New this reconciliation pass — `REG-EXP-027`** (remote/alternative provision for hinterland or
  interior-region self-employed persons who cannot easily access an NIS office) and **`REG-EXP-056`**
  (a remote or representative signature-capture mechanism for rural and offshore/oil-rig workers)
  → **cross-cutting `BM-12`** (formal assisted-digital/offline-parity channel design accompanying any
  digitisation candidate, preserving in-person service). Both are registration-specific instances of
  the same "do not let digitisation exclude users without reliable access" design constraint `BM-12`
  already names; not written as a separate row.
- **New this reconciliation pass — `REG-EXP-023`** (define the correction workflow and approval
  authority when a contributor disputes their contribution record, e.g. an employer submitted under
  the wrong NIS number) → **cross-cutting `BM-15`** (digital data-correction/dispute-resolution
  workflow, with case tracking, a named decision authority, and a full audit trail). This is the same
  underlying gap cross-cutting's own `EXP-046` already surfaced (word-for-word the same scenario — an
  employer submitting contributions under the wrong NIS number) from a different discovery-register
  source; not written as a separate row.
- **New this reconciliation pass — `REG-EXP-052`** (resolve the legal standing and technical
  requirements for a GM digital signature under Guyanese law) directly corroborates cross-cutting
  `EXP-023` (the same digital-signature question, also raised there). Cross-cutting's own Benchmarker
  pass explicitly logged this as an **internal legal/scoping decision, not benchmarked**, because it is
  a "which standard does Guyanese law require" legal question rather than a discovered gap against
  which an external ICT/service standard can be genuinely cited (see cross-cutting
  `04_enhancements.md`'s research-gap section). The same reasoning applies here — not re-benchmarked.

## Research gap (logged, not enhanced)

- **A citable standard for the specific registration-approval geographic bottleneck** (the Senior
  Inspector step being Georgetown-only, per `REG-PROC-7`) — beyond the general workflow/SLA-visibility
  benchmark cited in REG-04, no source was found addressing single-location approval bottlenecks in
  social-security registration specifically (as distinct from generic service-standard "reliable
  service" guidance). REG-04's rationale notes this is a policy/staffing question, not purely a
  digitisation one, and is not further benchmarked here.
- **The three forms attested only by reference** (`R400F5`/`R400F5A`/`R400F6`, gap-ledger item 6,
  human-accepted as a logged gap and not chased) and the unopened `NIS Card Template.PNG` (gap-ledger
  item 3) remain unsourced for their field content — REG-09 (new, this pass) answers the adjacent
  "should a digital card/certificate exist at all" question the expectations file (`REG-EXP-045`) now
  raises, but does **not** close this original research gap; the physical card's exact layout is still
  unsourced and would need the template OCR'd/inspected before any as-is content claim could be made.
- **Registration-specific expectations with no corresponding Benchmarker enhancement, by design, not
  oversight** — these are internal business-rule, policy, or Composer/architect scoping decisions for
  the Arbiter rather than a discovered gap needing an external-standard citation:
  - `REG-EXP-046` (obtain a legally reviewed Privacy Policy/Terms of Use) — a legal deliverable, not
    an ICT-standard gap.
  - `REG-EXP-049` (centralised-vs-partitioned multi-office data architecture) — a Composer/architect
    data-architecture decision, adjacent to cross-cutting `BM-07` but not independently benchmarked.
  - `REG-EXP-060` (add a "Trade Name" field to the Employer form; telephone/email fields to the
    Self-Employed form) — specific field additions, a data-model design decision, not an
    external-standard gap.
  - `REG-EXP-003`/`REG-EXP-004`/`REG-EXP-006`/`REG-EXP-007`/`REG-EXP-008`/`REG-EXP-012`/`REG-EXP-013`/
    `REG-EXP-014`/`REG-EXP-019`/`REG-EXP-021`/`REG-EXP-022`/`REG-EXP-024`/`REG-EXP-025`/`REG-EXP-026`/
    `REG-EXP-028`/`REG-EXP-030`/`REG-EXP-032`/`REG-EXP-036`/`REG-EXP-037`/`REG-EXP-038`/`REG-EXP-039`/
    `REG-EXP-040`/`REG-EXP-053`/`REG-EXP-055` — business-rule definitions, policy calls, or process
    documentation commitments (compliance-check sequencing, document checklists, change-of-ownership
    procedure, branch registration, rejection/resubmission rules, enforcement procedures, exception
    scenarios, beneficiary/name-change/dispute workflows, VC number format/cessation/increase rules,
    acceptable-ID-type breakdown, the one-number-per-person and VC-flow-placement design rules, and the
    foreign-national/illegal-entrant policy gap explicitly flagged "above our pay grade") — none of
    these is a digitisation/ICT-standard gap an external benchmark can genuinely close; they are SME/
    policy answers the Arbiter needs, not enhancement candidates.
  - `REG-SIG-005` (R400F5 R0 listed on NIS's Downloads page) is a lead for the Excavator/Auditor's
    still-open gap ledger item, not a Benchmarker enhancement target — no action taken on it here,
    consistent with the Listener's own framing.

---

## GATE — AWAITING HUMAN REVIEW

**Every row in the main table (`REG-01`–`REG-09`) carries `mode: enhancement`, `status: candidate`, a
specific as-is gap citation (node id, gap-ledger item, contradiction-log reference, or — for the three
new rows this pass, where the certified as-is graph itself has no independent node — a specific
expectations-file citation), a rationale, and at least one live benchmark URL.** No row is presented
as an extracted fact, an as-is item, or a decision — per the standing guardrail, an unsourced "best
practice" was never written here; items that could not be cited precisely enough were logged as
research gaps instead of being asserted.

**What changed in this reconciliation pass (2026-07-08):**
- **Cross-referenced:** 4 of the original 6 enhancements (`REG-02`, `REG-04`, `REG-05`, `REG-06`) now
  carry an added stakeholder-intent and/or external-signal cross-reference in their "addresses" cell,
  strengthening the original as-is citation with a matching `REG-EXP-`/`REG-SIG-` id where a genuine,
  specific match exists. **2 items (`REG-01`, `REG-03`) found no genuine match** in the expectations
  file and were left exactly as originally written rather than force one. No existing row's
  enhancement, original as-is gap, benchmark source, or `id` was altered, removed, or renumbered.
- **3 new candidates added (`REG-07`–`REG-09`)**, each sourced independently this pass: `REG-07`
  (digital document-verification-flag workflow, replacing manual "Y-flag" sighting, sourced to GOV.UK
  GPG45), `REG-08` (Unicode/extended-character name support plus an alias/call-name field, sourced to
  W3C "Personal names around the world" and the GOV.UK Design System "Names" pattern), and `REG-09`
  (a digital NIS card/verifiable-credential option, sourced to the W3C Verifiable Credentials Data
  Model v2.0).
- **3 further findings cross-referenced to existing cross-cutting rows, not written as new rows**:
  `REG-EXP-047`/`REG-EXP-048` (notifications) → cross-cutting `BM-10`; `REG-EXP-027`/`REG-EXP-056`
  (hinterland/remote/offshore access) → cross-cutting `BM-12`; `REG-EXP-023` (contribution-record
  dispute/correction) → cross-cutting `BM-15`. One further item, `REG-EXP-052` (GM digital-signature
  legal standing), corroborates cross-cutting `EXP-023`, which cross-cutting's own Benchmarker pass
  already logged as an internal legal/scoping decision rather than a benchmarkable ICT gap — the same
  treatment is applied here, not re-benchmarked.
- **One finding folded into an existing row rather than spawning a new one:** `REG-EXP-018`/
  `REG-EXP-062`/`REG-EXP-065` (automated name+DOB / business-name+owner duplicate-detection at
  application time) is now covered inside REG-05's updated rationale as an application of the same
  data-quality-at-entry discipline, explicitly distinguished from cross-cutting `BM-03`'s national
  biometric/ID de-duplication initiative (not re-proposed, per this pass's standing instruction).
- **Expectations/signals with no corresponding enhancement, and why:** logged in full in the
  research-gap section above — in short, a legal deliverable (`REG-EXP-046`), a Composer/architect
  data-architecture scoping decision (`REG-EXP-049`), a data-model field-addition decision
  (`REG-EXP-060`), roughly two dozen business-rule/policy-definition items the Arbiter/SME must answer
  directly rather than an ICT standard closing (listed individually above), and `REG-SIG-005` (an
  Excavator/Auditor gap-ledger lead, not a Benchmarker target).

**Guardrails observed (both passes):**
- No bespoke NIS login/SSO proposed — the one authentication-adjacent finding (REG-01) is scoped to
  pre-authentication bot-abuse mitigation on a specific form, and explicitly distinguished from the
  already-decided shared Keycloak layer (`BM-01A`).
- Biometric/national-ID de-duplication (`BM-03`) not re-proposed; the identity-adjacent finding here
  (REG-05, including the newly-folded-in duplicate-matching aspect) is scoped narrowly to
  NIS-controlled field/record validation at entry, a different and NIS-controllable problem, and REG-09
  (digital credential format/delivery) is likewise explicitly distinguished from `BM-03`'s
  biometric/national-ID scope.
- Findings that are direct instantiations of already-decided cross-cutting candidates (`BM-08` RBAC,
  `BM-05` rules-as-code, `BM-07` MDM, `BM-10` notifications, `BM-12` assisted-digital, `BM-15`
  dispute/correction) are recorded as cross-references, not duplicate rows.

**Summary:** 9 candidate enhancements total (`REG-01`–`REG-09`) gap-analysed against the certified
67-node/68-edge `registration` as-is baseline and its gap ledger/contradictions log, and now also
cross-checked against the complete 65-item/5-signal `03_expectations.md`. Benchmarked against OWASP's
Automated Threats catalogue and Authentication Cheat Sheet, the GovStack Registration and Workflow
Building Block specifications, ISSA Guidelines (Coverage Extension registration-facilitation, ICT
Interoperability, ICT Master Data Quality Management, Service Quality data quality), the GOV.UK
Service Standard, GOV.UK GPG45 identity-proofing guidance, the GOV.UK Design System's Names pattern,
the W3C "Personal names around the world" i18n guidance, the W3C Verifiable Credentials Data Model
v2.0, ISO 3166, and the UK Data Standards Authority's Standards Catalogue. 4 of the original 6 rows
now carry a genuine stakeholder-intent and/or external-signal cross-reference; 2 (`REG-01`, `REG-03`)
do not, for lack of a real match, and remain flagged as such rather than forced. 6 further
expectations-file findings are cross-referenced to already-decided cross-cutting rows (`BM-10`,
`BM-12`, `BM-15`, plus corroborations of `BM-05`, `BM-07`/`BM-08` already noted) rather than duplicated,
and roughly two dozen remaining expectations items are logged as internal business-rule/policy/
architecture decisions with no genuine external-standard match, per the standing "a benchmark row
without a genuine match is worse than no row" guardrail. Every enhancement in this file — old and
new — remains `status: candidate`; none has been validated, decided, or promoted.

The Arbiter reviews every enhancement item-by-item — per CLAUDE.md, enhancements are never
auto-carried or tiered `auto`, regardless of how well-sourced or how strongly corroborated by
stakeholder intent. No further action from the Benchmarker; awaiting human/Arbiter review of this
file.
