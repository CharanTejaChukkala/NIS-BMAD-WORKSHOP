# STORY REG-CFG-02 — Salesforce | Profiles & permission sets — RBAC access model

**Summary:** `Salesforce | REG-CFG-02 | Profiles & permission sets — org-wide role access model`
**Issue Type:** Story · **Parent (Epic):** BMAD Sprint 1 · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* Build the two-profile + stacked-permission-set security model that grants Salesforce access to every user type — portal citizen/employer AND every internal NIS role — matching the client's confirmed RBAC architecture (adapted onto our objects/roles). Platform substrate: not officer-specific — the same two profiles gate portal users in Epic 2/3/8 too.
*Layer / Team:* Salesforce (Security).
*Depends on:* REG-FND-01 (Keycloak roles/claims), REG-FND-02 (deny-by-default RBAC tiers) — both Foundation epic; REG-CFG-01 (objects the permission sets grant access to). **Consumed by:** every epic's Salesforce stories (REG-ER-08, REG-EE-07, REG-OFF-01..09, REG-SEVC-02/03) — this is that story's (REG-FND-02's) Salesforce-tier implementation, built once.
*Source — CONFIRMED against client's TDD Part 7 (Keycloak/RBAC), still [PROVISIONAL] pending NIS ratification (client's own GAP-REG-002):*
*Acceptance Criteria:*
- Given a portal citizen/employer, then they hold ONLY a minimal base profile (no case/document/duplicate object access beyond their own records) — all real capability comes from Permission Sets, never Profile-level grants.
- Given an NIS officer, then they hold the minimal internal base profile plus one or more stacked Permission Sets matching their role; a Chief Inspector holds RecordsClerk + Inspector + SeniorInspector + ChiefInspector permission sets simultaneously (cumulative capability).
- Given a role change, then it is made by Permission Set (re)assignment only — never a Profile change or a deployment.
- Given the Role & Access Matrix confirmation from NIS lands, then the Permission Set object/field grants below are reviewed and adjusted before this configuration reaches Production (this story's output is explicitly [PROVISIONAL] until then).
*Technical Context:*
- **Two-profile model (confirmed pattern, adopt as-is):** `NIS_ExperienceCloudContributor` (all portal citizen/employer users; `Registration_Case__c`: Read+Create own only; `Verification_Item__c`: Create; no standard tabs — navigation is React-driven, not Salesforce tabs; API access disabled) and `NIS_InternalMinimum` (all NIS staff; zero object access at profile level; login restricted to NIS network IP ranges + business hours, admin exempt).
- **Permission Sets — one per role, stacked, `NIS_[Role]_PS` naming (adapted from client's confirmed 10-role list to our roles; roles beyond our current REG-FND-01 12-role list are called out below as additions to consider):**
  | Permission Set | Grants (cumulative) |
  |---|---|
  | `NIS_RecordsClerk_PS` | `Registration_Case__c`: R/C/E; `Verification_Item__c`: R/C/E (own); `Duplicate_Flag__c`: R/C/E |
  | `NIS_RecordsSupervisor_PS` | Inherits RecordsClerk + `Registration_Case__c`: Approve (baseline sign-off, REG-OFF-06) |
  | `NIS_Inspector_PS` | `Registration_Case__c`: R/E (limited fields per FLS); `Verification_Item__c`: R |
  | `NIS_SeniorInspector_PS` | Inherits Inspector + `Registration_Case__c`: R/E/Approve (Georgetown-only, `senior_inspector_gt` claim gate, REG-OFF-09) |
  | `NIS_ChiefInspector_PS` | Inherits SeniorInspector + `Registration_Case__c`: Approve/Reject/View All; `Duplicate_Flag__c`: R/E |
  | `NIS_OfficeManager_PS` | Records-officer-equivalent + rejection authority at local (non-Georgetown) offices — **our `office_manager` Keycloak role maps here, NOT to the client's Georgetown "Head Office Manager" tier below; see the naming-ambiguity note.** |
  | `NIS_GeneralManager_PS` | All internal permissions + `Registration_Case__c`: Approve (VC sole approver), View All, Delete (audited) |
  | `NIS_AuditOfficer_PS` **(new — not in our current REG-FND-01 role list)** | Read-All on all four case-model objects; no Create/Edit/Delete on any; outside the approval/reporting hierarchy by design (REG-CFG-03) |
  | `NIS_SystemAdmin_PS` | All objects R/C/E/D; CMT R/C/E; Permission Set/Queue/rate-table/user management |
- **⚠ Naming ambiguity to resolve (found cross-referencing client docs):** the client's Registration FRD describes an "Office Manager (Local Offices)" role (records-officer fallback + local rejection authority) separately from the TDD's "Head Office Manager" (HOM, a Georgetown escalation-chain approval tier, step 4 of 5 in the full Phase-2 approval chain). Our current `office_manager` Keycloak role (REG-FND-01) reads as the FRD's *local* Office Manager. If Phase 2 (REG-VI-03, Epic 7) later needs the full 5-tier chain, a distinct `head_office_manager` (and `operations_manager`) role/claim will need adding — don't conflate them now.
- **JIT provisioning (confirmed pattern, REG-FND-01):** portal users get the base profile only via JIT; NIS staff accounts are pre-created manually by `NIS_SystemAdmin_PS` (not JIT) to guarantee correct Permission Set + queue assignment on day one.
*Coverage (traceability):* FR-38a (core role-gating), gap G-2 (RBAC grant cells — this is the confirmed-but-provisional draft), NFR-02/06.
*Blockers:* BLK-04/gap G-2 — NIS has not yet ratified the definitive role list; treat every grant above as [PROVISIONAL] until then (matches client's own stated gate on this exact deliverable).
```
