# STORY REG-SEVC-UX1 — UX | Self-employed & Voluntary-Contributor screens — design

**Summary:** `UX | REG-SEVC-UX1 | Self-employed & Voluntary-Contributor screens — design & states`
**Issue Type:** Story · **Parent (Epic):** SE/VC/Credential · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Design the self-employed and VC journey screens and states (light until scheduled).
*Layer / Team:* UX / Design.
*Acceptance Criteria:* SE uses the insured-person account with Self-Employed=Yes; VC entry is behind existing-holder sign-in ONLY (never on the new-user flow); states designed per the standard state model; WCAG 2.1 AA.
*Technical Context:*
- Form rendering source: `GET /metadata/forms/{type}` (Interface_Data_Design §2.1) for `type=self-employed` and `type=vc` drives field defs/validation for the React wizard — design against this contract, not a hardcoded form.
- Self-employed fields to design for (legacy carry, REG-DE-19/20 `IP_SELF_EMPLOYED`/`IP_SELF_EMPLOYED2`): phone, address 1-3, industrial code, office, district code, startup date, trade name — plus the account-level Self-Employed Yes/No toggle.
- VC entry gating: no dedicated "existing-holder" check endpoint is defined in Interface_Data_Design; design should assume gating derives from the signed-in session/`GET /me/registrations` (portal already knows the applicant holds a NIS number) — confirm the exact mechanism with the Salesforce/Mule teams before finalizing the flow.
- Credential/number view screen (D-05) is backed by `GET /credentials/{ref}`; note digital-credential format is explicitly deferred (OD-9, ARCHITECTURE-SPINE), so that screen's content model may still change.
*Coverage (traceability):* UX for FR-03 (VC placement), self-employed flow.
*Blockers:* NIS brand.
```
