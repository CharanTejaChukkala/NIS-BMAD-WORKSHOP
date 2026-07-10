# EPIC — Employer Registration (J-ER)

**Summary:** `Epic | Employer Registration (J-ER) — register a business online and issue an Employer Number`
**Issue Type:** Epic · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

> This Epic description is **self-contained** — it carries the interface catalogue and UX guidelines the
> child stories rely on, so developers and testers need nothing outside Jira. Each child story inlines its
> own specific slice and links back here.

**Description:**
```
*Goal:* Enable an employer to register its business online and, after officer sign-off, receive an auto-generated Employer Registration Number — replacing the paper R400F1 process. Personas: Employer (self-service, React portal); NIS Records/Inspector staff (officer console — separate Officer epic).

*Platform (context):* React public portal (in-browser, in Guyana) -> on-premise MuleSoft integration API -> PostgreSQL ODS (master data + minting, holds ALL PII) + Mayan (documents) + Salesforce (process/case, NON-PII only). Auth = Keycloak SSO (OIDC + PKCE). PII must never be stored in, transit, or render through Salesforce (Guyana data-sovereignty).

===================== INTERFACE CATALOGUE (employer) =====================
MuleSoft Experience API (portal-facing; bearer Keycloak token on every call; JSON):
- POST   /registrations                         -> create draft {regType:"employer"}; returns {caseRef, odsRef}
- GET    /registrations/{id}                     -> load draft/record
- PATCH  /registrations/{id}                     -> update draft fields (autosave)
- POST   /registrations/{id}/submit              -> submit; creates Salesforce Case; returns {caseRef, status}
- POST   /registrations/{id}/documents           -> upload (multipart) -> Mayan; returns {docRef}
- DELETE /registrations/{id}/documents/{docRef}  -> remove draft document
- POST   /registrations/{id}/employees:bulk      -> CSV upload (async); returns {jobId}
- GET    /registrations/{id}/employees:bulk/{jobId} -> {rows:[{row,status,error}], accepted, rejected}
- GET    /reference/{list}                        -> versioned list (entityTypes, regions, districts, sectors, industryCodes, countries[ISO3166])

Backend (invoked by Salesforce/Experience via the integration API; not called by the browser):
- ODS  POST /duplicate-check {businessName, ownerName} -> {verdict:"none|possible", candidateRef?}  (NON-PII verdict only)
- ODS  POST /allocate {caseId}  (idempotent on caseId) -> {employerNumber}  (6-digit; ONLY the ODS mints)
- Mayan document store/retrieve; verification-flag PATCH

Error envelope (all Mule responses): { "error": { "code", "message", "field?", "traceId" } }

===================== DATA (employer) =====================
Salesforce (NON-PII, opaque refs only) — Registration_Case__c:
  Name(caseRef) · Channel__c(portal|console) · RegType__c=employer · Office__c/Territory · Status__c(Draft|Submitted|InVerification|DuplicateFlagged|Approved|Registered|Rejected) · ODS_Ref__c(opaque) · Approver__c · Submitted_At__c · RejectionType__c(automated|human) · RejectionReasonCode__c
  Children: Verification_Item__c(DocType__c, Status__c, MayanRef__c, VerifiedBy__c, VerifiedAt__c); Duplicate_Flag__c(Verdict__c, CandidateRef__c, Resolved__c)
  NO name/TIN/address/PII fields on any Salesforce object.

ODS (PostgreSQL, on-prem — holds PII) — reg_employer cluster:
  reg_employer(regno PK, name, trade_name, district_code, region_code, status)
  reg_employer_basic(regno FK, activity_type, industrial_code, sector_code, address_1..3, phone, fax, males_employed, females_employed, exp_mthly_income, date_of_registration, e_mail_address, ...)
  reg_employer_basic2(regno FK, ownership_code, previous_owner, date_of_acquisition, date_of_incorporation, ...)
  reg_employer_owner(regno FK, name, title, phone) · reg_employer_tin(regno FK, tin) · reg_employer_note(regno FK, date_note, note, initials)
  (UTF-8, extended lengths; Trade Name is a first-class field.)

===================== UX GUIDELINES (employer) =====================
Screens: P-07 Business details · P-08 Contact & address · P-09 Employees · P-10 Bulk-CSV upload & results · P-11 Documents · P-12 Review & submit · P-17 Confirmation. (Account: P-01..P-05 via Keycloak.)

STATE MODEL — every screen must implement its applicable states (a story is not done until each is built & tested):
- Load  : skeleton/spinner while fetching.
- Empty : no-data (e.g. no employees yet).
- OK    : success / proceed.
- FErr  : field validation error -> INLINE marker on the field (red border + icon + text, aria-invalid + aria-describedby) PLUS a form-level ERROR SUMMARY at top (focus moves to it). Never a popup for validation.
- SysErr: system/backend error -> inline BANNER (aria-live=assertive) with retry.
- Off   : offline/degraded -> BANNER "working offline, submission queued" (accept-and-acknowledge).
- Block : block-on-incomplete -> submit disabled with the list of what's missing.
- Dup   : duplicate flagged -> non-blocking banner; officer resolves (reversible).
- Modal : consequential confirm only (submit) -> confirmation dialog; NEVER for field validation.

NOTIFICATION/FEEDBACK RULES:
- Transient success (draft saved, uploaded, submitted) = TOAST (auto-dismiss, aria-live=polite), mirrored in the notifications log.
- Persistent system/status = inline BANNER.
- Consequential action = MODAL confirm.

ACCESSIBILITY FLOOR: WCAG 2.1 AA — full keyboard, screen-reader labels, focus management, error-by-text-not-colour, FULL UNICODE name rendering (accents/hyphens), low-bandwidth/assisted mode. All states (incl. error/empty/loading) must meet this.

VISUAL: theme via design tokens; final NIS brand pending (BLOCKED: brand not yet supplied).

===================== FORMS & DOCUMENTS (NIS, from records) =====================
The online employer flow digitizes / generates these actual NIS forms:
- R400F1 R1 — "Application for Registration as Employer" (the employer registration form itself).
- R400F2 R0 — "Notification of Registration of Employer" (generated + emailed on approval; carries the Employer Registration Number).
- R400F5 R0 — "List of Employed Persons for Registration" (bulk employee enrolment) + R400F5A R0 continuation sheet.
- R400F4 R0 — employee registration form (one per existing employee, submitted with the employer's list).
- R400F6 R0 — Social Security Card (issued to each registered employee).

Required documents at employer registration (Records Section list):
- application form (R400F1 R1); business registration OR certificate of incorporation / corporation documents; TIN certificate; one form of ID (ID card | valid passport | driver's licence | new Government ID).
- State-allowance employers (e.g. a judge employing domestic staff): form R400F1 R1 + ID only (no business registration).

Reference lookups (governed reference data): REGIONS_OF_GUYANA, WARDS_DISTRICTS_IN_GUYANA (applicant address), entity types, COUNTRIES (ISO 3166) — applicant-facing; SECTOR_CODES (ILO) and ILO_INDUSTRIAL_CLASSES — OFFICER-facing classification (assigned during review per REG-PROC-6 "FOR OFFICIAL USE ONLY", never applicant-entered; applicant supplies a free-text business-activity description → legacy ACTIVITY_TYPE).

Number: the Employer Registration Number is minted by the ODS (legacy CHK_FOR_UPDATE procedure over the TB_NEXT_NEWNO counter).

===================== BLOCKERS (relevant) =====================
- Privacy Policy & Terms text (go-live blocker) — affects Story REG-ER-06.
- GM digital-signature legal standing (go-live) — affects certificate issuance.
- Exact per-field validation rules/lengths to confirm with NIS.
- NIS brand for final visuals.
```

## Attachments (upload to the Jira epic before/at push)

> Reference documents the child stories cite but do not embed. Staged in `jira/_attachments/`. Attach these to the Jira epic so devs/testers need nothing outside Jira.

- [SPEC.md](../_attachments/SPEC.md) — specification kernel
- [glossary.md](../_attachments/glossary.md) — canonical terms
- [prd.md](../_attachments/prd.md) — product requirements (FRs/NFRs)
- [ARCHITECTURE-SPINE.md](../_attachments/ARCHITECTURE-SPINE.md) — architecture invariants (AD-*)
- [Interface_Data_Design.md](../_attachments/Interface_Data_Design.md) — API/interface & data design
- [EXPERIENCE.md](../_attachments/EXPERIENCE.md) — UX screen inventory & state matrix
- [DESIGN.md](../_attachments/DESIGN.md) — UX design tokens & components
