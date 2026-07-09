# Business Requirements Document -- Registration

**NIS Guyana Discovery-to-Target-State Pipeline -- Projector output**

> NIS Guyana — registration (line-of-business slice)

## 0. How to Read This Document

This BRD is **generated mechanically from `06_tobe.json`** -- the architect-approved, human-gated to-be graph for the `registration` capability. It adds no logic and consults no prior BRD or Blue Prints document; every statement below is a direct rendering of a graph node (persona, journey, touchpoint, capability, process, system, data entity or business rule) or its `desc`/`prov` field. Where the source content itself references an open item (a gap, a deferred decision, a boundary carried forward to another slice), that is carried through verbatim as a flag for stakeholders -- it is not a new finding added here.

**Dual provenance.** Every node in the graph carries a `prov` block linking its content to (a) a decision-log id in `05_decision_log.md` (the human-dispositioned rule/content) and (b) a source `{file, locator}` (the certified as-is fact, stakeholder expectation, or enhancement it traces back to). This BRD reproduces that provenance at every level -- see the traceability appendix (Section 13) and the per-item tables throughout.

## 1. Purpose & Title

The registration to-be structure: how a person or business becomes registered with NIS — employer, employed-person, self-employed and voluntary-contributor journeys, plus the internal officer/inspector approval and number-issuance journey — built on the shared cross-cutting spine (auth, MDM, rules-as-code, RBAC, interoperability, notifications, case management) rather than re-modelling it.

## 2. Executive Summary

A composed to-be graph for the registration capability. Content is APPLIED from the human-approved decision log (05_decision_log.md, GATE: APPROVED, SAMPLING RATE 10%, BATCH DECISION: APPROVED — carry): the 42 auto + 25 review certified as-is nodes and their 56 + 12 edges are carried; the 9 decided enhancements (REG-01..REG-09) and the 4 firm to-be rules from §2f (REG-EXP-029/039/040/060) are added; the 7 deferred gaps (G-1..G-7) and the ~32 un-enhanced §2f intent rows are NOT composed and are listed as unresolved. Every node's rule/content traces to a decision-log id and a source {file, locator} (dual provenance, mode=to-be) held in each node's `prov` block and reproduced in 06_tobe.md. Unlike cross-cutting (a foundational spine with thin journeys), registration is a genuine line-of-business slice: the portal account-creation screens are real touchpoints today (REG-SYS-1) and REG-02 extends them to the actual registration transaction. The STRUCTURE — how touchpoints sequence into journeys, how processes group under capabilities, the capability boundaries, and how registration REUSES the cross-cutting foundational services (BM-01A auth, BM-02 once-only, BM-05 rules-as-code, BM-07 MDM, BM-08 RBAC, BM-10 notifications, BM-12 offline-parity, BM-15 dispute) at the step level instead of duplicating them — is the Composer's PROPOSAL, disposed at the architect gate (06_structure_proposal.md).

> **Editorial note (Projector, not part of the graph text above):** the closing sentence of `meta.lede` in `06_tobe.json` reads, verbatim, "...the STRUCTURE ... is the Composer's PROPOSAL, disposed at the architect gate (06_structure_proposal.md)." The architect gate has since recorded **`GATE: APPROVED`** on `06_structure_proposal.md`, which is why the Projector is running. The sentence is preserved above unedited, per the guardrail against hand-editing graph content.

> **Editorial note (Projector, re-projection 2026-07-09):** since the prior projection, the architect gate was **re-approved** on `06_structure_proposal.md` (`GATE: APPROVED`, 2026-07-09) following correction **REG-COR-1** (`05_decision_log.md §3`). REG-COR-1 adds an optional `journeys` qualifier to the data edges of the two processes shared across several registration journeys — `P_REG_ACCOUNT` (create portal account) and `P_REG_APPROVE` (approve, generate number, issue certificate/card) — so that a journey's data reach is stated accurately instead of transitively including every entity the shared process can touch under *any* journey. Concretely, this closes the case where the self-employed journey (J-SE) appeared to reach the employer record (`reg_employer`) purely because it shares `P_REG_ACCOUNT`/`P_REG_APPROVE` with the employer journey — the certified as-is shows self-employed registration is person-side only (`IP_SELF_EMPLOYED`/`IP_SELF_EMPLOYED2` key on `SSN*`, no `ER_*` foreign key, REG-DE-19/20). No rule content changed; this is a structure/graph-metadata correction only, reflected below wherever the BRD presents journey-scoped data reach (§6, §8.2, §8.3).

## 3. Strategic Framing

Registration is modelled as **five real end-user journeys** — **Employer**, **Employed Person**, **Self-Employed** and **Voluntary Contributor** registration, plus the internal **Officer / Inspector approval &amp; issuance** journey — each with genuine touchpoints. The **account-creation/login** screens (REG-FRM-6..9, REG-SYS-1) are the certified as-is entry point; enhancement **REG-02** extends the portal from account-management-only to the full registration transaction. Registration does **not** re-model the shared spine: authentication reuses cross-cutting **BM-01A**, electronic TIN/Business-Registration verification reuses **BM-02** (REG-03 folds into it), VC-eligibility automation reuses **BM-05**, the RBAC access matrix reuses **BM-08** (REG-DE-12), per-stage notifications reuse **BM-10**, remote/hinterland access reuses **BM-12**, and contribution-record disputes reuse **BM-15** — all referenced by trace and by shared systems (authgw, interop, rulesengine, notify, mdm, casemgmt), never duplicated as registration capabilities. Two SME-certified operative rules are load-bearing: **REG-BR-1** (VC eligibility ≥100 contributions + 1-year deadline) and **REG-BR-4** (the NIS-number CHK_FOR_UPDATE check-digit). Four firm to-be rules are composed: compliance-before-number-generation (REG-EXP-029), one-NIS-number-for-life (REG-EXP-039), VC-option-only-for-existing-holders (REG-EXP-040), and the Trade-Name / self-employed-contact field additions (REG-EXP-060). The C100F1A/F200F1 self-employed boundary (edges E-28/E-29, gap G-7) is carried forward for the **contributions** slice and the Weaver, not resolved here.

## 4. Capability Portfolio (Epics)

Eight capabilities organize the registration line of business into two domains. Each capability is tagged with a **reuse tier** as recorded on the node (`core` throughout -- registration builds no country-only capability of its own; statutory/country content, e.g. VC eligibility, is carried as a rule inside a core registration capability and cross-referenced to the cross-cutting spine).

### 4.1 Registration (line of business)

| ID | Capability | Reuse tier | Description | Trace | Processes |
|---|---|---|---|---|---|
| C_ACCOUNT | Self-service account creation & portal access | core | Create and authenticate portal accounts for insured persons and employers (REG-SYS-1; REG-FRM-6..9), with bot/abuse mitigation on both create-account forms (REG-01). Authentication itself reuses the cross-cutting whole-of-government auth layer (BM-01A) — no bespoke NIS login is modelled here. | REG-SYS-1/REG-01/BM-01A | P_REG_ACCOUNT |
| C_EMPLOYER_REG | Employer registration & Employer-Number issuance | core | Register an employer end-to-end online (REG-02) — the certified paper R400F1 flow (REG-PROC-2/6) extended to a full digital transaction — with electronic TIN/Business-Registration verification (REG-03 → BM-02) and a new Trade Name field (REG-EXP-060). | REG-02/REG-PROC-6/REG-03 | P_ER_SUBMIT |
| C_EMPLOYEE_REG | Employed-person registration & NIS-number issuance | core | Register an employed person end-to-end online (REG-02; REG-EXP-065), issuing one NIS number for life (REG-EXP-039) via the certified check-digit algorithm (REG-BR-4), and exposing downstream self-service forms (REG-FRM-1/2). | REG-02/REG-BR-4/REG-EXP-039 | P_EE_SUBMIT, P_EE_SELFSERVE |
| C_SELFEMP_REG | Self-employed registration (compliance-first) | core | Register a self-employed person on the certified flow (REG-PROC-4), modelled so Compliance-Division bona-fide assessment precedes number generation (REG-EXP-029), with new contact fields (REG-EXP-060) and digital-or-print submission (REG-EXP-059). Carries the C100F1A/F200F1 contributions boundary forward (E-28/E-29, G-7). | REG-PROC-4/REG-EXP-029 | P_SE_SUBMIT, P_SE_COMPLIANCE |
| C_VC_REG | Voluntary-contributor registration | core | Register an existing NIS-number holder as a voluntary contributor on the certified VC flow (REG-PROC-5) with the SME-certified eligibility rule (REG-BR-1) and the flow-placement constraint that the option appears only for existing holders (REG-EXP-040). Eligibility automation reuses the cross-cutting rules engine (BM-05). | REG-PROC-5/REG-BR-1/REG-EXP-040 | P_VC_SUBMIT |
| C_REG_APPROVAL | Registration approval, case-tracking & issuance | core | Route applications through the certified approval hierarchy (REG-PROC-7) and issue certificates/cards (REG-PROC-8), instrumented with digital case-tracking and SLA/turnaround visibility (REG-04). Case tracking reuses the cross-cutting case-management platform (BM-09); per-stage notifications reuse BM-10. | REG-PROC-7/8/REG-04 | P_REG_CASE, P_REG_APPROVE |

### 4.2 Registration data & documents

| ID | Capability | Reuse tier | Description | Trace | Processes |
|---|---|---|---|---|---|
| C_REG_DATA | Registration data model, capture-time validation & reference data | core | The registration data model (18 legacy IP_*/ER_* schemas REG-DE-13..30, image-verified) with capture-time validation (check-digit, PICTURE formats, name+DOB / business-name+owner duplicate matching — REG-05), governed reference data (ISO 3166 for countries + the 11 lookup tables — REG-06), and an extended-character / longer-name / alias data model (REG-08). Reuses the cross-cutting MDM canonical model (BM-07) and the RBAC access matrix (BM-08 / REG-DE-12). | REG-05/REG-06/REG-08/BM-07 | P_REG_DATA_GOV |
| C_REG_DOCS | Registration document verification & credentials | core | Verify required documents per registration type (REG-BR-2), replacing the manual 'Y-flag' sighting with a scored digital-upload-plus-verification-flag equivalent (REG-07 / GPG45), and issue the NIS Social Security Card (REG-FRM-5 / R400F6) as a physical and/or digital verifiable credential (REG-09). Electronic third-party verification reuses BM-02 (REG-03). | REG-BR-2/REG-07/REG-09 | P_REG_DOCVERIFY |

## 5. Personas

| ID | Persona | Role | Goal | External? |
|---|---|---|---|---|
| employer | Employer | External · Registrant | Register the business once and obtain an Employer Registration Number online, without hand-carrying paper certificates | Yes |
| employee | Employed Person | External · Registrant | Register as an employed person and receive my one NIS number for life | Yes |
| selfemployed | Self-Employed Person | External · Registrant | Register as self-employed after a Compliance-Division bona-fide assessment, including trades with no registered business | Yes |
| voluntary | Voluntary Contributor | External · Registrant (existing NIS holder) | Register to keep contributing voluntarily after ceasing employment, if I meet the eligibility rule | Yes |
| regofficer | Registration Officer / Inspector | Internal · Approval hierarchy | Review, verify, assess compliance, approve and issue registration numbers digitally with full case visibility | No |

## 6. Journeys at a Glance

| ID | Persona | Journey | Outcome | Touchpoints | Data scope (journey-triggered processes; see §8.3) | Trace |
|---|---|---|---|---|---|---|
| J-ER | Employer | Register my business & get an Employer Number online | Employer registered with electronically-verified TIN and Business Registration, Employer Registration Number issued, with status visibility | T-ER1, T-ER2, T-ER3, T-ER4 | reg_employer, reg_document, reg_case | REG-02/REG-03/REG-04 |
| J-EE | Employed Person | Register as an employed person & get my NIS number | Employed person registered, one NIS number for life issued via the certified check-digit algorithm, with duplicate detection at capture | T-EE1, T-EE2, T-EE3, T-EE4 | reg_person, reg_identifier, reg_document, reg_case, reg_credential | REG-02/REG-BR-4/REG-EXP-039 |
| J-SE | Self-Employed Person | Register as self-employed (compliance-first) | Self-employed person assessed by Compliance Division before any number is generated, then registered — including trades with no registered business | T-SE1, T-SE2, T-SE3 | **reg_person, reg_document, reg_case** (no reg_employer — REG-COR-1) | REG-02/REG-EXP-029 |
| J-VC | Voluntary Contributor | Register as a Voluntary Contributor | Existing NIS-number holder registered as a voluntary contributor where the eligibility rule is met, routed to the General Manager for approval | T-VC1, T-VC2, T-VC3 | reg_person, reg_identifier, reg_case | REG-BR-1/REG-EXP-040 |
| J-OFF | Registration Officer / Inspector | Review, approve & issue registration | Applications routed through the approval hierarchy with case/SLA visibility, documents verified, self-employed compliance assessed, numbers generated and certificates/cards issued | T-OFF1, T-OFF2, T-OFF3, T-OFF4 | reg_person, reg_employer, reg_document, reg_case, reg_identifier, reg_credential | REG-PROC-7/8/REG-04 |

Full touchpoint-level sequencing (initiator, channel, description, triggered process) for every journey is rendered in the interactive map (`07_map.html`) and detailed per-process in the PRDs (Section 10 below, `07_prds/`). The "Data scope" column above is derived (§8.3), not a graph field in its own right; it honours each journey's `journeys` qualifiers on the shared processes' data edges exactly as the map's journey highlight does — see §8.2/§8.3 for the full derivation and the REG-COR-1 provenance.

## 7. Systems Landscape

| ID | System | Type | Mastered data entities |
|---|---|---|---|
| portal | NIS self-service portal (REG-SYS-1, Drupal-style account module) | channel | -- |
| officeapp | NIS office application | channel | -- |
| authgw | Shared whole-of-government auth (Keycloak) — reused from cross-cutting BM-01A | external | Registration role / security access matrix (reg_accessmatrix) |
| interop | Interoperability / API gateway (GRA TIN, Commercial Registry) — reused from cross-cutting BM-02 | external | -- |
| nims | NIMS legacy (Progress/4GL, OpenVMS) — source of the 18 IP_*/ER_* schemas | legacy | -- |
| core | NIS target core domain services (registration) | core | Registration document & verification flag (reg_document), NIS Social Security Card / digital certificate (reg_credential) |
| mdm | Master data management platform — reused from cross-cutting BM-07 | core | Insured-person registration record (reg_person), Employer registration record (reg_employer), NIS / Employer / VC number register (reg_identifier), Registration reference / lookup tables (reg_refdata) |
| casemgmt | Case & dispute management — reused from cross-cutting BM-09/BM-15 | core | Registration application / case record (reg_case) |
| notify | Notification hub (SMS/mobile + email) — reused from cross-cutting BM-10 | core | -- |
| rulesengine | Rules-as-code engine — reused from cross-cutting BM-05 | core | -- |

## 8. Data Entities & Mastering Strategy

### 8.1 Entities & mastering

All eight registration data entities master in a **reused cross-cutting platform** -- MDM (six entities: person, employer, identifier register, reference data, access matrix by way of authgw), case management (the registration case), or the registration `core` domain service itself (document, credential) -- rather than a registration-specific master. This is the structural consequence of S-0/S-2..S-8 in `06_structure_proposal.md`: registration reuses the cross-cutting MDM/RBAC/case-management spine instead of re-modelling it.

| ID | Entity | Master system | Description |
|---|---|---|---|
| reg_person | Insured-person registration record | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical insured-person registration record folding the 12 legacy IP_* schemas (REG-DE-13..24: IP_MASTER 17, IP_BASIC 46, IP_BASIC2 11, IP_TIN 2, IP_EMPLOYER 6, IP_NOTES 4, IP_SELF_EMPLOYED 8, IP_SELF_EMPLOYED2 3, IP_TEMP_TO_PERM 2, IP_CHANGE_NAME 14, IP_DEPEND 6, IP_TRANSFER 4), image-verified field-for-field. Extended-character/longer-name/alias model (REG-08); capture-time validation (REG-05). Corresponds to cross-cutting canonical `insured` (BM-07) — the Weaver resolves the shared entity by official code. mode=to-be. |
| reg_employer | Employer registration record | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical employer registration record folding the 6 legacy ER_* schemas (REG-DE-25..30: ER_MASTER 6 with REGNO*/NAME*/TRADE_NAME* composite indexes, ER_BASIC 38, ER_BASIC2 10, ER_OWNER 4, ER_TIN 2, ER_NOTES 4), image-verified. New Trade Name field (REG-EXP-060). Corresponds to cross-cutting canonical `employer` (BM-07) — Weaver resolves. mode=to-be. |
| reg_identifier | NIS / Employer / VC number register | Master data management platform — reused from cross-cutting BM-07 (mdm) | Canonical identifier register — the NIS number (generated via REG-BR-4 CHK_FOR_UPDATE), the 6-digit Employer Registration Number, and (deferred) the separate VC number. Enforces one NIS number per person for life (REG-EXP-039). VC number format is deferred (REG-EXP-032, SME). mode=to-be. |
| reg_refdata | Registration reference / lookup tables | Master data management platform — reused from cross-cutting BM-07 (mdm) | The 11 registration reference/lookup tables (REG-DE-1..11: COUNTRIES, MARITAL_STATUS, OCCUPATION_CLASSIFICATIONS, REGIONS_OF_GUYANA, SECTOR_CODES, WARDS_DISTRICTS, ILO_INDUSTRIAL_CLASSES, etc.), existence attested only. To be governed and versioned, ISO 3166 for countries (REG-06). Row content is unsourced (G-3, defer — needs source). mode=to-be. |
| reg_accessmatrix | Registration role / security access matrix | Shared whole-of-government auth (Keycloak) — reused from cross-cutting BM-01A (authgw) | The registration Role/Security Access Matrix (REG-DE-12) — structure extracted, grant cells unreadable/unpopulated. Folds into cross-cutting RBAC (BM-08); the grant-cell content (who-can-do-what) is unsourced and must be read out or SME-reconstructed (G-2, defer — needs source). No access-control fact is asserted here. mode=to-be. |
| reg_document | Registration document & verification flag | NIS target core domain services (registration) (core) | Uploaded registration documents (TIN cert, Business Registration/Incorporation cert, ID, birth certificate — REG-BR-2) with a verification flag replacing the manual 'Y-flag' sighting (REG-07). Electronic third-party verification via interoperability (REG-03 → BM-02). Document-storage rules (formats, size, retention, versioning) deferred (REG-EXP-011, SME). mode=to-be. |
| reg_case | Registration application / case record | Case & dispute management — reused from cross-cutting BM-09/BM-15 (casemgmt) | The registration application tracked as a single case through the approval hierarchy (REG-PROC-7) with status/SLA visibility (REG-04). Mastered in the cross-cutting case-management platform (BM-09). mode=to-be. |
| reg_credential | NIS Social Security Card / digital certificate | NIS target core domain services (registration) (core) | The NIS Social Security Card (REG-FRM-5 / R400F6, existence-only) plus an optional digital NIS card / verifiable digital certificate (QR-PDF or W3C VC) via email/portal (REG-09). Physical card field/layout is unsourced (G-1, defer — needs source). mode=to-be. |

### 8.2 Journey-scoped data edges on shared processes (REG-COR-1)

Two processes are triggered from more than one journey and therefore carry an optional `journeys` qualifier on individual data edges (`{e, ops, journeys:[...]}`, per `tools/requirements-structure-map/references/data-contract.md`) so that each journey's data reach is stated accurately rather than the union of every journey the process ever serves. This is correction **REG-COR-1** (`05_decision_log.md §3`, human-decided 2026-07-09, APPROVED — option 2, journey-qualified data edges): "the self-employed journey (J-SE) transitively reached `reg_employer` via the shared `P_REG_ACCOUNT` (and `P_REG_APPROVAL`), though the certified as-is shows SE registration is person-side only." An edge with no `journeys` key is unscoped and applies to every journey that triggers the process.

**P_REG_ACCOUNT — Create portal account & authenticate** (triggered by T-ER1 [J-ER], T-EE1 [J-EE], T-SE1 [J-SE], T-VC1 [J-VC])

| Data entity | Ops | Journeys | Note |
|---|---|---|---|
| reg_person | CR | J-EE, J-SE, J-VC | Person-side create-account screen (REG-FRM-6, IP account) — the "Self-Employed Y/N" flag on this same screen is how J-SE is captured; no employer record is touched. |
| reg_employer | CR | J-ER | Employer-side create-account screen (REG-FRM-8, ER account) only. |

**P_REG_APPROVE — Approve registration, generate number & issue certificate/card** (triggered by T-OFF4 [J-OFF]; emits notifications into T-ER4 [J-ER], T-EE4 [J-EE], T-SE3 [J-SE], T-VC3 [J-VC])

| Data entity | Ops | Journeys | Note |
|---|---|---|---|
| reg_person | RU | J-EE, J-SE, J-VC, J-OFF | Read/update the applicant's insured-person record when approving a person-side application; also touched by the officer (J-OFF) working any of these application types. |
| reg_employer | RU | J-ER, J-OFF | Read/update the employer record only when approving an employer application; touched by the officer (J-OFF) working an employer application. |
| reg_identifier | CRU | *(unscoped — all)* | Number generation (REG-BR-4) applies regardless of which registration type is being approved. |
| reg_credential | CR | *(unscoped — all)* | Certificate/card issuance (REG-PROC-8/REG-09) applies regardless of registration type. |
| reg_case | RU | *(unscoped — all)* | Case status update applies regardless of registration type. |

### 8.3 Per-journey data scope (derived)

The table below is derived, not a graph field: for each journey it takes the journey's own touchpoints, follows only the processes those touchpoints **trigger** (`touchpoint.triggers`), and for each triggered process's data edges keeps unscoped edges and keeps scoped edges only where the journey appears in that edge's `journeys` list — the same rule the interactive map (`07_map.html`) applies when a journey (or one of its user-initiated touchpoints) is highlighted. A journey's *system-initiated* notification touchpoint (e.g. T-SE3) is emitted by a shared process (P_REG_APPROVE) but does not itself trigger anything, so it does not pull that process's *other*-journey-scoped edges into this journey's reach; the shared process's unscoped edges still apply because they are not journey-restricted.

| Journey | Processes triggered by its own touchpoints | Data entities reached | reg_employer? |
|---|---|---|---|
| J-ER | P_REG_ACCOUNT (scoped: reg_employer), P_ER_SUBMIT, P_REG_CASE | reg_employer, reg_document, reg_case | **Yes** |
| J-EE | P_REG_ACCOUNT (scoped: reg_person), P_EE_SUBMIT, P_EE_SELFSERVE | reg_person, reg_identifier, reg_document, reg_case, reg_credential | No |
| J-SE | P_REG_ACCOUNT (scoped: reg_person), P_SE_SUBMIT | **reg_person, reg_document, reg_case** | **No** |
| J-VC | P_REG_ACCOUNT (scoped: reg_person), P_VC_SUBMIT | reg_person, reg_identifier, reg_case | No |
| J-OFF | P_REG_CASE, P_REG_DOCVERIFY, P_SE_COMPLIANCE, P_REG_APPROVE (scoped: reg_person + reg_employer, both apply to J-OFF) | reg_person, reg_employer, reg_document, reg_case, reg_identifier, reg_credential | **Yes** |

**Reviewer flag (this is the correction under review):** before REG-COR-1, J-SE's reach transitively included `reg_employer` (via the shared `P_REG_ACCOUNT`/`P_REG_APPROVE` processes it shares with J-ER). After REG-COR-1, J-SE's data scope is exactly `reg_person`, `reg_document`, `reg_case` — `reg_employer` does not appear for J-SE anywhere in §6, §8.2 or §8.3. J-ER and J-OFF are unaffected and continue to show `reg_employer`, matching the certified as-is (self-employed registration is person-side only; employer registration and the officer's review of it are employer-side).

## 9. Registration Business Rule Themes

The graph carries **30 typed rules** across the 11 processes (26 at process level, 4 nested inside process steps), distributed by type:

| Rule type | Count | Example (ref) |
|---|---|---|
| validation | 12 | REG-FRM-6/REG-FRM-8 |
| policy | 12 | BM-01A/REG-01 |
| eligibility | 3 | REG-EXP-029 |
| derivation | 2 | REG-BR-4 |
| routing | 1 | REG-EXP-029 |

Every rule is rendered in full, with its process, type and functional-requirement text, in the relevant PRD (Section 10 index below) and as an acceptance criterion in the backlog (`07_backlog.md`). No rule content changed under REG-COR-1 — the correction is graph structure/metadata (journey-scoped data edges) only, not rule text.

## 10. Process Portfolio (Features) & PRD Index

| Process ID | Process | Capability | Kind | System | PRD |
|---|---|---|---|---|---|
| P_REG_ACCOUNT | Create portal account & authenticate | C_ACCOUNT -- Self-service account creation & portal access | journey | portal | [`07_prds/P_REG_ACCOUNT-create-portal-account-authenticate.md`](07_prds/P_REG_ACCOUNT-create-portal-account-authenticate.md) |
| P_ER_SUBMIT | Submit & validate employer registration | C_EMPLOYER_REG -- Employer registration & Employer-Number issuance | journey | core | [`07_prds/P_ER_SUBMIT-submit-validate-employer-registration.md`](07_prds/P_ER_SUBMIT-submit-validate-employer-registration.md) |
| P_EE_SUBMIT | Submit employed-person registration & generate NIS number | C_EMPLOYEE_REG -- Employed-person registration & NIS-number issuance | journey | core | [`07_prds/P_EE_SUBMIT-submit-employed-person-registration-generate-nis-number.md`](07_prds/P_EE_SUBMIT-submit-employed-person-registration-generate-nis-number.md) |
| P_EE_SELFSERVE | Serve downstream insured-person self-service forms | C_EMPLOYEE_REG -- Employed-person registration & NIS-number issuance | journey | portal | [`07_prds/P_EE_SELFSERVE-serve-downstream-insured-person-self-service-forms.md`](07_prds/P_EE_SELFSERVE-serve-downstream-insured-person-self-service-forms.md) |
| P_SE_SUBMIT | Submit self-employed registration (compliance-first) | C_SELFEMP_REG -- Self-employed registration (compliance-first) | journey | core | [`07_prds/P_SE_SUBMIT-submit-self-employed-registration-compliance-first.md`](07_prds/P_SE_SUBMIT-submit-self-employed-registration-compliance-first.md) |
| P_SE_COMPLIANCE | Assess self-employed compliance (bona-fide) | C_SELFEMP_REG -- Self-employed registration (compliance-first) | journey | officeapp | [`07_prds/P_SE_COMPLIANCE-assess-self-employed-compliance-bona-fide.md`](07_prds/P_SE_COMPLIANCE-assess-self-employed-compliance-bona-fide.md) |
| P_VC_SUBMIT | Submit voluntary-contributor registration & check eligibility | C_VC_REG -- Voluntary-contributor registration | journey | core | [`07_prds/P_VC_SUBMIT-submit-voluntary-contributor-registration-check-eligibility.md`](07_prds/P_VC_SUBMIT-submit-voluntary-contributor-registration-check-eligibility.md) |
| P_REG_CASE | Track registration case & SLA status | C_REG_APPROVAL -- Registration approval, case-tracking & issuance | journey | casemgmt | [`07_prds/P_REG_CASE-track-registration-case-sla-status.md`](07_prds/P_REG_CASE-track-registration-case-sla-status.md) |
| P_REG_APPROVE | Approve registration, generate number & issue certificate/card | C_REG_APPROVAL -- Registration approval, case-tracking & issuance | journey | core | [`07_prds/P_REG_APPROVE-approve-registration-generate-number-issue-certificate-card.md`](07_prds/P_REG_APPROVE-approve-registration-generate-number-issue-certificate-card.md) |
| P_REG_DOCVERIFY | Verify registration documents | C_REG_DOCS -- Registration document verification & credentials | journey | core | [`07_prds/P_REG_DOCVERIFY-verify-registration-documents.md`](07_prds/P_REG_DOCVERIFY-verify-registration-documents.md) |
| P_REG_DATA_GOV | Govern registration reference data & capture validation | C_REG_DATA -- Registration data model, capture-time validation & reference data | independent | mdm | [`07_prds/P_REG_DATA_GOV-govern-registration-reference-data-capture-validation.md`](07_prds/P_REG_DATA_GOV-govern-registration-reference-data-capture-validation.md) |

**Standing scope note (Projector, 2026-07-09):** the PRD index above links to the existing `07_prds/` files produced in the prior projection run. Per standing scope, the Projector now produces the interactive map and this BRD only; `07_backlog.md` and `07_prds/` are **not regenerated** in this run and are carried over unchanged from the prior projection. Their content is unaffected by REG-COR-1's data-edge-scoping correction (which touches only `P_REG_ACCOUNT`/`P_REG_APPROVE` data edges, not rule text), but they should not be treated as re-verified against this projection.

## 11. Open Items Already Flagged in the Graph

These are not new findings -- they are deferred/open items **already asserted inside the to-be graph's own node text** (capability/process/touchpoint descriptions and rule text), surfaced here for stakeholder visibility. Resolution is upstream (Arbiter/Excavator re-run), never a Projector patch.

| Node | Field | Flag text |
|---|---|---|
| P_EE_SUBMIT rule REG-05 | rule text | Enforce field-level validation at capture — live check-digit, documented PICTURE formats (e.g. SSN CHAR X(9), DATE_OF_BIRTH DATE DD-MMM-YYYY), and automated name+DOB duplicate matching flagged before human review (REG-05). Distinct from national biometric de-dup (BM-03, deferred). |
| P_SE_SUBMIT rule REG-EXP-029 | rule text | Model the self-employed pathway so Compliance-Division bona-fide assessment happens BEFORE any NIS number is generated — accommodating trades without a registered business (plumber, electrician, roadside vendor) and a private individual acting as employer (e.g. a judge employing a housekeeper) as valid cases (REG-EXP-029). Exact compliance criteria need SME confirmation (REG-EXP-026, deferred). |
| P_SE_COMPLIANCE (Assess self-employed compliance (bona-fide)) | process desc | Compliance Division assesses the self-employed applicant's bona-fide status on the certified flow (REG-PROC-4) before number generation (REG-EXP-029). The assessment criteria, R4A interview data, and rejection criteria still require a dedicated SME session (REG-EXP-026, deferred). |
| P_SE_COMPLIANCE rule REG-EXP-029 | rule text | A self-employed registration cannot generate a number until Compliance Division confirms bona-fide status (REG-EXP-029). The specific pass/reject criteria are deferred to SME (REG-EXP-026/028/030). |
| P_REG_CASE rule REG-04/REG-EXP-044 | rule text | SLA/turnaround requirements for registration case processing (max business days, escalation on breach) are surfaced where they exist; whether SLAs exist today and who sets them is deferred to SME (REG-EXP-044). |
| P_REG_APPROVE rule REG-PROC-8 | rule text | The R400F2 letter encloses R400F5/R400F5A and per-employee R400F4, and issues R400F6 cards; the certificate is GM-signed (REG-PROC-8). Existence of R400F5/F5A/F6 is carried; their field/layout content is unsourced (G-4). |
| P_REG_APPROVE rule REG-09 | rule text | Issue the NIS credential as a physical card and/or a digital NIS card / verifiable digital certificate (QR-PDF or W3C VC) via email/portal (REG-09). Whether digital replaces or supplements the physical card, and its legal weight, is a policy decision (REG-EXP-045); the physical card layout is unsourced (G-1). |
| P_REG_DOCVERIFY rule REG-07 | rule text | Replace the manual 'Y-flag' original-sighting control with a digital-upload-plus-verification-flag equivalent scored against an evidence standard (REG-07 / GOV.UK GPG45); photo ID = identity-only, birth certificate = name-verification. Evidence tiers per document class need architect/SME scoping. |
| P_REG_DATA_GOV (Govern registration reference data & capture validation) | process desc | Govern the registration reference/lookup tables (REG-DE-1..11) — adopt ISO 3166 for countries and a governed, versioned reference-data model (REG-06) — and define the capture-time validation rules (REG-05) and the extended-character / alias data model (REG-08) enforced by the submission processes. Reuses the cross-cutting MDM canonical model (BM-07). Row content of the 11 tables is unsourced (G-3); the RBAC grant cells are unsourced (G-2). |
| P_REG_DATA_GOV rule REG-06 | rule text | Adopt recognised code-list standards where they exist (ISO 3166-1 for COUNTRIES-TXT first) and move the 11 flat-.TXT lookup tables (REG-DE-1..11) to a governed, versioned reference-data model. The 10 Guyana/NIS-specific tables need their own governance model. Row content is unsourced (G-3). |
| T-OFF3 (Assess self-employed compliance (bona-fide)) | touchpoint desc | Compliance Division assesses the self-employed applicant's bona-fide status BEFORE any NIS number is generated (REG-EXP-029), on the certified self-employed flow (REG-PROC-4). The exact compliance criteria still need SME confirmation (REG-EXP-026, deferred). |
| reg_identifier (NIS / Employer / VC number register) | data entity desc | Canonical identifier register — the NIS number (generated via REG-BR-4 CHK_FOR_UPDATE), the 6-digit Employer Registration Number, and (deferred) the separate VC number. Enforces one NIS number per person for life (REG-EXP-039). VC number format is deferred (REG-EXP-032, SME). mode=to-be. |
| reg_refdata (Registration reference / lookup tables) | data entity desc | The 11 registration reference/lookup tables (REG-DE-1..11: COUNTRIES, MARITAL_STATUS, OCCUPATION_CLASSIFICATIONS, REGIONS_OF_GUYANA, SECTOR_CODES, WARDS_DISTRICTS, ILO_INDUSTRIAL_CLASSES, etc.), existence attested only. To be governed and versioned, ISO 3166 for countries (REG-06). Row content is unsourced (G-3, defer — needs source). mode=to-be. |
| reg_accessmatrix (Registration role / security access matrix) | data entity desc | The registration Role/Security Access Matrix (REG-DE-12) — structure extracted, grant cells unreadable/unpopulated. Folds into cross-cutting RBAC (BM-08); the grant-cell content (who-can-do-what) is unsourced and must be read out or SME-reconstructed (G-2, defer — needs source). No access-control fact is asserted here. mode=to-be. |
| reg_document (Registration document & verification flag) | data entity desc | Uploaded registration documents (TIN cert, Business Registration/Incorporation cert, ID, birth certificate — REG-BR-2) with a verification flag replacing the manual 'Y-flag' sighting (REG-07). Electronic third-party verification via interoperability (REG-03 → BM-02). Document-storage rules (formats, size, retention, versioning) deferred (REG-EXP-011, SME). mode=to-be. |
| reg_credential (NIS Social Security Card / digital certificate) | data entity desc | The NIS Social Security Card (REG-FRM-5 / R400F6, existence-only) plus an optional digital NIS card / verifiable digital certificate (QR-PDF or W3C VC) via email/portal (REG-09). Physical card field/layout is unsourced (G-1, defer — needs source). mode=to-be. |

## 12. Reuse of the Cross-Cutting Spine (structural stance, S-0)

Per the architect-approved `06_structure_proposal.md` (S-0), registration is modelled as a genuine line-of-business slice with five real end-user journeys and eighteen real touchpoints, but it deliberately does **not** re-model any cross-cutting foundational capability. The following cross-cutting building modules (`BM-*`) are reused by reference -- through shared systems (`authgw`, `interop`, `rulesengine`, `notify`, `mdm`, `casemgmt`) and through the `trace` field on the relevant node -- rather than duplicated as registration capabilities:

| Reused module | Where it appears in the registration graph |
|---|---|
| BM-01A -- whole-of-government authentication | T-ER1/T-EE1/T-SE1/T-VC1 (`authgw`); every journey's sign-in touchpoint |
| BM-02 -- once-only interoperability | T-ER2, T-OFF2 (`interop`); REG-03 folds into it for TIN/Business-Registration verification |
| BM-05 -- rules-as-code engine | T-VC2 / P_VC_SUBMIT step 'Verify VC eligibility against contribution history' (`rulesengine`) |
| BM-07 -- master data management | reg_person, reg_employer, reg_identifier, reg_refdata (`mdm`); P_REG_DATA_GOV |
| BM-08 -- RBAC | reg_accessmatrix (`authgw`); REG-DE-12 structure carried, grant cells unsourced (G-2) |
| BM-09 -- case management | reg_case (`casemgmt`); P_REG_CASE, P_REG_APPROVE |
| BM-10 -- notification hub | T-ER4, T-EE4, T-SE3, T-VC3 (`notify`); emitted by P_REG_APPROVE |
| BM-12 -- assisted-digital / offline parity | T-SE1, P_SE_SUBMIT (remote/hinterland applicants) |
| BM-15 -- dispute resolution | referenced at portfolio level for contribution-record disputes; no registration touchpoint models it directly |

## 13. Traceability & Provenance Appendix

Every node in `06_tobe.json` carries one or more `prov` entries of the form `{decision, file, locator}`. `decision` is the disposition recorded against a decision-log id in `05_decision_log.md` (e.g. `carry`, `new-from-intent`, `new-from-standard`, `reuse`); `file`/`locator` cite the certified as-is fact, stakeholder expectation, or enhancement the content traces to. Full persona-level provenance follows (all five personas, since the persona count is small enough to reproduce in full); full per-node provenance for every touchpoint, process, capability and data entity is in `06_tobe.json` and reproduced per-item in the PRDs and backlog.

**employer -- Employer**

| Decision | Source file | Locator |
|---|---|---|
| carry (§1 batch REG-ACT-1 Employer) | 02_certified.md | REG-ACT-1 Employer (R400F1) |
| new-from-intent REG-02 (§2d) | 05_decision_log.md | 2d REG-02; 04_enhancements REG-02; REG-EXP-001/064 |


**employee -- Employed Person**

| Decision | Source file | Locator |
|---|---|---|
| carry (§1 batch REG-ACT-2 Employed Person) | 02_certified.md | REG-ACT-2 Employed Person (insured-person flow) |
| new-from-intent REG-02, REG-EXP-039 (§2d/§2f) | 05_decision_log.md | 2d REG-02; 2f REG-EXP-039; REG-EXP-065 |


**selfemployed -- Self-Employed Person**

| Decision | Source file | Locator |
|---|---|---|
| carry (§1 batch REG-ACT-3 Self-Employed Person) | 02_certified.md | REG-ACT-3 Self-Employed Person (self-employed flow) |
| new-from-intent REG-EXP-029 (§2f) | 05_decision_log.md | 2f REG-EXP-029; 03_expectations REG-EXP-029 |


**voluntary -- Voluntary Contributor**

| Decision | Source file | Locator |
|---|---|---|
| carry (§1 batch REG-ACT-4 Voluntary Contributor) | 02_certified.md | REG-ACT-4 Voluntary Contributor (VC flow) |
| carry (§2a REG-BR-1, SME-certified); new-from-intent REG-EXP-040 (§2f) | 05_decision_log.md | 2a REG-BR-1; 2f REG-EXP-040 |


**regofficer -- Registration Officer / Inspector**

| Decision | Source file | Locator |
|---|---|---|
| carry (§1 batch REG-ACT-5..8/10/11/12; REG-ACT-9 GM for VC) | 02_certified.md | REG-ACT-5 Inspector s.31, REG-ACT-6 Senior Inspector (Georgetown), REG-ACT-7 Chief Inspector/Office Mgr/Supervisor, REG-ACT-8 Records Officer, REG-ACT-9 GM, REG-ACT-10 Records Section, REG-ACT-11 Supervisor-Registration, REG-ACT-12 Dispatch Clerk |
| new-from-intent REG-04 (§2d) | 05_decision_log.md | 2d REG-04; REG-PROC-7; REG-EXP-002/061 |

**REG-COR-1 -- journey-scope shared-process data edges (structure correction, applies to P_REG_ACCOUNT and P_REG_APPROVE)**

| Decision | Source file | Locator |
|---|---|---|
| APPROVED — option 2 (journey-qualified data edges), 2026-07-09 | 05_decision_log.md | §3 REG-COR-1 |
| Trigger case / evidence: J-SE transitively reached `reg_employer` via shared `P_REG_ACCOUNT`/`P_REG_APPROVAL`; certified as-is shows SE registration is person-side only | 02_certified.md; 01_asis.md | REG-DE-19/20, REG-PROC-4, REG-SYS-1; REG-E-10..16, REG-E-26..29 |

## GATE -- AWAITING HUMAN REVIEW

This BRD was re-generated mechanically from `outputs/registration/06_tobe.json` after the architect gate's **re-approval** of `06_structure_proposal.md` (`GATE: APPROVED`, 2026-07-09, REG-COR-1). Review for:

1. **J-SE data-scope exclusion (the specific correction under review):** confirm `reg_employer` does **not** appear for the self-employed journey anywhere in this BRD — §6 (Journeys at a Glance), §8.2 (P_REG_ACCOUNT / P_REG_APPROVE journey-scoped edges), and §8.3 (per-journey data scope) all show J-SE's reach as exactly `reg_person`, `reg_document`, `reg_case`.
2. That J-ER and J-OFF correctly **retain** `reg_employer` in the same three sections (§6, §8.2, §8.3), consistent with REG-COR-1's disposition (officer J-OFF keeps both entities; employer journey keeps its own).
3. That §8.2's rendering of the two shared processes' data edges (all edges, with journeys stated, including the unscoped ones on P_REG_APPROVE) matches `06_tobe.json` verbatim.
4. That the interactive map (`07_map.html`) reflects the same scoping when the J-SE journey or its touchpoints are highlighted — the inspector should show "only J-..." on the scoped edges and should not draw `reg_employer` into a J-SE highlight.
5. Capability/process grouping and portfolio framing accuracy at capability/portfolio altitude (unchanged from the prior projection).
6. Completeness of the rule-theme and open-items rollups (unchanged; REG-COR-1 is a structure/metadata correction, not a rule-content change).
7. That the reuse-of-cross-cutting-spine framing (Section 12) still accurately reflects `06_structure_proposal.md` S-0 (unchanged).
8. That no content beyond the graph has been introduced, and that the two editorial notes in Section 2 are clearly marked as Projector commentary, not graph text.

Approve to unblock downstream consumption, or return with corrections -- any correction to graph *content* routes back through the decision log, not a hand-edit here. Per standing scope, `07_backlog.md` and `07_prds/` are **not** part of this review; they are carried over unchanged from the prior projection and are out of scope going forward.
