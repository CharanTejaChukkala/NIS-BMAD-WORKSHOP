# STORY REG-ER-02 — React | Employer business details capture with real-time validation

**Summary:** `React | REG-ER-02 | Employer business details capture with real-time validation`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The employer enters business details on the first wizard step with inline validation, so errors are caught before submission and the draft is saved to the on-prem ODS.
*Layer / Team:* React (public portal).
*Screen:* P-07 Business details.
*Fields:* legal business name; Trade Name; entity type (sole trader | partnership | incorporated | cooperative); TIN; business-registration/incorporation number; **business-activity description** (free text, maps legacy ACTIVITY_TYPE); region/district (address).
*IMPORTANT (from records, REG-PROC-6):* Compliance District / Industry Code / Sector Code are "FOR OFFICIAL USE ONLY" — assigned by the NIS OFFICER during review (see REG-OFF-04), NOT entered by the applicant. The applicant only describes their business activity.

*Interface (this story):*
- GET /reference/{entityTypes|regions|districts|sectors|industryCodes} to populate pick-lists.
- PATCH /registrations/{id} to autosave the draft; the draft persists (via Mule) to ODS reg_employer(name, trade_name, district_code, region_code) and reg_employer_basic(industrial_code, sector_code, ...). PII stays in the ODS — never in Salesforce.
- Validation is authoritative server-side; client checks are UX hints.

*Depends on:* REG-ER-UX1 (design); REG-ER-01 (account); REG-ER-07 (Mule API); REG-ER-09 (ODS schema).

*Forms & documents (NIS):* this screen digitizes Form **R400F1 R1** — "Application for Registration as Employer".

*Acceptance Criteria:*
- Given P-07, when the employer enters the fields, then TIN (9-digit), e-mail, date, and region/district validate on blur with an inline marker plus a form-level error summary (no popup for validation).
- Given an entity type is selected, then it drives the later document checklist (REG-ER-04).
- Given a group / multi-branch employer, then registration supports the confirmed number-vs-sub-code rule.
- Given valid input, when the employer proceeds, then the draft autosaves to the ODS.
- Given the device is offline, then the step remains usable and the change is queued (offline banner).

*States:* Load, OK, FErr, SysErr, Off, Block. (Definitions in the Epic.)

*Technical Context:*
- Experience API: `PATCH /registrations/{id}` (§2.1, wizard-step autosave, PII->ODS) for all field writes on this screen; pick-lists via `GET /reference/{list}` (entityTypes/regions/districts/sectors/industryCodes), backed by `sys-ods GET/POST /reference/*` over the governed `reg_refdata` table (REG-DE-1..11).
- Mule forwards to `sys-ods PATCH /employers` (§2.2), which writes:
  - legal business name -> `reg_employer.name` <- legacy `ER_MASTER.NAME*` CHAR X(40) (REG-DE-25)
  - Trade Name -> `reg_employer.trade_name` <- `ER_MASTER.TRADE_NAME*` CHAR X(40) (REG-DE-25)
  - region/district -> `reg_employer.region_code` <- `ER_MASTER.REGION_CODE` CHAR X(2); `reg_employer.district_code` <- `ER_MASTER.DISTRICT_CODE` CHAR X(3) (REG-DE-25)
  - business-activity description -> `reg_employer_basic.activity_type` <- `ER_BASIC.ACTIVITY_TYPE` CHAR X(50) (REG-DE-26)
  - TIN -> `reg_employer_tin.tin` <- `ER_TIN.TIN` CHAR X(9) (REG-DE-29)
  - entity type; business-registration/incorporation number -> no legacy `ER_*` equivalent; new ODS-canonical fields (REG-ER-09's schema is a design deliverable, not restricted to legacy fields)
- Industrial Code (`reg_employer_basic.industrial_code` <- `ER_BASIC.INDUSTRIAL_CODE` CHAR X(4)) and Sector Code (`reg_employer_basic.sector_code` <- `ER_BASIC.SECTOR_CODE` CHAR X(2)) are written later by the OFFICER (console), not this screen — do not wire applicant PATCH payloads to these columns.
- No Salesforce object exists yet at this stage — `Registration_Case__c` is created only at submit (REG-ER-06); this screen writes only to the ODS draft.

*Coverage (traceability):* FR-04, FR-05, FR-06 (Trade Name), FR-06a (group/branch); touchpoint T-ER2.
*Blockers:* SOFT-03 (exact per-field validation rules/lengths to confirm with NIS).
```
