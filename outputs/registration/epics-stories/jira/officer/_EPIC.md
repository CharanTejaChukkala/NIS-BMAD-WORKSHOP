# EPIC — Officer Review, Approval & Issuance (J-OFF)

**Summary:** `Epic | Officer Review, Approval & Issuance (J-OFF) — adjudicate cases and issue numbers`
**Issue Type:** Epic · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

> Self-contained context. The officer works ONE Salesforce console (non-PII chrome) with an EMBEDDED
> ON-PREM PII PANEL (React served on-prem, in-country). PII is fetched client-side from the ODS via Mule —
> never through Salesforce servers (Guyana data-sovereignty). Sign-off is the sole trigger for minting.

**Description:**
```
*Goal:* NIS staff queue/route cases, review PII via the embedded on-prem panel, verify documents, review duplicates, and sign off (officer-gated issuance), with distinct automated vs human rejection.

===================== FORMS & DOCUMENTS (NIS) =====================
- On approval, the system generates R400F2 R0 (Notification of Registration of Employer) for employers, or R400F2A R0 / R400F2A-1 R0 (self-employed notification/letter); Social Security Cards R400F6 R0 are issued to employees.
- GM-signed certificate on issuance (subject to the GM digital-signature blocker).
- Approval chain (from records, REG-PROC-7): Inspector (s.31 Cap. 36:01) -> Senior Inspector (Georgetown Local Office ONLY) -> Chief Inspector / Office Manager / Supervisor -> Records Officer; Voluntary Contributor -> General Manager (sole authority).

===================== INTERFACES =====================
- Officer PII panel (client-side, on-prem): GET/PUT /persons/{ref}, GET/PUT /employers/{ref}, GET /cases/{caseId}/duplicates, GET /documents/{docRef} — all browser->Mule->ODS/Mayan; officer's Keycloak token.
- Sign-off -> Salesforce emits a verifiable sign-off assertion -> Mule/ODS allocate {caseId} (idempotent) -> ledger PENDING_ACK -> ISSUED on ack.
- Duplicate verdict from ODS is NON-PII (possible/none + candidateRef).

===================== DATA =====================
Salesforce (NON-PII): Registration_Case__c (Status, Approver, RejectionType[automated|human], RejectionReasonCode), Verification_Item__c (DocType, Status, MayanRef, VerifiedBy/At), Duplicate_Flag__c (Verdict, CandidateRef, Resolved). No PII.
ODS (PII, via panel): reg_person / reg_employer / reg_identifier / reg_document metadata.

===================== UX =====================
Screens O-01 home, O-02 queue, O-03 case detail (chrome), O-04 doc verification, O-05 duplicate review, O-06 sign-off, O-07 issuance confirmation, O-08 reject/request-info, O-09 reassign/escalate; PII panel D-01 view, D-02 edit, D-03 doc viewer, D-04 duplicate compare, D-05 credential. State model + WCAG 2.1 AA as in the Employer epic; PII panel has an on-prem-fetch-failure error state.

===================== BLOCKERS =====================
- BLK-02: GM digital-signature legal standing (certificate on issuance) — go-live.
- BLK-04/gap G-2 (new, shared with REG-FND-02): RBAC role/permission-set/hierarchy grants are [PROVISIONAL] pending NIS ratification of the definitive role list — see REG-CFG-02/03 (BMAD Sprint 1).
- INFRA-001 (new, client-side, CRITICAL): ENet-to-NIS-DC DPLC/VPN circuit not commissioned — blocks REG-OFF-11/12 going live against real ODS data (interim/test ODS only until cleared).
```

## Config-layer stories moved out to their own epic (2026-07-10)

> REG-OFF-11..15 (object model, profiles/permission sets, role hierarchy, Custom Metadata Types, Global
> picklist value sets) were re-scoped out of this epic — briefly staged under Foundation, then split into
> their own **BMAD Sprint 1** epic (`jira/bmad-sprint-1/`, REG-CFG-01..06, which also adds a new
> PostgreSQL on-premises infrastructure story) at the requester's preference for separate sprint tracking.
> The two genuinely officer-specific stories from that original batch — the Mule on-prem PII-panel data
> adapter and the on-prem network/runtime topology — stayed in this epic and were renumbered **REG-OFF-11/12**
> (were REG-OFF-16/17) to close the gap. See `jira/bmad-sprint-1/_EPIC.md` for the moved stories' context.
> A naming ambiguity noted during the original work carries over unchanged: our `office_manager` Keycloak
> role maps to the client's *local* "Office Manager," not their Georgetown "Head Office Manager" escalation
> tier (a Phase-2/Epic-7 concept) — see REG-CFG-02/03 for detail.

## Attachments (upload to the Jira epic before/at push)

> Reference documents the child stories cite but do not embed. Staged in `jira/_attachments/`. Attach these to the Jira epic so devs/testers need nothing outside Jira.

- [SPEC.md](../_attachments/SPEC.md) — specification kernel
- [glossary.md](../_attachments/glossary.md) — canonical terms
- [prd.md](../_attachments/prd.md) — product requirements (FRs/NFRs)
- [ARCHITECTURE-SPINE.md](../_attachments/ARCHITECTURE-SPINE.md) — architecture invariants (AD-*)
- [Interface_Data_Design.md](../_attachments/Interface_Data_Design.md) — API/interface & data design
- [EXPERIENCE.md](../_attachments/EXPERIENCE.md) — UX screen inventory & state matrix
- [DESIGN.md](../_attachments/DESIGN.md) — UX design tokens & components
