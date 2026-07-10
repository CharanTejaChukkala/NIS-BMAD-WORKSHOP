# STORY REG-OFF-UX1 — UX | Officer console & on-prem PII panel — screen & state design

**Summary:** `UX | REG-OFF-UX1 | Officer console & on-prem PII panel — screen, interaction & state design`
**Issue Type:** Story · **Parent (Epic):** Officer Review (J-OFF) · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Design the officer console (non-PII chrome) and the embedded on-prem PII panel views, incl. all states — the contract for the Salesforce + React build.
*Layer / Team:* UX / Design.
*Screens:* O-01..O-09 (console); D-01..D-05 (PII panel).
*Acceptance Criteria:*
- The case screen clearly separates non-PII Salesforce chrome from the embedded on-prem PII panel (an "in-country / on-prem" affordance so staff know PII lives on-prem).
- Every applicable state designed: Load, OK, SysErr (incl. on-prem-fetch-failure in the panel), Dup, Block, Modal (sign-off confirm stating "issues a permanent number").
- WCAG 2.1 AA.
*States (designed):* Load, OK, SysErr, Dup, Block, Modal.
*Coverage (traceability):* UX for the officer journey; PII residency (client-side panel); touchpoints T-OFF1..4.
*Blockers:* NIS brand.
```
