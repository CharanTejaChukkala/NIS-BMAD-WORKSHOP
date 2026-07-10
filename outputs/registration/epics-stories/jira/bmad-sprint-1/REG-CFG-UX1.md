# STORY REG-CFG-UX1 — UX | NIS officer backend admin console — screen, interaction & state design

**Summary:** `UX | REG-CFG-UX1 | NIS officer backend admin console — screen, interaction & state design`
**Issue Type:** Story · **Parent (Epic):** BMAD Sprint 1 · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Design the NIS officer "backend" admin console — an internal, admin-gated screen set (distinct
from both the citizen-facing React portal and the officer case-review console, REG-OFF-UX1/REG-OFF-01..09)
where a `NIS_SystemAdmin_PS` user administers the configuration and access-control values this epic owns:
SLA/escalation timers, status-transition rules, rejection-reason codes, the office register, and Permission
Set/Role assignment per officer. Today these values only exist as Custom Metadata Type records and Permission
Set assignments configured through raw Salesforce Setup — this is the design contract for a purpose-built
screen so config changes don't require a Setup-literate admin every time.
*Layer / Team:* UX / Design.
*Depends on:* REG-CFG-01 (object model — the `Status__c` values this screen's transition editor governs), REG-CFG-02 (Permission Sets — what the RBAC tab assigns), REG-CFG-03 (Role Hierarchy — read-only tree view for context), REG-CFG-04 (CMTs — the records this screen's config tabs edit), REG-CFG-05 (Global picklists — kept in sync with the CMT edits, read-only visibility here). Companion design contract for a future build story (not yet in this epic — see Blockers).
*NEW SCREENS — not in the original 38-screen `EXPERIENCE.md` inventory (P-*/O-*/D-*):* this admin console is a net-new surface serving `NIS_SystemAdmin_PS` only; screen IDs below use an `ADM-*` prefix to avoid colliding with the existing inventory. Flag to the UX lead that `EXPERIENCE.md` should be amended to include these once approved.
*Screens (ADM-*):*
- **ADM-01 — Admin console home:** landing dashboard listing the 4 config domains (SLA & Escalation, Status Transitions, Rejection Reasons, Office Register) plus an RBAC tab; each tile shows an at-a-glance count (e.g. "6 active SLA rules", "7 status states, 0 unreachable") and a banner for any domain with an open blocker (e.g. Office Register shows the INFRA-004 "office count unconfirmed" banner).
- **ADM-02 — SLA & Escalation config table:** list of `REG_SLAConfig__mdt` rows (Persona_Type, Office_Type, SLA_Hours, Escalation_Hours, Active) with inline edit and add-row; validation prevents Escalation_Hours ≥ SLA_Hours.
- **ADM-03 — Status Transition matrix editor:** visual/tabular editor over `REG_StatusTransition__mdt` — current status → allowed-next values as a matrix or per-row multi-select; Phase-1 rows are editable, Phase-2-reserved states (the client's confirmed 16-state machine, REG-CFG-04) render greyed-out/locked with a "Phase 2" tag rather than being deletable or silently editable.
- **ADM-04 — Rejection Reasons & Document Types:** table over `REG_RejectionReasonConfig__mdt` (reason code, label, free-text-required flag, applicable persona types) and read-only visibility into `REG_DocumentType__mdt`/Global Value Set sync status (owned by REG-FND-05, not editable here — link out).
- **ADM-05 — RBAC assignment:** per-user view showing current stacked Permission Sets (checkboxes to add/remove, `NIS_[Role]_PS` list from REG-CFG-02) and a read-only Role Hierarchy tree (REG-CFG-03) for context on reporting/escalation visibility — this screen assigns Permission Sets only; it does not create/deactivate user accounts (that lifecycle action is REG-OPS-05, a different story/epic — this screen assumes the user already exists).
*Acceptance Criteria:*
- Given a user without `NIS_SystemAdmin_PS`, then the admin console is not reachable/visible at all (Block state) — not merely read-only; this is the highest-privilege screen in the system and must fail closed like every other tier (AD-13).
- Given ADM-02/03/04, then every edit is validated inline before save (FErr on invalid input, e.g. a status-transition row pointing at a status that doesn't exist) and a confirmation modal is required before deactivating or deleting any row that is currently referenced by an in-flight `Registration_Case__c` (a destructive-looking action on live config, not a cosmetic one).
- Given ADM-03, then Phase-2-reserved states render visibly locked, not merely omitted — an admin must be able to see the reserved rows exist and why they're not editable yet.
- Given ADM-05, then removing a Permission Set from a user takes effect on their NEXT session (per REG-CFG-02's JIT/session model), and the screen states this explicitly rather than implying instant revocation of an active session.
- Given any config domain with an open blocker (INFRA-004 for Office Register, BLK-04/gap G-2 for RBAC), then ADM-01's dashboard and the relevant tab both surface a persistent banner — never a silent gap.
- WCAG 2.1 AA across all ADM-* screens (this is an internal admin tool, not exempt from the accessibility floor UX-DR7).
*States (designed):* Load, Empty (no CMT rows yet — first-run seed prompt), OK, FErr (inline validation), Block (no `NIS_SystemAdmin_PS`), Modal (destructive-edit confirmation), SysErr.
*Traceability:* FR-38a/gap G-2 (RBAC administration surface), CS-10-equivalent (config-not-hardcoded — this is the human interface to that principle), NFR-06 (auditability — every ADM-* edit should write to `reg_audit`/Salesforce field history, cross-check with REG-OPS-04's audit-log viewer).
*Blockers:* no companion BUILD story exists yet in this epic to implement this design (this story is UX/design-only, matching the "UX story pairs with a separate build story" pattern used elsewhere in the repo, e.g. REG-FND-UX1↔REG-FND-03) — flagging so it isn't mistaken for complete; add a build story (e.g. REG-CFG-07) when ready to implement. Also shares BLK-04/gap G-2 (RBAC ratification) and INFRA-004 (office count) with REG-CFG-02/03/05.
```
