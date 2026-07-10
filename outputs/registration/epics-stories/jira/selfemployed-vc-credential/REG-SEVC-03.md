# STORY REG-SEVC-03 — Salesforce/React | Voluntary Contributor registration

**Summary:** `Salesforce | REG-SEVC-03 | Voluntary Contributor — eligibility + direct-to-GM approval`
**Issue Type:** Story · **Parent (Epic):** SE/VC/Credential · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* VC registration for existing holders only, with eligibility check and GM-sole approval.
*Layer / Team:* React (portal) + Salesforce (approval) + Mule (rules).
*Forms & documents (NIS):* R400F1 VC R0 (Application for Certificate of Voluntary Insurance); on approval R400F5 VC R0 (Notice of Issue, GM-signed); on rejection R400F6 VC R0 (Notice of Disallowance, GM-signed); R400F7 VC R0 (Payment Voucher).
*Eligibility (from records):* holder of a NIS number; was employed/self-employed; >=100 paid contributions; applies within 1 year of last employment.
*DATA DEPENDENCY:* the >=100-paid-contributions check requires CONTRIBUTION HISTORY, which is owned by the Contributions capability (cross-capability boundary) — during coexistence it may only exist in NIMS. The eligibility check must read it via the agreed interface (or fall back to manual records-officer verification until the data is available digitally). Verification method (automated vs manual) is itself an open NIS question (REG-EXP-031).
*Acceptance Criteria:*
- Given the portal, then the VC option appears ONLY to existing NIS-number holders (never on the new-user flow).
- Given an application, then eligibility is checked and it routes directly to the General Manager (sole authority; bypasses the Inspector chain).
- Given the outcome, then R400F5 VC R0 (issue) or R400F6 VC R0 (disallowance) is generated.
*Technical Context:*
- Eligibility check calls `sys-rules POST /evaluate` (Interface_Data_Design §2.2, BM-05) — VC eligibility rule ≥100 paid contributions within 1 year of last employment (FR-21); Salesforce invokes it directly per-step (no Process tier, AD-19).
- GM-sole approval is the AD-5 persona gate for VC (FR-22): a GM sign-off assertion (case_id + approver identity) must reach `sys-ods POST /allocate` before any number mints; this bypasses the Inspector→Senior(GT)→Chief chain used for employed/employer cases.
- The ≥100-contributions figure is a cross-capability data dependency (also flagged in this story's own description and in the spine's Deferred section, gap G-7): `sys-rules /evaluate` must source contribution history from the Contributions capability's data (via the agreed interface, or NIMS during coexistence) rather than reimplement it locally (AD-12) — verification method (automated vs manual fallback) is itself open (REG-EXP-031).
- Outcome notice goes via `sys-notify POST /notify` (BM-10) to produce R400F5 VC R0 (issue) / R400F6 VC R0 (disallowance); GM digital-signature legal standing is a separate go-live blocker (NFR-04, AD-16) not resolved by this story.
*Coverage (traceability):* FR-03, FR-21, FR-22, FR-23; REG-EXP-040.
*Blockers:* none.
```
