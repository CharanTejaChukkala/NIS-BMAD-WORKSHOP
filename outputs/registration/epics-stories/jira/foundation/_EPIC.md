# EPIC — Foundation (Identity, Data Core & Number Issuance)

**Summary:** `Epic | Foundation — Identity, Data Core & Number Issuance`
**Issue Type:** Epic · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

> Self-contained context for the child stories — devs/testers need nothing outside Jira. Mostly platform
> work (Security / ODS / Mule / Salesforce), plus the account-creation UI slice (React REG-FND-03 + UX
> REG-FND-UX1) so the epic carries one independent story per stack.

**Description:**
```
*Goal:* Stand up the shared substrate every journey calls — Keycloak SSO + core RBAC, the ODS canonical data model, the number-minting service, Mule + Salesforce scaffolding, and Phase-0 NIMS profiling. Outcome: a person/employer can be authenticated, represented, and issued a valid, collision-free number.

*Platform:* React portal + on-prem MuleSoft + PostgreSQL ODS (master data + minting, ALL PII) + Mayan (docs) + Salesforce (process/case, NON-PII) + Keycloak (IdP). PII must never be stored in, transit, or render through Salesforce (Guyana data-sovereignty).

===================== NUMBERS & FORMS (NIS, from records) =====================
- NIS number format (CORRECTED per client's confirmed TDD Part 6 algorithm — NOT per-number A/B parity): 8-char id = 1-char active-series prefix (A or B, ONE active at a time) + 7-digit base; Luhn check digit computed over the 7-digit base only and stored separately, never appended. Prefix changes ONLY when the active series exhausts (base > 9,999,999) — it then switches to the other series and resets to 1. Minted by the legacy procedure CHK_FOR_UPDATE over the counter table TB_NEXT_NEWNO. See REG-FND-06 for full detail.
- Employer Registration Number: 6-digit, same minting authority (ODS).
- Reference lookups to govern (the 11 legacy .TXT tables): COUNTRIES, DOCUMENTS_USED_FOR_VERIFICATION, INCOMING_DOCUMENTS_TO_NIS, INTERNAL_NIS_DEPARTMENTS, MARITAL_STATUS, NIS_LOCAL_OFFICES, OCCUPATION_CLASSIFICATIONS, REGIONS_OF_GUYANA, SECTOR_CODES, WARDS_DISTRICTS_IN_GUYANA, ILO_INDUSTRIAL_CLASSES. ⚠ NIS_LOCAL_OFFICES count is unconfirmed (client gap INFRA-004: 13 vs. 14 vs. 15) — build data-driven, not hard-coded to 13 (see REG-FND-05/10).

===================== INTERFACES =====================
- Keycloak realm `nis`; clients: portal (PKCE), officer-pii-panel (PKCE), officer-console (SSO), mule (confidential), svc-sys-* (client-credentials); ~12 roles; token carries role + office claims.
- MuleSoft: one registration integration API (thin) — portal experience operations + backend adapters to ODS/Mayan/NIMS/shared-services; NO orchestration tier.
- ODS allocation: ODS POST /allocate {caseId} (idempotent on caseId) -> {number}; ODS POST /allocate/{caseId}:ack -> ledger ISSUED.

===================== DATA =====================
*Data-model note:* the ODS tables below reflect the LEGACY NIMS schema (the fold of the IP_*/ER_* tables). This is the MIGRATION SOURCE and the set of data that must be PRESERVED — NOT a prescribed ODS target. The ODS canonical schema is a design deliverable that MAY normalize/improve names, types, and structure, provided it preserves the data and the invariants (number format, one-number-per-person, PII residency). Treat legacy field lists as "must-carry", not "must-copy".
ODS (PostgreSQL, on-prem, PII):
- reg_person cluster (folds 12 legacy IP_* tables): reg_person, reg_person_address/_tin/_employer/_note/_selfemployed/_dependant/_change_name/_transfer.
- reg_employer cluster (folds 6 legacy ER_* tables): reg_employer(+basic/_basic2/_owner/_tin/_note).
- reg_identifier(identifier, type[NIS|EMPLOYER], person/employer ref, prefix, base, check_digit, issued_at).
- reg_counter — one row PER SERIES (A, B) with an `active` flag (exactly one active, partial-unique index), next_base, max_base (9,999,999); locked SELECT ... FOR UPDATE (NOT a SEQUENCE). Client's confirmed design uses SERIALIZABLE isolation + retry-on-40001 for this lock — consider matching (see REG-FND-06).
- reg_allocation_ledger(case_id UNIQUE, identifier, state[PENDING_ACK|ISSUED|REPLICATED|RECONCILED], requested_at, acked_at).
- reg_legacy_number_map (new, per client-confirmed model, GAP-REG-003 open on edge cases): 6 legacy types — PERMANENT|INVALID|SUSPENSE|GLOBAL_TRANSFER|VOLUNTARY|ELECTRONIC_ERROR — non-PERMANENT types resolve to a permanent number via merge (see REG-FND-08), not stored in reg_person directly.
- reg_refdata(list_code, code, value, version); reg_audit.
Salesforce (NON-PII): Registration_Case__c (+ Verification_Item__c, Duplicate_Flag__c, allocation saga event) — opaque ODS refs only; offices as territories/queues (count unconfirmed, see INFRA-004 above — do not hard-code 13).

===================== BLOCKERS =====================
- GATE-P0: Phase-0 NIMS profiling gates the minter reference set + the coexistence minting model. Narrowed scope (client TDD Part 6 confirms the algorithm design) — only the live seed value + GAP-REG-003 edge cases remain (see REG-FND-11).
- BLK-04 / gap G-2: RBAC full grant cells (needed for the full matrix — Phase 2). Phase-1 core role-gating is deny-by-default. A confirmed DRAFT matrix now exists client-side (two-tier FLS + MuleSoft PII-hydration authorization) pending NIS ratification of the role list — see REG-FND-02.
- INFRA-004 (client-side, new): NIS office count unconfirmed (13 vs. 14 vs. 15) — affects NIS_LOCAL_OFFICES (REG-FND-05) and the territory/queue model (REG-FND-10).
```

## Related but separately-tracked epic (2026-07-10)

> The Salesforce case-model configuration layer (object model/validation rules, profiles & permission sets,
> role hierarchy, Custom Metadata Types, Global picklist value sets) and the PostgreSQL on-premises
> infrastructure story were drafted alongside Foundation's stories, then split out to their own epic —
> **BMAD Sprint 1** (`jira/bmad-sprint-1/`, REG-CFG-01..06) — at the requester's preference, so
> they can be tracked as a separate sprint-planning unit. They depend on REG-FND-01/02/10 above but are not
> filed under this epic. See `jira/bmad-sprint-1/_EPIC.md` for full context and provenance.

## Attachments (upload to the Jira epic before/at push)

> Reference documents the child stories cite but do not embed. Staged in `jira/_attachments/`. Attach these to the Jira epic so devs/testers need nothing outside Jira.

- [SPEC.md](../_attachments/SPEC.md) — specification kernel
- [glossary.md](../_attachments/glossary.md) — canonical terms
- [prd.md](../_attachments/prd.md) — product requirements (FRs/NFRs)
- [ARCHITECTURE-SPINE.md](../_attachments/ARCHITECTURE-SPINE.md) — architecture invariants (AD-*)
- [Interface_Data_Design.md](../_attachments/Interface_Data_Design.md) — API/interface & data design
- [Solution_Design.md](../_attachments/Solution_Design.md) — architecture narrative / rationale
- [EXPERIENCE.md](../_attachments/EXPERIENCE.md) — UX screen inventory & state matrix
- [DESIGN.md](../_attachments/DESIGN.md) — UX design tokens & components
