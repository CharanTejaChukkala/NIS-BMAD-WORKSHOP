# STORY REG-OPS-04 — React | Audit-log viewer (admin, on-prem)

**Summary:** `React | REG-OPS-04 | Audit-log viewer — search who/when/what (on-prem, admin-gated)`
**Issue Type:** Story · **Parent (Epic):** Platform & Operations · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* We write an audit record for every issuance, verification, sign-off, rejection, override and PII access — but nobody can READ it. Provide an on-prem, admin-gated viewer so NIS supervisors/auditors can answer "who did what, when, to which case".
*Layer / Team:* React (served on-prem, like the PII panel) + Mule + ODS.
*Interface:* GET /audit?caseRef=&actor=&action=&from=&to= (paged) via the on-prem Mule Experience endpoint; reads the ODS audit store. Audit data can reference PII, so the viewer follows the SAME residency path as the PII panel — on-prem served, client-side fetch, never through Salesforce.
*Depends on:* Foundation (audit store); REG-OPS-02 (environments/connectivity); RBAC (REG-FND-02).
*Acceptance Criteria:*
- Given an authorised auditor/supervisor role, then they can search audit entries by case reference, actor, action type and date range, with paged results.
- Given an unauthorised role, then access is denied (deny-by-default) and the attempt is itself audited.
- Given an audit entry, then it shows who, when, what action, and the affected case/record — sufficient to reconstruct a decision trail (issuance, verification, sign-off, rejection, duplicate override, PII view).
- Given the viewer, then it is served on-prem and never routes audit/PII data through Salesforce.
*States:* Load, Empty, OK, FErr(filter), SysErr.
*Coverage (traceability):* NFR-06 (auditability — read side), NFR-11 (residency), FR-38a (role-gated).
*Blockers:* none.
```
