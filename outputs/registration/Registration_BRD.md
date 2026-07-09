# Business Requirements Document (BRD) — NIS Registration Modernization

| | |
|---|---|
| **Document** | Registration Capability — Business Requirements Document |
| **Client** | National Insurance Scheme (NIS), Guyana |
| **Programme** | NIS System Modernization — Registration slice |
| **Author** | Mary — Business Analyst |
| **Date** | 2026-07-09 |
| **Version** | 1.0 (draft for review) |
| **Companion** | `outputs/registration/Registration_AsIs_ToBe_Analysis.md` |
| **Status** | Draft — for stakeholder & architect review |

> **Provenance & guardrail.** This BRD is derived solely from the certified registration knowledge-graph
> (`inputs/registration/01_asis.md`→`06_tobe.md`) and its expectations/enhancement companions. It does
> **not** ingest or reproduce any pre-existing BRD in `docs/`. Every requirement is traceable to a source
> node — as-is (`REG-*`), stakeholder intent (`REG-EXP-*`), benchmarked candidate (`REG-01..09`), or
> validated to-be node (`J-*`, `C_*`, `P_*`). Where a rule is unresolved it is recorded as an **open
> decision**, not stated as a requirement.

---

## 1. Executive summary

NIS registration today is a paper-and-hierarchy process: the four contributor types (Employer, Employed
Person, Self-Employed, Voluntary Contributor) register via R400-series paper forms, documents are
verified by physical sighting, a multi-tier officer chain adjudicates, and records are re-keyed into an
18-table legacy database. The online portal that exists (`REG-SYS-1`) only creates login accounts for
people who already hold a number — it does **not** register anyone.

This BRD specifies the business requirements to **move the registration transaction online end-to-end**,
standardise it across contributor types, verify documents and identities digitally, instrument the
approval chain with case tracking and SLAs, and issue a digital credential — while preserving the
statutory approval roles and providing an assisted/offline path for users without reliable access.

Requirements are prioritised (MoSCoW) and organised for phased delivery (Phase 0–3). Two hard go-live
blockers (an approved Privacy Policy and GM digital-signature legal standing) and a set of policy calls
(notably foreign-national handling, flagged "above our pay grade") sit outside build and must be
resolved by NIS management/legal.

---

## 2. Business context & problem statement

NIS is Guyana's compulsory contributory social-insurance scheme, administered from a Georgetown head
office plus ~14 regional offices. Registration is the entry point to the entire scheme — no
contributions, benefits, or entitlements exist without it.

**Problems with the current state (evidenced in the As-Is analysis §3.8):**

- **P1 — No digital registration.** The registration transaction is 100% paper; the portal manages
  accounts only (`REG-PROC-3/6/7/8`; external signals `REG-SIG-001/002/004`).
- **P2 — Opaque, bottlenecked approvals.** A four-tier manual chain with a Georgetown-only Senior
  Inspector step and no status visibility (`REG-PROC-7`, `REG-ACT-6`).
- **P3 — Unauditable verification.** Manual "Y-flag" document sighting with no digital trace
  (`REG-EXP-054`).
- **P4 — Fragile data.** 20/15-character Latin-only name fields, ungoverned flat-file reference data,
  no validation-at-entry, and legacy number-quality issues (`REG-DE-13`, `REG-DE-1..11`,
  `REG-EXP-016/017/025/041`).
- **P5 — Security gaps.** Employer signup form has no bot control; RBAC matrix is unpopulated
  (`REG-FRM-8`, `REG-DE-12`).

---

## 3. Business objectives & success measures

| # | Objective | Indicative success measure |
|---|---|---|
| O1 | Enable end-to-end online registration for all four contributor types | % registrations completed online without an office visit |
| O2 | Reduce registration turnaround and make it visible | Median days application→number issued; % applications with live status |
| O3 | Improve data quality & integrity at capture | % records passing validation at entry; reduction in duplicate/suspense numbers |
| O4 | Digitise & audit document verification | % documents verified digitally with retained evidence |
| O5 | Preserve inclusion (no digitisation exclusion) | Assisted/offline path available for every online-only journey |
| O6 | Standardise & govern reference data and access control | Reference lists under versioned governance; RBAC fully populated & enforced |

*Baselines and targets to be set with NIS during Phase 0 — current-state metrics are not established in
the source corpus.*

---

## 4. Scope

### 4.1 In scope
- Registration for **Employer** (J-ER), **Employed Person** (J-EE), **Self-Employed** (J-SE),
  **Voluntary Contributor** (J-VC), and the internal **Officer/Inspector** review journey (J-OFF).
- Account creation/login (`C_ACCOUNT`), the four registration line-of-business capabilities, approval
  (`C_REG_APPROVAL`), registration data (`C_REG_DATA`) and documents (`C_REG_DOCS`).
- NIS-number & Employer-Registration-Number issuance; digital credential issuance.
- Registration reference data, the RBAC matrix, and lifetime self-service forms (card replacement,
  name/address change).

### 4.2 Out of scope (reused shared services / other capabilities)
- Shared authentication (`BM-01A`/`authgw`), once-only interoperability (`BM-02`/`interop`),
  rules-as-code (`BM-05`/`rulesengine`), MDM (`BM-07`/`mdm`), RBAC platform (`BM-08`), notifications
  (`BM-10`/`notify`), assisted-digital design (`BM-12`), dispute/correction (`BM-15`) — **consumed, not
  built here.**
- Contributions processing (Forms C100F1A / F200F1) — cross-referenced (gap G-7), owned by the
  contributions slice.
- National biometric / national-ID de-duplication (`BM-03`) — deferred, outside project authority.

---

## 5. Stakeholders

| Stakeholder | Interest in registration |
|---|---|
| Employers | Register business & employees; bulk enrolment |
| Employed / Self-Employed / Voluntary contributors | Obtain & maintain their NIS number and credential |
| Records Section (`REG-ACT-10`) | Owns the registration document set & data entry |
| Inspectors / Senior / Chief Inspectors (`REG-ACT-5/6/7`) | Statutory eligibility adjudication |
| Records Officer / Supervisor-Registration (`REG-ACT-8/11`) | Number allotment, sign-off |
| General Manager (`REG-ACT-9`) | Sole authority for VC; digital-signature owner |
| Compliance Division | Self-employed bona-fide assessment |
| NIS ICT / Systems Analyst | NIMS, migration, number-generation logic |
| NIS management / legal | Policy calls & go-live blockers (Privacy Policy, digital signature) |
| Delivery team (PM / Architect / Dev) | Downstream PRD, architecture, build |

---

## 6. Current-state summary

See the companion As-Is/To-Be analysis §3 for the full picture. In brief: paper R400 forms →
manual document sighting → four-tier approval chain → number allotted by Records Officer → physical
Social Security Card via employer; 18 legacy `IP_*`/`ER_*` tables; 11 flat-file reference lists; an
account-only online portal; and a structure-only RBAC matrix.

---

## 7. Business requirements — functional

Priorities: **M** Must / **S** Should / **C** Could / **W** Won't-this-release (MoSCoW). "Phase" is the
proposed delivery phase (analysis §7).

### 7.1 Accounts & access (`C_ACCOUNT`, `P_REG_ACCOUNT`)

| ID | Requirement | Pri | Phase | Trace |
|---|---|---|---|---|
| FR-01 | Both employer and insured-person "create account" flows shall apply bot/abuse mitigation (CAPTCHA, rate-limiting, or risk challenge) | M | 1 | REG-01, `REG-FRM-8` |
| FR-02 | Account authentication shall integrate with the shared government auth layer, not a bespoke NIS login | M | 1 | BM-01A, `authgw` |
| FR-03 | The VC registration option shall be surfaced **only** to existing NIS-number holders and hidden from first-time/new-user flows | M | 3 | `REG-EXP-040`, J-VC |

### 7.2 Employer registration (`C_EMPLOYER_REG`, `P_ER_SUBMIT`, J-ER)

| ID | Requirement | Pri | Phase | Trace |
|---|---|---|---|---|
| FR-04 | Employers shall complete the full registration transaction online and receive an auto-generated Employer Registration Number — not merely create an account | M | 1 | REG-02, `REG-EXP-001/064` |
| FR-05 | The employer form shall enforce real-time field validation (TIN format, email, date, region/district lookup) | M | 1 | REG-05, `REG-EXP-064` |
| FR-06 | The system shall capture new fields not in the legacy form — including a **Trade Name** field | S | 1 | `REG-EXP-060` |
| FR-06a | The system shall support registration of a **group of institutions / an employer operating multiple branches**, applying the confirmed NIS rules on whether branches receive separate registration numbers or sub-codes | S | 1 | `REG-EXP-007`, `REG-DE-27/28` |
| FR-07 | The system shall support a document checklist by entity type (sole trader, partnership, incorporated, cooperative) and block submission on incomplete mandatory documents | S | 1 | `REG-EXP-004/064` |
| FR-08 | The system shall run a business-name + owner-name duplicate check before Records intake | M | 1 | REG-05, `REG-EXP-062` |
| FR-09 | The system shall support a state-allowance-employer carve-out (e.g. judge employing domestic staff) requiring Form R1 + ID only, no business registration | S | 3 | `REG-EXP-029/064` |

### 7.3 Employed-person registration (`C_EMPLOYEE_REG`, `P_EE_SUBMIT`, J-EE)

| ID | Requirement | Pri | Phase | Trace |
|---|---|---|---|---|
| FR-10 | Employed persons shall be registered online and receive an auto-generated NIS number (A/B prefix + digits + check digit) issued on Records Supervisor sign-off | M | 1 | REG-02, `REG-EXP-065`, `REG-BR-4` |
| FR-11 | The NIS-number generation shall replicate the legacy `CHK_FOR_UPDATE` algorithm exactly (Luhn-style check digit, A=odd/B=even prefix) | M | 1 | `REG-BR-4`, `REG-EXP-015` |
| FR-12 | The system shall enforce **one NIS number per person for life**: a status change (e.g. employed→self-employed) updates the existing record, never issues a new number | M | 1 | `REG-EXP-039` |
| FR-13 | The system shall detect duplicates (name + DOB, + former name, + mother's name) ahead of Records Clerk review and flag/inform the applicant | M | 1 | REG-05, `REG-EXP-018/065` |
| FR-14 | The system shall provide a bulk/CSV batch-submission channel for employer HR departments to register multiple employees | S | 1 | `REG-EXP-001/065` |
| FR-15 | Late registration (>1 year after employment start) shall auto-route to a Compliance Inspector | S | 2 | `REG-EXP-065` |
| FR-16 | Insured persons shall access lifetime self-service forms online — replacement card (R400F13), change of name (R400F23), change of address (R400F23A) | S | 3 | `REG-EXP-058`, `P_EE_SELFSERVE` |

### 7.4 Self-employed registration (`C_SELFEMP_REG`, `P_SE_SUBMIT`, `P_SE_COMPLIANCE`, J-SE)

| ID | Requirement | Pri | Phase | Trace |
|---|---|---|---|---|
| FR-17 | Self-employed registration shall be **compliance-first**: Compliance Division bona-fide assessment occurs *before* any NIS number is generated | M | 3 | `REG-EXP-029`, `P_SE_COMPLIANCE` |
| FR-18 | The pathway shall accommodate trades without a registered business (plumber, vendor) and individuals acting as employers as valid cases, not edge failures | S | 3 | `REG-EXP-029` |
| FR-19 | The self-employed form shall add telephone (landline), cell phone, and email fields | S | 1 | `REG-EXP-060` |
| FR-20 | Self-employed registration forms shall be submittable digitally or printable for physical submission | C | 3 | `REG-EXP-059` |

### 7.5 Voluntary Contributor registration (`C_VC_REG`, `P_VC_SUBMIT`, J-VC)

| ID | Requirement | Pri | Phase | Trace |
|---|---|---|---|---|
| FR-21 | VC eligibility (holds NIS number, was employed/self-employed, ≥100 paid contributions, applies within eligibility window) shall be verifiable at application | M | 3 | `REG-BR-1`, `REG-EXP-031` |
| FR-22 | VC applications shall route directly to the General Manager as sole authority (bypassing the Inspector chain) | M | 3 | `REG-EXP-033/063` |
| FR-23 | The system shall issue the appropriate notice on VC outcome — Notice of Issue on approval, Notice of Disallowance on rejection | S | 3 | `REG-PROC-5`, `REG-EXP-035` |

### 7.6 Approval, case-tracking & documents (`C_REG_APPROVAL`, `C_REG_DOCS`, `P_REG_CASE`, `P_REG_APPROVE`, `P_REG_DOCVERIFY`, J-OFF)

| ID | Requirement | Pri | Phase | Trace |
|---|---|---|---|---|
| FR-24 | The approval hierarchy shall be modelled as a digital, persona-specific workflow (Employer/SE multi-tier with Georgetown vs local variation; VC = GM only) | M | 2 | `REG-EXP-061`, `P_REG_APPROVE` |
| FR-25 | Applicants and staff shall see live case status/queue position for a submitted application | M | 2 | REG-04, `REG-EXP-002`, `P_REG_CASE` |
| FR-26 | The system shall support SLA turnaround targets with escalation on breach (targets TBC with NIS) | S | 2 | REG-04, `REG-EXP-044` |
| FR-27 | The workflow shall distinguish automated non-permanent rejections (system-detected duplicates) from human-raised rejections (incomplete docs, formal officer rejection) | S | 2 | `REG-EXP-062/063` |
| FR-28 | Document verification shall be digital: applicant uploads document images; a defined evidence standard scores/flags verification, replacing the manual "Y-flag" | M | 2 | REG-07, `REG-EXP-054` |
| FR-29 | Photo ID shall be treated as identity-only; the birth certificate as the name-verification document | S | 2 | REG-07, `REG-EXP-054` |
| FR-30 | TIN and Business-Registration/Incorporation documents shall be verified electronically against the source registry at submission (once-only), instead of paper attachment | S | 2 | REG-03, `BM-02` |
| FR-31 | The system shall enforce document storage rules — accepted formats (PDF/JPG/PNG), max size (e.g. 5MB), retention, versioning (specifics TBC) | S | 2 | `REG-EXP-011/064` |

### 7.7 Reference data, credential & notifications (`C_REG_DATA`, `reg_credential`)

| ID | Requirement | Pri | Phase | Trace |
|---|---|---|---|---|
| FR-32 | The 11 reference lists shall move from flat `.TXT` files to governed, versioned reference data, adopting international standards where they exist (ISO 3166 for countries) | S | 1 | REG-06, `REG-EXP-042` |
| FR-33 | The data model shall support full Unicode/UTF-8 and longer name fields (removing 20/15-char truncation), and card/voucher printing of special characters | M | 1 | REG-08, `REG-EXP-041` |
| FR-34 | The system shall provide a distinct, searchable alias/"call name" field separate from the legal name | S | 1 | REG-08, `REG-EXP-057` |
| FR-35 | The system shall issue a digital NIS card / verifiable credential (e.g. QR-PDF or W3C VC) via email/portal, alongside or ahead of the physical card | S | 3 | REG-09, `REG-EXP-045` |
| FR-36 | The system shall notify applicants automatically at each registration stage (received, verified, approved, number issued) with fallback for invalid email | S | 2 | `REG-EXP-047` → BM-10 |
| FR-37 | The system shall decide & implement whether the employer is notified when a new employee's NIS number is issued | C | 2 | `REG-EXP-048` |

### 7.8 Access control (`reg_accessmatrix`)

| ID | Requirement | Pri | Phase | Trace |
|---|---|---|---|---|
| FR-38 | The RBAC matrix shall be fully populated (roles × actions × registration types) and enforced | M | 2 | `REG-DE-12`, `REG-EXP-043`, BM-08 |

---

## 8. Business requirements — non-functional

| ID | Requirement | Pri | Trace |
|---|---|---|---|
| NFR-01 | **Inclusion / assisted-digital.** Every online-only journey shall have an assisted or offline-parity path (hinterland, offshore/oil-rig, rural workers) | M | `REG-EXP-027/056` → BM-12 |
| NFR-02 | **Security.** Registration endpoints shall follow OWASP authentication/automated-threat guidance; PII fields shall be access-controlled per RBAC | M | REG-01, BM-08 |
| NFR-03 | **Privacy & legal.** A legally reviewed Privacy Policy & Terms of Use shall be in force before go-live | M (blocker) | `REG-EXP-046` |
| NFR-04 | **Legal validity of signatures.** GM digital signature shall meet Guyanese legal standing (standard, CA, platform TBC) | M (blocker) | `REG-EXP-052` |
| NFR-05 | **Data quality.** Field-level validation (format, range, check-digit) shall run at point of capture across all channels | M | REG-05, `REG-EXP-020` |
| NFR-06 | **Auditability.** Document verification and approval actions shall retain an audit trail (who/when/outcome) | M | REG-07, `REG-BR-2` |
| NFR-07 | **Interoperability.** Cross-registry checks shall use the shared once-only/API layer, not point integrations | S | BM-02 |
| NFR-08 | **Multi-office access.** All 13 offices shall have appropriate access under the chosen centralised-vs-partitioned data architecture (decision TBC) | M | `REG-EXP-049/050` |
| NFR-09 | **Document control.** Printed forms shall carry ISO numbers and revision dates | S | `REG-BR-3` |
| NFR-10 | **Migration integrity.** Legacy records shall migrate with duplicate/suspense/invalid-number resolution and enrichment of incomplete records | M | `REG-EXP-016/017/025` |
| NFR-11 | **Data residency / sovereignty.** PII shall remain within Guyana; it shall not be stored in, transit, or be rendered by any system hosted outside Guyana. Non-PII operational data may reside abroad. (NIS/Employer number is PII) | M | Guyana data-sovereignty law (surfaced during architecture; see AD-20) |

---

## 9. Key business rules (carried from as-is, to be preserved/encoded)

- **BR-a — NIS number:** `CHK_FOR_UPDATE` algorithm (`REG-BR-4`); one number per person for life
  (`REG-EXP-039`).
- **BR-b — VC eligibility:** ≥100 paid contributions + **within 1 year of ceasing employment** + prior
  insured status (`REG-BR-1`). *(OD-7 resolved by NIS 2026-07-09: the window is 1 year; the 2-year
  framing in `REG-EXP-031` is superseded.)*
- **BR-c — Required documents by type** (`REG-BR-2`).
- **BR-d — Self-employed:** bona-fide assessment before number issuance (`REG-EXP-029`).
- **BR-e — VC approval:** GM sole authority (`REG-EXP-033`).

---

## 10. Data requirements

Consolidate the 18 legacy `IP_*`/`ER_*` tables (`REG-DE-13..30`) into the governed To-Be entities:
`reg_person`, `reg_employer`, `reg_identifier`, `reg_refdata`, `reg_accessmatrix`, `reg_document`,
`reg_case`, `reg_credential`. Requirements: extended/Unicode names + alias (FR-33/34), validation layer
(FR-05/13), governed reference data (FR-32), populated RBAC (FR-38), document store (FR-31), case object
(FR-25), digital credential (FR-35). Migration must resolve the legacy number-quality issues (NFR-10).

---

## 11. Delivery phasing

Per the As-Is/To-Be analysis §7: **Phase 0** Unblock & discover → **Phase 1** Close the transaction
(REG-02 anchor) → **Phase 2** Verify & instrument → **Phase 3** Complete personas & credential.
Assisted-digital parity (NFR-01) applies across every phase that adds a digital-only path.

---

## 12. Assumptions

- The target is a **new platform (Salesforce-based) that replaces** both the legacy NIMS back-office
  system and the current account-only portal (`REG-SYS-1`). The existing portal confirms direction and
  offers reference UX, but is not a foundation to extend — REG-02's "close the transaction" intent is
  delivered on the new build (plan for build-and-migrate, not extend-in-place).
- Shared platform services (auth, interop, rules, MDM, notify, RBAC, dispute) are being delivered by
  the cross-cutting programme and are available to consume.
- Several inputs are already available in NIS client documentation — the 13-office list
  (`REG-EXP-050`), occupation/sector code lists (`REG-EXP-042`), the physical card layout, and the
  reference-list content — and will be incorporated from those docs. The RBAC grant matrix
  (`REG-EXP-043`) remains committed-but-outstanding and is needed in Phase 0.

---

## 13. Constraints & dependencies

- **Blockers (external to build):** Privacy Policy (NFR-03), GM digital-signature legal standing
  (NFR-04).
- **Cross-capability dependency:** contributions boundary (gap G-7) and all reused shared services (§4.2).
- **Source gaps:** RBAC grant cells (G-2) and R400F5/F5A/F6 field content (G-4) remain open. Physical
  card layout (G-1) and reference-list content (G-3) are **available in NIS client documentation** (per
  NIS, 2026-07-09) and will be incorporated rather than treated as gaps. Portal domain (G-5) is moot
  under the replacement approach.

---

## 14. Open decisions (require NIS SME / management / legal)

| ID | Decision | Owner | Trace |
|---|---|---|---|
| OD-1 | Foreign-national / illegal-entrant registration handling — **highest sensitivity, "above our pay grade"**. **Status: PENDING FROM CLIENT** (NIS to provide the ruling; blocks design of this scenario) | NIS mgmt/legal (client) | `REG-EXP-055` |
| OD-2 | Late-registration penalty existence & enforcement sequence | Compliance/legal | `REG-EXP-012/013` |
| OD-3 | Change-of-ownership & branch/group-registration rules — **rules exist in NIS client docs (per NIS, 2026-07-09); to be incorporated, not decided.** Data-model support already present (`ER_BASIC2`: OWNERSHIP_CODE/PREVIOUS_OWNER/DATE_OF_ACQUISITION; `ER_OWNER`) | Incorporate from client docs | `REG-EXP-006/007`, `REG-DE-27/28` |
| OD-4 | Multiple-employer contribution refund workflow | Records/policy | `REG-EXP-024` |
| OD-5 | Reject self-employed payment below re-assessed rate? ("NIS doesn't refuse money") | GM/legal | `REG-EXP-030` |
| OD-6 | Centralised vs. partitioned multi-office data architecture | Architect/NIS ICT | `REG-EXP-049` |
| OD-7 | ~~VC eligibility window — 1 year vs 2 years~~ **RESOLVED (NIS, 2026-07-09): 1 year.** | Closed | `REG-BR-1` |
| OD-8 | Suspense/invalid/duplicate legacy-number resolution approach | NIS ICT | `REG-EXP-016/017/025` |
| OD-9 | Digital credential — replace or supplement physical card; legal weight | GM/legal/architect | `REG-EXP-045`, REG-09 |
| OD-10 | Beneficiary capture — at registration or at claim? | Records/policy | `REG-EXP-021` |

---

## 15. Acceptance criteria (release-level)

- **AC-1** An employer and an employed person can each complete registration online and receive a valid,
  correctly check-digited number without an office visit. *(FR-04, FR-10, FR-11)*
- **AC-2** A status change reuses the existing NIS number; no new number is issued. *(FR-12)*
- **AC-3** Duplicate applications (name+DOB / business-name+owner) are detected and flagged before human
  review. *(FR-08, FR-13)*
- **AC-4** Uploaded documents are verified digitally with a retained audit trail; no "Y-flag" paper
  sighting is required for the online path. *(FR-28, NFR-06)*
- **AC-5** An applicant can see the live status of their application through the approval chain. *(FR-25)*
- **AC-6** Self-employed applicants pass Compliance bona-fide assessment before a number exists.
  *(FR-17)*
- **AC-7** The VC option appears only to existing number-holders and routes to the GM. *(FR-03, FR-22)*
- **AC-8** Names with accents/hyphens and >20-char surnames are stored and printed correctly; an alias
  field is searchable. *(FR-33, FR-34)*
- **AC-9** RBAC is populated and enforced; unauthorised actions are blocked. *(FR-38)*
- **AC-10** Every online-only journey has a working assisted/offline path. *(NFR-01)*
- **AC-11** Privacy Policy and GM digital-signature legal standing are in force before go-live. *(NFR-03,
  NFR-04)*

---

## 16. Requirements traceability matrix (summary)

| Source | Requirements it drives |
|---|---|
| REG-01 (bot mitigation) | FR-01, NFR-02 |
| REG-02 (close transaction) | FR-04, FR-10, FR-14 |
| REG-03 (once-only verify) | FR-30, NFR-07 |
| REG-04 (case tracking/SLA) | FR-25, FR-26 |
| REG-05 (validation at entry) | FR-05, FR-08, FR-13, NFR-05 |
| REG-06 (governed ref data) | FR-32 |
| REG-07 (digital doc verify) | FR-28, FR-29, NFR-06 |
| REG-08 (Unicode/alias names) | FR-33, FR-34 |
| REG-09 (digital credential) | FR-35 |
| `REG-BR-1/2/4` (as-is rules) | FR-11, FR-12, FR-21, BR-a..e |
| `REG-EXP-029` (compliance-first) | FR-17, FR-18 |
| `REG-EXP-039/040` (one-number / VC placement) | FR-03, FR-12 |
| `REG-EXP-061..063` (approval/rejection design) | FR-24, FR-27 |
| BM-08 / BM-10 / BM-12 (cross-cutting) | FR-36, FR-38, NFR-01 |

---

*Prepared by Mary (Business Analyst), v1.0 draft. Ready for review with NIS Records/Compliance
stakeholders and the delivery architect. Recommended next step: hand to John (PM) to elaborate into a
PRD, and to Winston (Architect) for the solution design — after the Phase 0 open decisions (§14) have
owners and target dates.*
