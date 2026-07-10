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
*Coverage (traceability):* FR-04; touchpoint T-ER2.
*Blockers:* none.
```
