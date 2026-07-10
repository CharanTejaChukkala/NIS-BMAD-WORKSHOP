GATE: APPROVED (2026-07-10) — human reviewed and approved after an independent stitch-verification
pass: all 7 capability graphs merged with zero node/rule loss (296 rules exact), the 10 data-entity
removals confirmed as exactly the deliberate INSURED_PERSON/EMPLOYER canonical folds with no dangling
references, load-bearing rule text verified verbatim (BR-26 rounding, widower age both-sides-open,
$280,000 ceiling, $750,000 UB threshold), 20/20 systems carried, map byte-identical to a fresh build,
and validator clean (0 errors). Outstanding follow-up remains tracked, not lost: benefits.C-1 and
debt-management.BR-16 still route back to their Arbiters for SME confirmation of the ceiling ruling.
This closes the discovery-to-target-state pipeline run.

# Business Requirements Document -- NIS Guyana Unified To-Be System

**NIS Guyana Discovery-to-Target-State Pipeline -- Projector output (global run)**

> Unified across all seven architect-approved capability slices: cross-cutting, registration,
> benefits, contributions, compliance, debt-management, refunds-appeals.

## 0. How to Read This Document

This BRD is **generated mechanically from `outputs/_global/tobe_master.json`** (and its companion
narrative `tobe_master.md`), the Weaver's unified to-be graph, plus `outputs/_global/conflicts.md`
for the Global Reconciliation Gate's recorded decisions. It adds no logic and consults no prior BRD
or Blue Prints document -- including no per-capability `07_brd.md`, which were used only as a
**shape** reference for how a graph-generated BRD is organized, never as a source of content. Every
statement below is a direct rendering of a graph node (persona, journey, touchpoint, capability,
process, system, data entity) or its `desc`/`prov`/`meta` field, or of the recorded human decisions
in `conflicts.md`. Where the source content itself references an open item -- an unresolved
cross-capability conflict, a deferred rule, an intra-capability gap -- that is carried through
verbatim as a flag for stakeholders. Nothing is filled in on the Projector's own initiative: an
unresolved value stays unresolved.

**Altitude.** This document is scoped to the **whole system**, at capability/portfolio altitude. It
presents the unified portfolio across all seven namespaced capability slices, the two canonical
cross-capability entities, and the cross-capability resolutions/conflicts the Weaver surfaced. It
does **not** re-derive each slice's own full BRD detail (rule-by-rule, touchpoint-by-touchpoint) --
that already exists at `outputs/<capability>/07_brd.md` for each slice and is not duplicated here.
Full per-node detail for every persona, journey, touchpoint, capability, process, system and data
entity in the master graph is rendered in the interactive map, `outputs/_global/07_map.html`.

**Standing scope note.** Per the standing engagement decision, the Projector produces the
interactive map and this BRD only for the global run. `07_backlog.md` and `07_prds/` are **not**
generated.

**Dual provenance.** Every node in the master graph retains its original `prov` block(s) from its
contributing capability (decision-log id + source `{file, locator}`), plus -- for the two canonical
entities and the cross-capability links -- an added Weaver provenance entry citing `tobe_master.md`
and the merge/link rationale. This BRD reproduces the load-bearing provenance inline; full
per-node provenance is in `tobe_master.json`.

## 1. Purpose & Title

The unified NIS Guyana to-be system: how an insured person, employer, self-employed person,
survivor, pensioner, medical/care provider, voluntary contributor, refund/appeal claimant and every
internal NIS role register, contribute, claim benefits, obtain compliance certificates, have debt
established and recovered, and seek refunds or appeals -- across seven independently-gated
capability slices woven into one coherent target-state graph, sharing two canonical master entities
(Insured Person, Employer) and a merged platform-systems registry.

## 2. Executive Summary

*(Reproduced from `tobe_master.json` `meta.lede`, verbatim.)*

> Composed by the Weaver by merging and linking ONLY -- no new logic. Each slice's architect-approved
> `06_tobe.json` is carried intact and namespaced by capability. Shared platform systems are merged
> into one registry. Shared master entities are resolved into canonical nodes by OFFICIAL CODE:
> **Insured Person** (NIS number) and **Employer** (employer registration number), each unioning
> attributes and preserving every contributor's provenance. Cross-capability references become
> explicit edges -- notably benefits.B-26 (Undrawn Benefit) is linked to the fully-built content in
> refunds-appeals. Every node stays mode=to-be. This master graph is NOT final: it is gated at the
> Global Reconciliation Gate until architect+product decide every conflict in `conflicts.md` (the
> 4-way insurable-earnings ceiling first) and approve the canonical entity registry.

> **Editorial note (Projector, not part of the graph text above):** the Global Reconciliation Gate
> has since recorded **`GATE: APPROVED (2026-07-09)`** on `conflicts.md` -- both CONFLICT-01
> (ceiling) and CONFLICT-02 (contribution mastering) have recorded human decisions, and the
> canonical entity registry is approved -- which is why the Projector is running. See Section 12 for
> the full disposition of both conflicts and everything else the Weaver surfaced.

## 3. Strategic Framing

*(Reproduced from `tobe_master.json` `meta.takeaway`, verbatim.)*

> The master graph is the honest union of seven independently-gated slices plus two canonical
> shared masters and the explicit cross-capability links between them. Conflicts across
> capabilities are **surfaced, never merged**: the insurable-earnings ceiling is disputed four ways
> across benefits, contributions and debt-management and is routed to the gate, not resolved here.
> Intra-capability open items (widower age, signatory/code disputes) stay exactly as each slice left
> them.

## 4. System Portfolio at a Glance

The master graph unions **7 architect-approved capability slices**, each namespaced by a two-to-four
letter prefix so no node collides and every node's origin is explicit in its id. Totals below are
reproduced from the Weaver's own validation run (`tobe_master.md` §Validation): **39 personas, 42
journeys, 135 touchpoints, 61 capabilities, 71 processes, 20 systems (merged), 67 data entities
(incl. 2 canonical)** -- 0 errors, 0 warnings, referential integrity passes across the whole system.

| Namespace | Capability slice | Personas | Journeys | Touchpoints | Capabilities | Processes | Architect gate |
|---|---|---|---|---|---|---|---|
| `cc:` | cross-cutting | 8 | 8 | 22 | 15 | 17 | APPROVED 2026-07-09 (re-approved after COR-1 amendment) |
| `reg:` | registration | 5 | 5 | 18 | 8 | 11 | APPROVED 2026-07-09 (re-approved after REG-COR-1 amendment) |
| `ben:` | benefits | 7 | 8 | 27 | 10 | 13 | APPROVED 2026-07-09 |
| `con:` | contributions | 3 | 3 | 11 | 6 | 6 | APPROVED 2026-07-09 |
| `comp:` | compliance | 3 | 5 | 16 | 7 | 7 | APPROVED 2026-07-09 |
| `dm:` | debt-management | 7 | 8 | 23 | 8 | 9 | APPROVED 2026-07-09 |
| `ra:` | refunds-appeals | 6 | 5 | 18 | 7 | 8 | APPROVED 2026-07-09 |
| **Total** | | **39** | **42** | **135** | **61** | **71** | all 7 cleared |

All seven `06_structure_proposal.md` gates carry a recorded `GATE: APPROVED` marker (verified before
weaving, per `tobe_master.md` line 3-6). The Global Reconciliation Gate on `conflicts.md` cleared
2026-07-09, which is the precondition for this Projector run.

## 5. Canonical Cross-Capability Entities

Identity is by **official code**, never by name. Both canonical entities merge cleanly -- every
contributor masters them in `mdm`, so no master conflict was introduced by the merge.

### 5.1 `INSURED_PERSON` -- code = NIS number, master = `mdm`

Folds five capability-local records, all attested to master in `mdm`:

| Capability | Local node | As named locally |
|---|---|---|
| cross-cutting | `cc:insured` | Insured Person master record |
| registration | `reg:reg_person` | Insured-person registration record |
| benefits | `ben:ben_person` | Insured person / claimant reference |
| contributions | `con:con_contributor` | Self-employed / insured contributor reference |
| refunds-appeals | `ra:ra_person` | Insured person / applicant / claimant reference |

All 7 contributors' `prov` entries are preserved on the canonical node. The merge produced **23
cross-capability edges** -- every process that read a local person record now edges to
`INSURED_PERSON` (across cross-cutting, registration, benefits, contributions, refunds-appeals).

### 5.2 `EMPLOYER` -- code = employer registration number, master = `mdm`

Folds five capability-local records, all attested to master in `mdm`:

| Capability | Local node | As named locally |
|---|---|---|
| cross-cutting | `cc:employer` | Employer record |
| registration | `reg:reg_employer` | Employer registration record |
| contributions | `con:con_employer` | Employer reference |
| compliance | `comp:comp_employer` | Employer / applicant reference (cross-capability boundary) |
| refunds-appeals | `ra:ra_employer` | Employer reference (principal / secondary) |

All 7 contributors' `prov` entries are preserved. The merge produced **11 cross-capability edges** to
`EMPLOYER` (cross-cutting, registration, contributions, compliance, refunds-appeals).

### 5.3 Two identified entities NOT force-merged (documentation-level only)

- **NIS Board / General Manager -- canonical governance actor, no official code.** The
  identity-by-code rule cannot key an actor with no official code, and each slice's architect
  deliberately kept its own internal role framing, so force-merging the personas would over-merge
  distinct approved roles. Recorded as one canonical governance actor embodied across the system by
  `cc:board` (NIS Board & Executive), `ben:benefitsofficer` (embeds Benefits Officer / Medical Board /
  **General Manager**), `dm:authority` (embeds Finance Controller / **Chairman NI Board** /
  Subcommittee / **General Manager**), `ra:nisofficer` (GM approvals embedded), and `comp`'s MDM
  reference (flagged as a cross-capability boundary). **No graph mutation was made; flagged for
  product/architect confirmation.**
- **`dm:dm_debtor` -- compound debtor reference, NOT force-merged.** Debt-management's `dm_debtor`
  ("Debtor reference (employer / self-employed)") spans **both** canonical entities. It is kept as
  its own namespaced node (master `mdm`) rather than split, which would invent structure. It
  **resolves to** `EMPLOYER` + `INSURED_PERSON` at their debtor facet, recorded for the gate rather
  than mutated.

## 6. Capability Portfolio (Epics) by Slice

Sixty-one capabilities organize the system into seven line-of-business/platform slices. Every
capability is tagged `mode=to-be` and carries a `reuse` tier (`country` -- whole-of-government reuse;
`core` -- reusable NIS-wide service). Full capability descriptions, trace ids and process mappings
are in each slice's own `outputs/<capability>/07_brd.md` §4 and in the interactive map; this table is
the portfolio index across all seven.

### 6.1 `cc:` Cross-cutting -- shared platform & statutory spine (15 capabilities)

| ID | Capability | Domain | Reuse |
|---|---|---|---|
| C_AUTH | Whole-of-government authentication | Platform foundations | country |
| C_SELFSERVICE | Online self-service access | Platform foundations | core |
| C_INTEROP | Registry interoperability (once-only) | Platform foundations | country |
| C_MDM | Master data management & canonical model | Platform foundations | core |
| C_RBAC | Role-based access control & security | Platform foundations | core |
| C_RULES | Rules-as-code / configurable statutory rules | Platform foundations | country |
| C_NOTIFY | Multi-channel notifications | Platform foundations | core |
| C_ANALYTICS | Analytics, actuarial & fraud monitoring | Platform foundations | core |
| C_CASE | Case management & status tracking | Platform foundations | core |
| C_DISPUTE | Data correction & dispute resolution | Platform foundations | core |
| C_PAYDATA | Payment-data integrity & entitlement view | Platform foundations | core |
| C_GOV | Fund governance & reporting | Statutory & governance | country |
| C_CONTRIB_FW | Contribution & registration framework | Statutory & governance | country |
| C_BENEFIT_FW | Benefit entitlement framework | Statutory & governance | country |
| C_ADJUD | Statutory claims determination & appeals | Statutory & governance | country |

### 6.2 `reg:` Registration (8 capabilities)

| ID | Capability | Domain |
|---|---|---|
| C_ACCOUNT | Self-service account creation & portal access | Registration (line of business) |
| C_EMPLOYER_REG | Employer registration & Employer-Number issuance | Registration (line of business) |
| C_EMPLOYEE_REG | Employed-person registration & NIS-number issuance | Registration (line of business) |
| C_SELFEMP_REG | Self-employed registration (compliance-first) | Registration (line of business) |
| C_VC_REG | Voluntary-contributor registration | Registration (line of business) |
| C_REG_APPROVAL | Registration approval, case-tracking & issuance | Registration (line of business) |
| C_REG_DATA | Registration data model, capture-time validation & reference data | Registration data & documents |
| C_REG_DOCS | Registration document verification & credentials | Registration data & documents |

### 6.3 `ben:` Benefits (10 capabilities)

| ID | Capability | Domain |
|---|---|---|
| C_LTB | Long-Term benefit adjudication (Old Age, Invalidity) | Benefit branch (line of business) |
| C_SURV | Survivors, Death & Funeral benefit adjudication | Benefit branch (line of business) |
| C_STB | Short-Term benefit adjudication (Sickness, Maternity, Care) | Benefit branch (line of business) |
| C_IND | Industrial benefit adjudication (Injury, Med Care, Disablement, Constant Attendance) | Benefit branch (line of business) |
| C_CARICOM | CARICOM totalisation benefit adjudication | Benefit branch (line of business) |
| C_ELIG | Eligibility determination & benefit calculation | Shared benefit spine |
| C_MEDEVID | Medical evidence & provider management | Shared benefit spine |
| C_ADJUD | Claim adjudication, approval, appeals & status | Shared benefit spine |
| C_PAY | Benefit disbursement & payment management | Shared benefit spine |
| C_GOV | Benefit data, parameters, case history & staff access | Benefit data & governance |

### 6.4 `con:` Contributions (6 capabilities)

| ID | Capability | Domain |
|---|---|---|
| C_EMP | Employer contribution-schedule collection | Contribution collection (line of business) |
| C_SE | Self-employed contribution & income declaration | Contribution collection (line of business) |
| C_RECON | Contribution reconciliation, posting & finance/GL integration | Contribution processing (shared) |
| C_ARREARS | Late-payment interest & arrears / debt management | Compliance & collections (shared) |
| C_PARAM | Rate / ceiling / penalty parameter governance | Contribution data & governance (shared spine) |
| C_DATA | Contribution data, interfaces, access & service governance | Contribution data & governance (shared spine) |

### 6.5 `comp:` Compliance (7 capabilities)

| ID | Capability | Domain |
|---|---|---|
| C_CERT | Compliance Certificate determination (Temporary / Standard / Trusted Traders) | Compliance line of business |
| C_NL | Non-Liability determination | Compliance line of business |
| C_ADJUD | Investigation, verification, approval & issuance (shared adjudication spine) | Shared compliance spine |
| C_ENF | Compliance monitoring & enforcement | Shared compliance spine |
| C_ELIG | Cross-module eligibility & inactivity gating | Shared compliance spine (cross-capability boundary) |
| C_VERIFY | Certificate verification & live status | Shared compliance spine |
| C_GOV | Compliance documents, signatures & data governance | Compliance data & governance |

### 6.6 `dm:` Debt-management (8 capabilities)

| ID | Capability | Domain |
|---|---|---|
| C_EST | Debt establishment & real-debt calculation | Debt lifecycle (line of business) |
| C_ENTRY | Case entry & approval in NIMS | Debt lifecycle (line of business) |
| C_RECOVER | Debt monitoring, categorization & recovery escalation | Debt lifecycle (line of business) |
| C_AGREE | Installment agreement management | Debt lifecycle (line of business) |
| C_WAIVER | Interest waiver & statutory discretion | Debt governance |
| C_COURT | Court action & enforcement | Debt lifecycle (line of business) |
| C_PAY | Payment receipting & case clearing | Debt lifecycle (line of business) |
| C_GOV | Debt data, screens, parameters & interest-rate governance | Debt governance |

### 6.7 `ra:` Refunds-appeals (7 capabilities)

| ID | Capability | Domain |
|---|---|---|
| C_REFUND | Refund of contributions adjudication | Refund/appeal line of business |
| C_UB | Undrawn Benefit adjudication | Refund/appeal line of business |
| C_APPEAL | Appeal lodgement, Tribunal hearing & escalation | Refund/appeal line of business |
| C_INTAKE | Digital intake, self-service forms & identity | Shared refund/appeal spine |
| C_CASE | Case management, routing, status & reporting | Shared refund/appeal spine |
| C_NOTIFY | Notification & correspondence generation | Shared refund/appeal spine |
| C_RECORDS | Records, document management, retention & forms register | Refund/appeal data & governance |

## 7. Personas Across the System (39)

| Namespace | ID | Persona | Role | External? |
|---|---|---|---|---|
| cc | employer | Employer | External · Contributor | Yes |
| cc | insured | Insured Contributor | External · Contributor | Yes |
| cc | beneficiary | Beneficiary / Pensioner | External · Benefit recipient | Yes |
| cc | nisofficer | NIS Officer | Internal · Front / Back office | No |
| cc | adjudicator | Statutory Adjudicator | Internal / Statutory · Claims & appeals | No |
| cc | auditor | Internal Auditor | Internal · Audit & fraud oversight | No |
| cc | sysadmin | System Administrator | Internal · Platform governance | No |
| cc | board | NIS Board & Executive | Internal · Governance | No |
| reg | employer | Employer | External · Registrant | Yes |
| reg | employee | Employed Person | External · Registrant | Yes |
| reg | selfemployed | Self-Employed Person | External · Registrant | Yes |
| reg | voluntary | Voluntary Contributor | External · Registrant (existing NIS holder) | Yes |
| reg | regofficer | Registration Officer / Inspector | Internal · Approval hierarchy | No |
| ben | claimant | Insured Person / Claimant | External · Claimant | Yes |
| ben | employer | Employer | External · Claim contributor | Yes |
| ben | selfemployed | Self-Employed Person | External · Claimant | Yes |
| ben | survivor | Survivor / Dependant | External · Claimant (death-triggered) | Yes |
| ben | pensioner | Pensioner / Nominee | External · Payee | Yes |
| ben | provider | Medical Practitioner / Care Provider | External · Evidence & institutional provider | Yes |
| ben | benefitsofficer | Benefits Officer / Medical Board / General Manager | Internal · Adjudication & approval hierarchy | No |
| con | employer | Employer / Business | External · Contribution remitter | Yes |
| con | selfemployed | Self-Employed Person | External · Contribution remitter | Yes |
| con | contribofficer | Contributions / Records & Payments Officer | Internal · Certification, reconciliation, posting & arrears | No |
| comp | applicant | Applicant (Employer / Self-Employed / Employed or Over-60 person) | External · Certificate & non-liability applicant | Yes |
| comp | verifier | Third-party verifier (Tender Board / counterparty) | External · Relies on a certificate | Yes |
| comp | complianceofficer | Compliance Officer / Inspector hierarchy | Internal · Investigation, adjudication, issuance & enforcement | No |
| dm | employer | Employer (debtor) | External · Contribution debtor | Yes |
| dm | selfemployed | Self-Employed Person (debtor) | External · Contribution debtor | Yes |
| dm | dmu | Debt Management Unit (Recovery Manager / Debt Analyst / Senior Debt Analyst) | Internal · Debt recovery operations | No |
| dm | compliance | Compliance Department / Inspector | Internal · Debt establishment & investigation | No |
| dm | authority | Approval authority (Finance Controller / Chairman NI Board / Subcommittee / Agreement Committee / General Manager) | Internal · Governance & approval hierarchy | No |
| dm | court | Court process participants (Legal Advisor / Clerk of Court / Magistrate / Bailiff / Police / Defaulter-Defendant) | External + Internal · Litigation & enforcement | Yes |
| dm | cashier | Cashier | Internal · Payment receipting | No |
| ra | applicant | Insured Person / Refund Applicant | External · Refund claimant | Yes |
| ra | employer | Employer (Principal / Secondary) | External · Refund payee (employer-share) | Yes |
| ra | ubclaimant | Undrawn Benefit Claimant (Next-of-kin / Personal Rep) | External · Claimant (death-triggered) | Yes |
| ra | appellant | Appellant / Representative | External · Appellant | Yes |
| ra | tribunal | Appeal Tribunal | External · Independent statutory adjudicator | Yes |
| ra | nisofficer | NIS Processing & Approval Hierarchy | Internal · Verification, approval & disbursement | No |

Note the persona-collapse precedent applied consistently across slices (registration's
`regofficer`, benefits' `benefitsofficer`, compliance's `complianceofficer`, debt-management's
`authority`, refunds-appeals' `nisofficer`): each internal statutory hierarchy is modelled as one
persona per slice with specific roles preserved as step actors / rule text, not lost to the fold --
this is why Section 5.3 treats the NIS Board/General Manager as one governance actor embodied across
five different personas rather than a sixth, forced merge.

## 8. Journeys Across the System (42)

| Namespace | ID | Persona | Journey |
|---|---|---|---|
| cc | J1 | Insured Contributor | Access my contribution record & statements online |
| cc | J2 | Employer | Register & remit via self-service |
| cc | J3 | NIS Officer | Administer records, payments & cases digitally |
| cc | J4 | Statutory Adjudicator | Determine claims & run the appeal cascade |
| cc | J5 | Internal Auditor | Oversee, monitor & detect anomalies |
| cc | J6 | NIS Board & Executive | Govern the Fund |
| cc | J7 | System Administrator | Configure & govern the shared platform |
| cc | J8 | Beneficiary / Pensioner | View entitlement, claim benefits & track status online |
| reg | J-ER | Employer | Register my business & get an Employer Number online |
| reg | J-EE | Employed Person | Register as an employed person & get my NIS number |
| reg | J-SE | Self-Employed Person | Register as self-employed (compliance-first) |
| reg | J-VC | Voluntary Contributor | Register as a Voluntary Contributor |
| reg | J-OFF | Registration Officer / Inspector | Review, approve & issue registration |
| ben | J-LTB | Insured Person / Claimant | Claim a Long-Term benefit (Old Age / Invalidity) |
| ben | J-SURV | Survivor / Dependant | Claim a death-triggered benefit (Survivors / Industrial Death / Funeral) |
| ben | J-STB | Insured Person / Claimant | Claim a Short-Term benefit (Sickness / Maternity / Care) |
| ben | J-IND | Insured Person / Claimant | Claim an Industrial benefit (Injury / Med Care / Disablement / Constant Attendance) |
| ben | J-CARICOM | Insured Person / Claimant | Claim under the CARICOM totalisation agreement (Disablement) |
| ben | J-PAY | Pensioner / Nominee | Receive & manage my benefit payment |
| ben | J-PROV | Medical Practitioner / Care Provider | Onboard as a provider & submit medical evidence |
| ben | J-OFF | Benefits Officer / Medical Board / General Manager | Adjudicate, approve & authorize benefit payment |
| con | J-EMP | Employer / Business | Submit & pay an employer contribution schedule (CS3) |
| con | J-SE | Self-Employed Person | Declare income & pay a self-employed contribution (C100F1A) |
| con | J-OFF | Contributions / Records & Payments Officer | Reconcile, post & pursue contributions |
| comp | J-CERT | Applicant | Apply for & receive a Compliance Certificate (Temporary / Standard / Trusted Traders) |
| comp | J-NL | Applicant | Apply for & receive a Non-Liability determination |
| comp | J-ADJ | Compliance Officer / Inspector hierarchy | Investigate, verify, approve/disapprove & issue |
| comp | J-ENF | Compliance Officer / Inspector hierarchy | Monitor & enforce compliance (notice -> prosecution) |
| comp | J-VERIFY | Third-party verifier | Verify a certificate's authenticity & current status |
| dm | J-EST | Compliance Department / Inspector | Establish & calculate the debt |
| dm | J-ENTRY-EMP | Employer (debtor) | Enter & approve an employer non/under-payment case |
| dm | J-ENTRY-SE | Self-Employed Person (debtor) | Enter & approve a self-employed non/under-payment case |
| dm | J-RECOVER | Debt Management Unit | Monitor, categorize & escalate recovery |
| dm | J-AGREE | Approval authority | Negotiate & record an installment agreement |
| dm | J-WAIVER | Approval authority | Decide an interest waiver |
| dm | J-COURT | Court process participants | Pursue court action & enforce judgment |
| dm | J-PAY | Cashier | Receipt payment & clear the case |
| ra | J-REFUND | Insured Person / Refund Applicant | Apply for a refund of contributions |
| ra | J-UB | Undrawn Benefit Claimant | Claim an Undrawn Benefit |
| ra | J-APPEAL | Appellant / Representative | Lodge & escalate an appeal against a GM decision |
| ra | J-TRIB | Appeal Tribunal | Conduct the Appeal Tribunal hearing & decide |
| ra | J-OFF | NIS Processing & Approval Hierarchy | Process, verify, approve, notify & disburse |

Touchpoint-level sequencing (initiator, channel, description, triggered process) for every journey --
135 touchpoints in total -- is rendered in the interactive map (`07_map.html`), namespaced the same
way as the personas/journeys above.

## 9. Systems Landscape (Merged Platform Registry -- 20 systems)

Every line-of-business slice declared its platform systems as reuse of the cross-cutting equivalent;
the Weaver merged by system **id**, so a merge asserts no false identity -- no system id means two
different things across slices (per `tobe_master.md` §Systems).

### 9.1 Shared platform systems (11, merged across capabilities)

| System | Type | Merged across |
|---|---|---|
| `core` | core | all 7 capabilities |
| `interop` | external | all 7 capabilities |
| `mdm` | core | all 7 capabilities |
| `notify` | core | all 7 capabilities |
| `rulesengine` | core | all 7 capabilities |
| `casemgmt` | core | all 7 capabilities |
| `authgw` | external | 6 capabilities |
| `portal` | channel | 6 capabilities |
| `officeapp` | channel | 6 capabilities |
| `payments` | core | 5 capabilities |
| `nims` | legacy | 4 capabilities |

### 9.2 Single-capability systems (9, kept distinct -- no merge, no invented identity)

| System | Type | Capability | Note |
|---|---|---|---|
| `analytics` | core | cross-cutting | Analytics, actuarial & fraud monitoring |
| `benefitslegacy` | legacy | benefits | Legacy Benefits Division system (Progress/4GL, `BN_*` tables) |
| `contriblegacy` | legacy | contributions | Its "NIMS" name was flagged by contributions itself as **inferred/unverified** -- deliberately **not** folded into `nims` |
| `legacy` | legacy | refunds-appeals | As-is system of record for refunds/appeals/UB |
| `esched` | legacy | contributions | Legacy Electronic Schedule Submission channel (aging stack) |
| `finance` | external | contributions | Finance / Sage ACCPAC GL (interface file unlocatable -- GAP-1) |
| `docregister` | core | compliance | Controlled document register & e-signature service |
| `verifyportal` | channel | compliance | Public certificate-verification portal |
| `dms` | core | refunds-appeals | Document management, retention & canonical forms register |

## 10. Data Entities & Mastering Strategy (67 entities)

The master graph carries 67 data entities: 65 capability-namespaced entities plus the **2 canonical**
entities described in Section 5 (folding 10 capability-local records). Every entity keeps `mode=to-be`
and its mastering system. Full per-entity descriptions are in each slice's own `07_brd.md` §8 and in
the interactive map; this section covers only what is cross-capability.

### 10.1 The two canonical entities

Already detailed in Section 5: `INSURED_PERSON` (master `mdm`, code = NIS number) and `EMPLOYER`
(master `mdm`, code = employer registration number).

### 10.2 Cross-capability boundary entities NOT merged (open, per CONFLICT-02)

The "contribution record" is read across capabilities but **mastered in four different systems**,
and no single slice owns it end-to-end (CONFLICT-02, Section 12.2):

| Capability | Node | Master system | Role |
|---|---|---|---|
| contributions | `con:con_account`, `con:con_payment`, `con:con_schedule` | `mdm` / `payments` / `core` | **Owns** the real contribution data (collection, posting, reconciliation) |
| cross-cutting | `cc:contribution` | `nims` | Phase-1 transactional master (legacy NIMS) |
| benefits | `ben:ben_contribution` | `mdm` | Read as wage-history basis (cross-capability boundary) for eligibility/calc |
| refunds-appeals | `ra:ra_contribution` | `interop` | Read as contribution / wage-schedule reference for refund date-reconciliation |

Every reference resolves to a real local node (no dangling edge / coverage gap); the four simply
point at different master systems for the same real-world entity. **This is logged, not resolved**
(Section 12.2).

### 10.3 Form-code reconciliation (resolved, documentation-level)

`C100F1A CS R0` is confirmed as **one canonical form** used in two capabilities: registration
(self-employed registration boundary, edges E-28/E-29, gap G-7) and contributions (self-employed
monthly contribution declaration, GAP-5). Both slices carried it and flagged it for the Weaver
without merging; confirmed here as a single official form -- it is a referenced form, not a
standalone node in either graph.

## 11. Business Rules Footprint

The master graph carries **296 typed business-rule entries** across the 71 processes (including
rules nested at the process-step level), of which **76 are individually flagged
`cert: "NEEDS SME CERTIFICATION"`** (high-stakes, inferred, or contradicted as-is rules the Auditor
tiered `review`, carried forward unresolved rather than guessed).

| Namespace | Capability slice | Rule entries | Cert-flagged (NEEDS SME CERTIFICATION) |
|---|---|---|---|
| cc | cross-cutting | 37 | 0 |
| reg | registration | 30 | 0 |
| ben | benefits | 54 | 28 |
| con | contributions | 31 | 8 |
| comp | compliance | 39 | 12 |
| dm | debt-management | 61 | 17 |
| ra | refunds-appeals | 44 | 11 |
| **Total** | | **296** | **76** |

No SME-certification flag was cleared, added, or altered by the Weaver or by this projection --
every flag reads through unchanged from each slice's own `06_tobe.json`.

## 12. Cross-Capability Resolutions & Conflicts

This is the section unique to the global run: everything the Weaver found that spans more than one
capability slice, and how each was disposed at the Global Reconciliation Gate (`conflicts.md`,
`GATE: APPROVED 2026-07-09`). Per the Weaver's own rule, **conflicts are surfaced, never merged** --
resolving one in a way that changes a rule routes back to the owning capability's Arbiter as
`defer`, it is never edited into the master graph directly.

### 12.1 CONFLICT-01 -- Insurable-earnings ceiling: 4-way value dispute (CRITICAL, financial materiality) -- RESOLVED (decision recorded, re-confirmation follow-up open)

The insurable-earnings ceiling (the cap on earnings against which contributions are computed, and on
which many benefit calculations depend) appeared with **four different values** across three
capabilities:

| # | Value | Source | Capability | Reading |
|---|---|---|---|---|
| A | GYD 280,000/mo · 64,615/wk, eff. 01-JAN-2020 | `LIST_OF_CONTRIBUTION_VALUES.TXT` (D3) | contributions `BR-7` | In-corpus, certified as-is, continuously effective since 2020 |
| B | GYD 220,000/mo ("subject to change") | D4 Benefits Payable Booklet | benefits `C-1` | Contributions' own 2017 ceiling row (stale) |
| C | GYD 220,000/mo · 50,769/wk | Internal "Confirmed" register `EXP-49` | contributions (intent) | Same stale 2017 figure as B |
| D | GYD 256,800/mo · 59,262/wk | NIS public FAQ `SIG-01` | contributions (signal) / debt-management `BR-16` | The pre-2020 value, per debt-management, raised to 280,000 in 2020 |

Debt-management independently corroborated side A: `debt-management.BR-16` states the ceiling
"effective 1 Jan 2020: monthly 256,800 -> 280,000; weekly 59,262 -> 64,615," placing D as superseded
and A as current.

**HUMAN DECISION (2026-07-09): Option A adopted -- "go with latest."** GYD 280,000/month, GYD
64,615/week, effective 01-JAN-2020, is now the canonical operative insurable-earnings ceiling --
the only value in-corpus, verified, dated, continuously effective, and independently corroborated by
a second capability. GYD 220,000 (B/C) and GYD 256,800 (D) are both superseded historical values
(2017 and pre-2020 respectively), not live alternatives.

**Outstanding follow-up -- not yet executed.** Adopting a value changes a rule in `benefits.C-1` and
confirms it in `contributions`/`debt-management.BR-16`; per the routing rule, **`benefits.C-1` and
`debt-management.BR-16` should re-enter their respective Arbiters as `defer -> SME confirmation`** of
the GYD 280,000 value before those two capabilities' graphs are treated as fully final. This has
**not been done automatically** and is tracked here as a follow-up action -- it is not silently
applied to `benefits/06_tobe.json` or `debt-management/06_tobe.json`, both of which still hold their
own value/uncertainty exactly as their own Arbiter left it (`benefits.C-1` still UNRESOLVED in
`ben_parameter`; `debt-management.BR-16` still holding the 256,800->280,000 transition note).
**Owner: Product lead + SME (statutory).**

### 12.2 CONFLICT-02 -- Contribution-record mastering / ownership divergence (MEDIUM) -- LOGGED, STILL OPEN

As detailed in Section 10.2, the contribution record is mastered in four different systems across
contributions (`mdm`/`payments`/`core`, the owning capability), cross-cutting (`nims`, Phase-1
legacy master), benefits (`mdm`, read as wage-history basis) and refunds-appeals (`interop`, read as
a wage-schedule reference). This is a same-entity/different-master conflict, surfaced rather than
merged (merging would assert a mastering decision the Weaver is not authorized to make).

**PROPOSED resolution (not applied):** designate contributions as the owning capability and name one
system of record for the contribution ledger (candidate: `mdm` for the canonical account summary,
transactional detail in Phase-1 `nims` -> target `core` per the cross-cutting S-11/S-12 coexistence
decision), then convert the benefits / refunds-appeals / cross-cutting references into explicit
read-links to it.

**HUMAN DECISION (2026-07-09): logged, not resolved now.** Kept open as a known gap in the master
graph -- each capability's reference stays exactly as built (no dangling edges, just four masters for
one real-world entity). Revisit with the architect when data-architecture work on the ledger's system
of record is actually scheduled, rather than forcing a mastering decision today. **Owner: Architect.**

### 12.3 Undrawn Benefit -- benefits.B-26 -> refunds-appeals (RESOLVED, gap closed)

`benefits.B-26` was a `defer -- needs source` placeholder ("not built") on `ben:P_PAY`, the Undrawn
Benefit voucher re-issue to a nominee. `refunds-appeals` independently built the full content under
official form code **B700F1 UB R0 / F-1** (`ra:ra_ub_claim`, `ra:P_UB_CLAIM`, rules BR-13..BR-18) and
explicitly flagged the cross-link. The Weaver added an explicit **read edge**
`ben:P_PAY -> ra:ra_ub_claim` (LINK ONLY -- Undrawn Benefit logic remains mastered in refunds-appeals;
no new logic invented). This closes a gap benefits could not close on its own. `B-26` stays recorded
in the benefits `deferred` block for provenance (Section 13.1).

*Intra-capability note (untouched by the Weaver):* within refunds-appeals, the UB spousal-threshold
exception (`INT-6`/`BR-15`) remains an open `defer -- needs SME` item -- see Section 13.5.

### 12.4 Canonical entity merges (RESOLVED, no human decision needed)

`INSURED_PERSON` and `EMPLOYER` (Section 5) were legitimate merges by official code, not conflicts --
recorded for sign-off at the gate, and approved. `C100F1A CS R0` (Section 10.3) is confirmed as one
canonical form across two capabilities, also without dispute.

### 12.5 Form-duplication items -- status, not merged

- **`NOTICE_OF_DISALLOWANCE_VC.pdf` (F-7)** -- already dropped from refunds-appeals and re-tagged to
  registration at the registry level; not built into any graph; content awaits OCR once re-homed. No
  conflict; status confirmed.
- **`Refund form.pdf` (F-8)** -- duplication across refunds-appeals / cross-cutting / benefits is
  **UNRESOLVED (`defer -- needs source`)**: 5 filename matches, differing timestamps, sameness **not
  confirmable**. The Weaver does not assert identity. Open source gap, not a conflict to decide --
  routes to Librarian/Excavator for source retrieval + OCR, then re-tag.

### 12.6 NIS Board / General Manager -- canonical governance actor (documentation-level, not merged)

See Section 5.3 -- recorded for architect/product confirmation, no graph mutation.

### 12.7 `dm:dm_debtor` -- compound debtor reference (kept distinct)

See Section 5.3 -- recorded for the gate rather than mutated.

## 13. Open Items Roll-Up -- Every Capability's Own Still-Open Items

These are **not** cross-capability conflicts (Section 12) -- they are intra-capability open items,
out of scope for the Weaver, and stay open **exactly as each slice left them.** They are rolled up
here so the global view does not hide capability-level open items. Full context for each is in the
originating slice's own `05_decision_log.md`/`06_tobe.json`/`07_brd.md`.

**cross-cutting** and **registration** carry **no open/deferred items** at the graph level (no
`deferred` block in either `06_tobe.json`) -- both slices' certified rules and structure were fully
built with no item left open.

### 13.1 benefits (13 open/dropped items in the `deferred` block)

| ID | Item | Disposition |
|---|---|---|
| BR-14 / C-3 | Survivors' Widower minimum age (D4 ">45" vs D2 ">55") | defer -- needs SME |
| C-1 | Insurable-earnings ceiling -- see Section 12.1 | defer -- needs SME (follow-up tracked) |
| C-2 / BR-3 floor | OAP rate floor ("50% of Public Service Minimum Wage", subject to change) | defer -- needs SME |
| B-26 | Undrawn Benefit -- see Section 12.3 (closed via Weaver link) | defer -- needs source (closed by link) |
| F-4 | SB6 / SB6A1 Medical Certificate field body | defer -- needs source |
| BR-41 / P-11 | Regrouped/batch short-term claim processing | defer -- needs source |
| GAP-01..GAP-18 | 18 gap-ledger rows (14 CARICOM forms, form bodies, rate/code tables, etc.) | defer -- needs source |
| GAP-19 / BR-55 | D6 benefit-code abbreviation cross-check table | drop (redundant) |
| BM-03 | Digital/biometric life-certificate renewal | drop -- ignored for now |
| BM-04 | "Notify once" death-triggered multi-benefit initiation | drop -- ignored for now |
| BM-10 | Publish NIS-side turnaround targets | drop -- ignored for now |
| BM-12 | Reuse civil-registration data (avoid repeat document submission) | drop -- ignored for now |

### 13.2 contributions (open items include a HIGH-STAKES rate model gap)

| ID | Item | Disposition |
|---|---|---|
| BR-4 | Late-payment interest/penalty MODEL (flat 1.63% vs. "1% above Bank of Guyana overdraft rate") | defer -- needs SME (no rate/model built) |
| GAP-7 | CS3 box-8 "Amount Payable" roll-up formula (not stated on the form) | defer -- needs SME |
| GAP-1 | Sage Accpac GL-interface CSV sample file -- unlocatable | defer -- needs source |
| GAP-2-D7 | CS3 electronic-submission file field-level data dictionary -- inferred layout | defer -- needs source |
| GAP-2-D6 | Bank lodgement file field boundaries -- inferred layout | defer -- needs source (travels with DE-16 to Benefits) |
| GAP-6 | R-1/R-2 statutory clause text not cross-verified to statute | defer -- needs source |
| A-5 | Bank (lodgement recipient) | drop -- capability-boundary (re-tags to Benefits) |
| DE-15 | (contribution-mastering item -- see Section 12.2, CONFLICT-02) | logged, open |

### 13.3 compliance (6 open items, incl. a signatory dispute)

| ID | Item | Disposition |
|---|---|---|
| C-1 | Disapproval-letter signatory (D3 p.11 "Head Office Manager/Area Manager/Office Manager") | defer -- needs SME |
| C-2 | Application-form revision metadata (C100F72/C100F72A: R0/Oct-2019 vs R1 vs R1/Oct-2020) | defer -- needs SME |
| G-7 / D12 | `Student.docx` mislabeled among the 14 non-liability templates | defer -- needs SME |
| P-2 / G-5 | Non-Liability Determination & Letter Issuance SOP (no procedure in the corpus) | defer -- needs source |
| G-1..G-4 | D4-D7 unreadable scanned PDFs (Disapproval & Temporary-Certificate specimens) | defer -- needs source |
| GAP-debt | Disapproval grounds (a)/(f) + D1 Board-agreement reference the debt-management capability | carry -- informational (to Weaver) |

### 13.4 debt-management (9 open items, incl. a HIGH-STAKES interest rate)

| ID | Item | Disposition |
|---|---|---|
| BR-9 / GAP-4 | Statutory interest RATE value (commercial-bank overdraft / prescribed; Bank-of-Guyana) | defer -- needs SME (HIGH-STAKES) |
| DE-15 / C-2 / GAP-16 | SE screen-36 code -- `IP_1036` (D1) vs `EQ_1036` (D4) | defer -- needs SME |
| C-3 / BR-6 | Interest-freeze duration -- as-is "frozen indefinitely" vs. intent tension | carry BR-6 as-is; intent surfaced as tension |
| GAP-1 | Embedded NIMS screenshots ("Appendix N") in D2/D3/D4 not extracted | defer -- needs source |
| GAP-15 / SCOPE-1 | OneDrive file "arrears & demand notice.docx" (personal OneDrive, outside SharePoint) | defer -- needs source (human declined a re-run now) |
| GAP-17 | Unconfirmed "amnesty on contribution interest" snippet in D1 (search snippet only) | defer -- needs source |
| GAP-3 | D1 deck slide numbers not returned (locators cite heading text) | carry (heading-text locators sufficient) |
| GAP-13 | No official form codes for Demand/Reminder/Final Demand/Promissory Note/Plaint/Summons | carry (code: -- kept, not invented) |
| EN-16 | Debtor-facing self-service portal (via unified Keycloak identity) | drop -- no stakeholder ask |

*Note:* `debt-management.BR-16` (the ceiling transition record) is also part of the CONFLICT-01
follow-up (Section 12.1) -- listed there, not duplicated here.

### 13.5 refunds-appeals (12 open items, incl. a fatal-error-risk gap)

| ID | Item | Disposition |
|---|---|---|
| G-A | Legislated elderly-new-entrant refund (5th refund basis) NOT operationalised | defer -- needs SME AND defer -- needs source |
| F-7 | Notice of Disallowance (Voluntary Contributor) -- see Section 12.5 | drop + re-tag to registration |
| F-4 | C-19(B) Over/Under/Non-Payment Form | defer -- needs source |
| E-2 | `P-1 --requiresForm--> F-4` | defer -- needs source (inherits F-4) |
| E-3 | `A-5 --completes--> F-4` | defer -- needs source (inherits F-4) |
| F-8 | Refund form (generic, unconfirmed) -- see Section 12.5 | defer -- needs source |
| INT-6 | Spousal exception to the $750,000 letter-of-administration threshold (Undrawn Benefit) | defer -- needs SME |
| C-2 | CR-66 field count 9 (D3/F-3/BR-6) vs 15 (cross-cutting FRM-45); code `C100F66CR R0` | defer -- needs source, then Weaver |
| G-D7 | `Report on decision of Appeal Tribunal.pdf` unreadable (scanned, no text layer) | defer -- needs source |
| G-D8 | `Template of statement for missing or underpaid contributions.pdf` unreadable | defer -- needs source |
| G-CR66 | Standalone CR-66 (`C100F66CR R0`) form/template not located | defer -- needs source |
| G-C19B | C-19(B) over/under/non-payment form specimen not located | defer -- needs source |

**G-A is the item flagged by refunds-appeals as carrying fatal-error risk** (a legislated refund
basis not operationalised anywhere in the built graph) -- it is preserved here unresolved, exactly as
the refunds-appeals slice left it; this global roll-up does not soften or bury it.

## 14. Architect Gate Status (all 7 slices) and Global Reconciliation Gate

| Slice | Structure proposal gate | Notes |
|---|---|---|
| cross-cutting | APPROVED 2026-07-09 | Re-approved after COR-1 amendment (journey-scoped data edges) |
| registration | APPROVED 2026-07-09 | Re-approved after REG-COR-1 amendment (journey-scoped data edges, incl. P_REG_APPROVE dual-entity judgment call) |
| benefits | APPROVED 2026-07-09 | S-0 through S-8 all disposed A -- approve, unchanged |
| contributions | APPROVED 2026-07-09 | S-0 through S-8 all disposed as proposed |
| compliance | APPROVED 2026-07-09 | S-0 through S-8 all disposed as proposed |
| debt-management | APPROVED 2026-07-09 | Sections A-E all disposed as proposed |
| refunds-appeals | APPROVED 2026-07-09 | S-0 through S-8 all disposed as proposed |

The Weaver verified every one of these gate markers before weaving (`tobe_master.md` lines 3-6).
**Global Reconciliation Gate:** `outputs/_global/conflicts.md` carries `GATE: APPROVED (2026-07-09)`
-- both CONFLICT-01 and CONFLICT-02 have recorded human decisions (Section 12), and the canonical
entity registry (Section 5) is approved as-is. This is the precondition that cleared this Projector
run.

## 15. Traceability & Provenance

Every node in `tobe_master.json` retains its original `prov` block(s) from its contributing
capability's `06_tobe.json` (a decision-log id in that capability's `05_decision_log.md` plus a
source `{file, locator}`). The two canonical entities and the Undrawn Benefit link additionally carry
a Weaver-added `prov` entry citing `tobe_master.md` and the merge/link rationale (reproduced in full
in Sections 5 and 12.3). Full per-node provenance for every persona, journey, touchpoint, capability,
process, system and data entity across all 61 capabilities is present in `tobe_master.json` and
rendered in the interactive map (`07_map.html`); per-capability provenance appendices already exist
in each slice's own `outputs/<capability>/07_brd.md` §13 (or equivalent) and are not reproduced here
to avoid duplicating ~300 provenance rows across two documents.

## GATE -- AWAITING HUMAN REVIEW

This BRD and `outputs/_global/07_map.html` were generated mechanically from
`outputs/_global/tobe_master.json` / `tobe_master.md` (Weaver output, woven from all 7
architect-approved `06_tobe.json` slices) and `outputs/_global/conflicts.md` (Global Reconciliation
Gate, `GATE: APPROVED 2026-07-09`). The map was validated via
`tools/requirements-structure-map/scripts/build.py` -- **0 errors, 0 warnings**, 39 personas / 42
journeys / 135 touchpoints / 61 capabilities / 71 processes, matching the Weaver's own recorded
validation run. Per standing scope, `07_backlog.md` and `07_prds/` were **not** generated for this
run.

Please review specifically for:

1. **CONFLICT-01 (ceiling) reads as resolved-with-a-follow-up, not silently applied** (§12.1) --
   confirm the GYD 280,000/mo · 64,615/wk (eff. 01-JAN-2020) decision is clear, and that the
   outstanding `benefits.C-1` / `debt-management.BR-16` Arbiter re-confirmation is visibly flagged as
   **not yet executed**, not as done.
2. **CONFLICT-02 (contribution mastering) reads as logged and still open**, not resolved (§12.2,
   §10.2) -- confirm the four-master divergence is presented as an open architecture question, not a
   settled mastering decision.
3. **The Undrawn Benefit cross-link reads as a resolved, closed gap** (§12.3) -- confirm the
   `ben:P_PAY -> ra:ra_ub_claim` link-only relationship is clear (logic mastered in refunds-appeals),
   while the intra-capability `INT-6` spousal exception in refunds-appeals still reads as open (§13.5).
4. **Every capability's own still-open intra-capability items are visible, not buried**, by the
   global roll-up (§13) -- spot-check benefits' widower age (BR-14/C-3), compliance's signatory
   dispute (C-1), debt-management's signatory/interest-rate disputes (BR-9, DE-15/C-2), and
   refunds-appeals' G-A fatal-error-risk gap and C-2 field-count dispute.
5. **The canonical entity registry (§5)** -- confirm `INSURED_PERSON` / `EMPLOYER` merges, the NIS
   Board/General Manager documentation-level treatment, and the `dm_debtor` compound-reference
   treatment all read as intended.
6. **Portfolio/persona/journey/systems/data-entity roll-ups (§4, §6-§11)** accurately reflect
   `tobe_master.json` and `tobe_master.md` at the stated altitude, with no content invented beyond
   the graph.
7. That no prior/manual BRD or Blue Prints document was consulted anywhere in this projection, and
   that every editorial note is clearly marked as Projector commentary, not graph text.

Approve to close out this discovery-to-target-state pipeline run, or return with corrections -- any
correction to graph *content* routes back through the owning capability's decision log and a scoped
Excavator/Arbiter re-run (or, for the two open cross-capability conflicts, back through the Global
Reconciliation Gate), never a hand-edit here.
