# STORY REG-ER-UX1 — UX | Employer registration wizard — screen, interaction & state design

**Summary:** `UX | REG-ER-UX1 | Employer registration wizard — screen, interaction & state design`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Produce the design & interaction spec for the employer registration wizard — layout, fields, flow, and every state — as the contract the React build implements. Design work, not build.
*Layer / Team:* UX / Design.
*Screens:* P-07 Business details, P-08 Contact & address, P-11 Documents, P-12 Review & submit, P-17 Confirmation.

*Fields to design (per screen):*
- P-07: legal business name; Trade Name; entity type (sole trader | partnership | incorporated | cooperative); TIN; business-registration/incorporation number; business-activity description (free text); region/district (address). NOTE: Compliance District / Industry / Sector codes are OFFICER-assigned during review (legacy "FOR OFFICIAL USE ONLY", REG-PROC-6) — do NOT design them as applicant inputs; design the officer classification into the console (O-04).
- P-08: contact person; telephone; e-mail; business address (up to 3 lines).
- P-11: entity-type document checklist (business registration/incorporation, TIN certificate, ID); upload control (PDF/JPG/PNG, <=5MB).
- P-12: read-only summary; Privacy Policy & Terms acceptance; submit.
- P-17: case reference; "what happens next"; SLA expectation.

*States to design (all applicable):* Load, OK, FErr (inline marker + form-level error summary), SysErr (banner), Off (offline/queued), Block (block-on-incomplete), Modal (submit confirm). See state definitions and notification rules in the parent Epic description.

*Acceptance Criteria:*
- Wireframe/layout and field set defined for each screen (P-07/08/11/12/17).
- Every applicable state above is designed — not only the happy path — including the error-summary and offline/queued patterns.
- Field validation uses inline markers + error summary (no popup for validation).
- Accessibility meets WCAG 2.1 AA (keyboard, focus order, labels, error-by-text-not-colour); accented/Unicode names render correctly.
- Uses design tokens (final visual pending NIS brand).

*Technical Context:*
- Downstream endpoints each screen's design must accommodate (Interface_Data_Design.md §2.1): P-07/P-08 -> `PATCH /registrations/{id}` (autosave; draft persists to `reg_employer`/`reg_employer_basic`/`reg_employer_owner`); P-11 -> `POST /registrations/{id}/documents` (multipart, -> `sys-mayan`) and `DELETE .../documents/{docRef}`; P-12 -> `POST /registrations/{id}/submit` (-> `Registration_Case__c`, §3); P-17 -> reads the returned `{caseRef, status}`.
- Field-to-legacy-column provenance the wizard must respect (so labels/lengths match the ODS target, REG-ER-09): legal business name/Trade Name <- `ER_MASTER.NAME*`/`TRADE_NAME*` CHAR X(40) (REG-DE-25); TIN <- `ER_TIN.TIN` CHAR X(9) (REG-DE-29); business-activity description <- `ER_BASIC.ACTIVITY_TYPE` CHAR X(50) (REG-DE-26); contact person/telephone/e-mail/address <- `ER_OWNER.NAME/TITLE/PHONE` (REG-DE-28) and `ER_BASIC.ADDRESS_1-3/PHONE/E_MAIL_ADDRESS` (REG-DE-26). Entity type and business-registration/incorporation number have no legacy equivalent — design them as new fields, not constrained by a legacy length.
- Compliance District/Industry/Sector codes are written only by the officer console (`reg_employer_basic.industrial_code`/`sector_code`), never by this wizard's PATCH payload — the design must not include input controls for them on P-07.
- P-11's document checklist maps 1:1 to `Verification_Item__c.DocType__c` rows (§3) created when the Salesforce case is built (REG-ER-08) — design the checklist item set to match what that object will enumerate.

*Coverage (traceability):* UX design for FR-04/05/06/06a/07; data-residency AD (PII to ODS, not Salesforce); employer touchpoint T-ER2.
*Blockers:* NIS brand not yet supplied (final visuals/contrast).
```
