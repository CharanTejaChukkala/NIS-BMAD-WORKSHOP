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
*Coverage (traceability):* FR-03, FR-21, FR-22, FR-23; REG-EXP-040.
*Blockers:* none.
```
