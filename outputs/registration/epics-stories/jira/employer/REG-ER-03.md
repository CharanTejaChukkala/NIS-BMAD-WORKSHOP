# STORY REG-ER-03 — React | Employer contact & address capture

**Summary:** `React | REG-ER-03 | Employer contact & address capture`
**Issue Type:** Story · **Parent (Epic):** Employer Registration (J-ER) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* The employer provides contact and address details so NIS can reach them.
*Layer / Team:* React (public portal).
*Screen:* P-08 Contact & address.
*Fields:* contact person; telephone; e-mail; business address (up to 3 lines).

*Interface (this story):* PATCH /registrations/{id} autosave; persists (via Mule) to ODS reg_employer_basic(address_1..3, phone, e_mail_address) and reg_employer_owner(name/title/phone) where relevant.

*Depends on:* REG-ER-UX1 (design); REG-ER-02.

*Acceptance Criteria:*
- Given P-08, when the employer enters contact person, telephone, e-mail and address(es), then fields validate inline (e-mail RFC; telephone format).
- Given valid input, then the draft autosaves; when offline, the change is queued (banner).

*States:* OK, FErr, SysErr, Off.

*Technical Context:*
- Experience API: `PATCH /registrations/{id}` (§2.1) — same autosave op as REG-ER-02, different field subset.
- Field -> table mapping via `sys-ods PATCH /employers` (§2.2):
  - business address (lines 1-3) -> `reg_employer_basic.address_1/2/3` <- `ER_BASIC.ADDRESS_1/2/3` CHAR X(25) each (REG-DE-26)
  - telephone -> `reg_employer_basic.phone` <- `ER_BASIC.PHONE` NUM picture ^^^^^^^ (REG-DE-26)
  - e-mail -> `reg_employer_basic.e_mail_address` <- `ER_BASIC.E_MAIL_ADDRESS` CHAR X(40) (REG-DE-26)
  - contact person (name/title) -> `reg_employer_owner.name`/`title` <- `ER_OWNER.NAME` CHAR X(40) / `ER_OWNER.TITLE` CHAR X(20) (REG-DE-28); if the contact's own phone differs from the business line, it maps to `reg_employer_owner.phone` <- `ER_OWNER.PHONE` NUM picture ^^^^^^^ (REG-DE-28)
- No Salesforce or Mayan calls in this story; PII stays in the ODS per AD-20.

*Coverage (traceability):* FR-04; touchpoint T-ER2.
*Blockers:* none.
```
