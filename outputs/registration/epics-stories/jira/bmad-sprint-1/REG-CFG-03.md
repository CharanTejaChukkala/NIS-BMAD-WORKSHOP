# STORY REG-CFG-03 — Salesforce | Role hierarchy — reporting & escalation visibility

**Summary:** `Salesforce | REG-CFG-03 | Role hierarchy — reporting & escalation visibility`
**Issue Type:** Story · **Parent (Epic):** BMAD Sprint 1 · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Configure the Salesforce Role Hierarchy (distinct from Permission Sets — this governs record-visibility inheritance, not object/field access) to mirror the NIS approval/escalation structure. Platform substrate: the visibility backstop applies wherever a case is owned — Employer, Employed-Person, Officer and Self-Employed/VC cases alike.
*Layer / Team:* Salesforce (Security).
*Depends on:* REG-CFG-02 (Permission Sets — Role Hierarchy is a separate, additional visibility layer on top of PS grants and the territory/office sharing rule, REG-FND-10/REG-OFF-09).
*Source — CONFIRMED against client's TDD Part 7 §8.3, still [PROVISIONAL] pending NIS ratification (GAP-REG-002):*
*Acceptance Criteria:*
- Given the Role Hierarchy, then a General Manager can see every case owned by any role below them in the tree, without needing an explicit sharing rule for each level (Salesforce's built-in hierarchy-based visibility).
- Given the Audit Officer role, then it is deliberately placed OUTSIDE the reporting hierarchy — an auditor must never gain upward operational-case visibility just by virtue of an audit function.
- Given a case escalation (REG-OFF-09), then the Role Hierarchy is what makes the escalated case visible to the receiving role once queue/territory reassignment happens — the hierarchy is the visibility backstop, the queue reassignment is the routing action.
*Technical Context:*
- **Confirmed hierarchy tree (adapt role names per REG-CFG-02's naming-ambiguity note — `office_manager` in our model sits at the LOCAL tier, not the Georgetown HOM tier shown here for the full Phase-2 chain):**
  ```
  CEO_Level (not used operationally)
  └── GeneralManager
      └── OperationsManager        (Phase-2 role, Epic 7 REG-VI-03 — not yet in our Phase-1 role list)
          └── HeadOfficeManager    (Georgetown escalation tier — distinct from our local office_manager, see REG-CFG-02)
              └── ChiefInspector
                  └── SeniorInspector
                      └── Inspector
                          └── RecordsSupervisor
                              └── RecordsClerk
  (separate branches, NOT in the reporting tree — deliberately no upward visibility via hierarchy)
  ├── AuditOfficer     (read-only; independence from operational chain is the point)
  └── SystemAdmin      (system access; not a case-approval role)
  ```
- **Why this matters distinctly from Permission Sets:** Permission Sets grant object/field CRUD; Role Hierarchy grants record VISIBILITY inheritance up the tree regardless of PS. A user could theoretically hold `NIS_GeneralManager_PS` capability grants but still not see a specific record without either the hierarchy placing them above the owner, or an explicit sharing rule (REG-FND-10/REG-OFF-09's territory-based Criteria Sharing Rule) — the two mechanisms are complementary, not redundant.
- **Phase-1 scope:** build the hierarchy for the roles Phase 1 actually uses (RecordsClerk → RecordsSupervisor → Inspector → SeniorInspector → ChiefInspector → office_manager(local) → GeneralManager, per REG-OFF-06's baseline sign-off chain) plus AuditOfficer/SystemAdmin as non-hierarchy branches. Reserve `HeadOfficeManager`/`OperationsManager` placeholders for Phase 2 (REG-VI-03) rather than omitting them entirely, so the tree doesn't need restructuring later.
*Coverage (traceability):* NFR-06 (auditability — Audit Officer's deliberate hierarchy exclusion), FR-24a (baseline sign-off visibility), REG-PROC-7.
*Blockers:* BLK-04/gap G-2 (same NIS ratification dependency as REG-CFG-02 — shared source document).
```
