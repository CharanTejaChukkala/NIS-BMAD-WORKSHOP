# STORY REG-SEVC-06 — Programme | Foreign-national / illegal-entrant registration path

**Summary:** `Programme | REG-SEVC-06 | Foreign-national / illegal-entrant registration path`
**Issue Type:** Story · **Parent (Epic):** SE/VC/Credential · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Low

**Description:**
```
*Description:* Define and implement the registration path for foreign nationals / illegal entrants who gained employment (today handled ad hoc; flagged by NIS as a policy gap).
*Layer / Team:* Programme / Policy first, then build.
*Acceptance Criteria:* to be defined once the client provides the policy ruling; until then Guyanese-national registration proceeds without this path.
*Technical Context:*
- No endpoint/table/field detail exists to cite: Interface_Data_Design and ARCHITECTURE-SPINE deliberately carry no self-employed/VC-analogous API, screen, or ODS schema for this path.
- ARCHITECTURE-SPINE "Deferred" section lists **OD-1 foreign-national / illegal-entrant handling** as PENDING FROM CLIENT — a partial Phase-1 blocker; this story cannot be technically scoped until that policy ruling lands, so do not invent endpoints or fields ahead of it.
- Once policy is set, expect reuse of the same governed pipeline (AD-15) — the same `POST /registrations` Experience API shape, the same Salesforce case/persona-gate pattern (AD-5), the same `sys-ods` minting path (AD-4) — rather than a bespoke integration; no new System API is anticipated.
*Coverage (traceability):* REG-EXP-055.
*Blockers:* BLK-03 (PENDING FROM CLIENT — highest sensitivity).
```
