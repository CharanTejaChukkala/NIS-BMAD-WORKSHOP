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

*Coverage (traceability):* UX design for FR-04/05/06/06a/07; data-residency AD (PII to ODS, not Salesforce); employer touchpoint T-ER2.
*Blockers:* NIS brand not yet supplied (final visuals/contrast).
```
