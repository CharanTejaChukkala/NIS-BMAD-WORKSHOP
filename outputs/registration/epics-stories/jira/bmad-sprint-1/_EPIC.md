# EPIC — BMAD Sprint 1

**Summary:** `Epic | BMAD Sprint 1`
**Issue Type:** Epic · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

> Self-contained context for the child stories — devs/testers need nothing outside Jira. Tracked separately
> from Foundation (Epic 1) at the requester's preference, even though every story here is consumed by every
> persona epic (Employer, Employed-Person, Officer, Self-Employed/VC) the same way Foundation's identity/data
> substrate is — this epic is specifically the Salesforce case-model **configuration layer** (object model,
> security, workflow config) plus the **PostgreSQL on-premises infrastructure** the ODS runs on.

**Description:**
```
*Goal:* Configure the shared, non-PII Salesforce case-model layer that every registration journey reads/writes
(fields, record types, validation rules, profiles/permission sets, role hierarchy, Custom Metadata Types,
Global picklist value sets) and stand up the PostgreSQL on-premises infrastructure the ODS runs on. Outcome:
the object/security/config substrate and the database instance both exist, before any persona epic's
Salesforce or ODS stories can be verified end-to-end.

*Platform:* Salesforce (object model, security/config layer) + PostgreSQL on-prem (ODS instance). Same
data-sovereignty invariant as Foundation applies: no PII field on any Salesforce object (AD-20); the
PostgreSQL instance and all its data/backups stay in Guyana (NFR-11).

===================== SCOPE =====================
- Object model: Registration_Case__c / Verification_Item__c / Duplicate_Flag__c — fields, Record Types
  (one per persona), validation rules, trigger-handler pattern, Apex naming conventions (REG-CFG-01).
- Security: two-profile + stacked-permission-set model (portal + every internal role), Role Hierarchy for
  reporting/escalation visibility (REG-CFG-02/03) — [PROVISIONAL] pending NIS's Role & Access Matrix
  ratification (gap G-2/GAP-REG-002), same caveat as Foundation's REG-FND-02.
- Config: Custom Metadata Types for SLA/escalation timers and status-transition rules (no hardcoded
  thresholds), Global picklist value sets consolidating reused enumerations (REG-CFG-04/05).
- Data infrastructure: PostgreSQL on-premises instance — version, HA/replication, connection-pooling mode
  (session-mode required for the minter's SERIALIZABLE lock, see REG-FND-06/07), least-privilege DB roles,
  extensions, TLS, sizing, in-Guyana residency (REG-CFG-06).

===================== DEPENDENCIES ON FOUNDATION (Epic 1) =====================
- REG-CFG-01 depends on REG-FND-10 (Registration_Case__c scaffolding).
- REG-CFG-02 depends on REG-FND-01 (Keycloak roles/claims) and REG-FND-02 (deny-by-default RBAC tiers).
- REG-CFG-06 has no story dependency (day-0 infra) but REG-FND-04/06/07 (Foundation) need it running, and
  REG-OFF-12 (Officer epic, on-prem network topology) needs it reachable.
- This epic is buildable in parallel with the rest of Foundation once REG-FND-10/01/02 land — it is a
  config/infra layer on top of Foundation's scaffolding, not a blocking prerequisite for it.

===================== BLOCKERS =====================
- BLK-04/gap G-2 (shared with REG-FND-02): RBAC role/permission-set/hierarchy grants are [PROVISIONAL]
  pending NIS ratification of the definitive role list — see REG-CFG-02/03.
- INFRA-004 (client-side): NIS office count unconfirmed (13 vs 14 vs 15) — affects REG-CFG-05's
  `RegOfficeCode` Global Value Set.
- Sizing for REG-CFG-06 depends on GATE-P0 (Phase-0 NIMS profiling volumes, REG-FND-11); REG-CFG-06 shares
  the ENet/NIS-DC connectivity dependency (INFRA-001) with REG-OFF-12 for Production reachability.
```

## UX addition (2026-07-10)

> **REG-CFG-UX1** designs the NIS officer "backend" admin console — a `NIS_SystemAdmin_PS`-only screen set
> for managing this epic's config values (SLA/escalation, status transitions, rejection reasons, office
> register) and RBAC assignment (Permission Sets/Role Hierarchy), distinct from both the citizen portal and
> the officer case-review console (REG-OFF-UX1). These are net-new `ADM-*` screens, not part of the original
> 38-screen `EXPERIENCE.md` inventory — flag for that document's amendment once approved. **Design-only for
> now:** no companion build story exists yet in this epic to implement it (see REG-CFG-UX1's Blockers).

## Provenance (2026-07-10)

> These 6 stories were originally drafted as REG-OFF-11..17 (Officer epic), then re-scoped to Foundation as
> REG-FND-12..17 on the reasoning that the object/security/config layer is shared platform substrate, not
> officer-specific. At the requester's preference they are now tracked under this **separate** epic instead
> of folded into Foundation, so sprint planning can pull them as their own trackable unit. The two genuinely
> officer-specific stories from the original batch (Mule PII-panel adapter, on-prem network topology) remain
> in the Officer epic as REG-OFF-11/12 and are unaffected by this move.

## Attachments (upload to the Jira epic before/at push)

> Reference documents the child stories cite but do not embed. Staged in `jira/_attachments/`. Attach these to the Jira epic so devs/testers need nothing outside Jira.

- [SPEC.md](../_attachments/SPEC.md) — specification kernel
- [glossary.md](../_attachments/glossary.md) — canonical terms
- [prd.md](../_attachments/prd.md) — product requirements (FRs/NFRs)
- [ARCHITECTURE-SPINE.md](../_attachments/ARCHITECTURE-SPINE.md) — architecture invariants (AD-*)
- [Interface_Data_Design.md](../_attachments/Interface_Data_Design.md) — API/interface & data design
- [Solution_Design.md](../_attachments/Solution_Design.md) — architecture narrative / rationale
- [EXPERIENCE.md](../_attachments/EXPERIENCE.md) — UX screen inventory & state matrix (REG-CFG-UX1's `ADM-*` screens are a proposed addition to this)
- [DESIGN.md](../_attachments/DESIGN.md) — UX design tokens & components
