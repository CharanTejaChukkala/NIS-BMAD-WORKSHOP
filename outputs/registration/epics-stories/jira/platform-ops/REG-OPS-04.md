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
*Technical Context:*
- Backing table: `reg_audit` (§4) — who/when/what columns (NFR-06); mastered on-prem in the ODS (`mdm`), same tier as `reg_person`/`reg_employer`/`reg_identifier`.
- The `sys-ods` catalogue (§2.2) does not yet list a `GET /audit` op (existing ops: `/persons`, `/employers`, `/allocate`, `/allocate/{case_id}:ack`, `/duplicate-check`, `/reference/*`, `/ledger/{case_id}`) — this story requires a net-new paged read op on `sys-ods` (or an Experience-API passthrough), following the same pattern as `GET /ledger/{case_id}`.
- Residency/serving path mirrors the officer-pii-panel (AD-20): on-prem-served React component, client-side fetch through MuleSoft straight to ODS, never through Salesforce — because audit rows can carry PII (e.g., PII-view access records).
- RBAC: deny-by-default per tier (AD-13); scope to Keycloak roles (§5) such as `records_supervisor`, `chief_inspector`, `sys_admin`; a denied attempt must itself write a `reg_audit` row (self-referential audit).
- Exact `reg_audit` field list/lengths are not enumerated in the architecture docs (a §7-style open item) — confirm with the audit-store owner during implementation.
*Coverage (traceability):* NFR-06 (auditability — read side), NFR-11 (residency), FR-38a (role-gated).
*Blockers:* none.
```
