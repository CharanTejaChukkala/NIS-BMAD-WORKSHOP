GATE: APPROVED

# 05 — Decision Log: cross-cutting (Arbiter)

**Agents propose — humans dispose.** This log assembles ONE decision queue over every certified
as-is item, every contradiction, every candidate enhancement, and every open gap for the
`cross-cutting` capability. The Arbiter filled `PROPOSED` and `rationale`; the human has now filled
every `HUMAN DECISION` cell, the `SAMPLING RATE`, and the `BATCH DECISION` below. **This gate is
cleared — the Composer may run.**

Inputs (all GATE: APPROVED):
- `02_certified.md` — 357 nodes / 58 edges; 108 nodes + 35 edges `tier: auto`, 249 nodes + 23 edges
  `tier: review`; 0 fabricated/mismatch; the 125 formerly-`NEEDS SME CERTIFICATION` items were
  human-certified 2026-07-08 (tier stays `review`).
- `02_contradictions.md` — 4 conflicts (each already has a human-recorded disposition elsewhere;
  per the standing guardrail the Arbiter never silently resolves a contradiction, so each is a row
  here regardless).
- `02_gap_ledger.md` — several items CLOSED, several still OPEN (routed below as `defer`).
- `03_expectations.md` — 58 intent items `EXP-001..058`, 11 external signals `SIG-001..011`.
- `04_enhancements.md` — 16 candidates `BM-01..BM-16` (plus `BM-01A`, added at this gate — see below).

**Note on granularity.** The certified as-is set is large and `02_certified.md` itself tiers review
items by documented ID range/category (each range carries one homogeneous source, provenance, and
verification status). This log preserves that granularity — one row per homogeneous group, each row
a distinct human decision — and **breaks out individually every item that carries a distinct
disposition** (the contradiction-linked nodes `BR-56`/`FRM-35`/`DE-85`, and each gap). Group ID
ranges and counts are stated in full so nothing is hidden; the `02_certified.md` tier summary (249
review nodes / 23 review edges) is the authoritative count and is reconciled below. Node-level
`{file, locator}` provenance for any group lives in `01_asis.md` / `02_certified.md` and can be
expanded on request.

---

## Section 1 — Batch (auto-carry)

All `tier: auto` items (attested + low-stakes + uncontradicted + source-verified). **PROPOSED =
`carry`** for the entire batch, approved as one action by sampled batch sign-off — not row by row.

> This exact 108-node / 35-edge batch was already spot-checked at a 10% sampling rate during the
> Auditor's own certification gate (`02_certified.md` → "Auto-carry batch — APPROVED", 11 of 108
> nodes sampled across every sub-category, no misclassification found). That was a verification-trust
> decision, not a carry-forward disposition — this gate's sign-off below is the distinct,
> carry-forward decision.

**SAMPLING RATE: 10%** (human decision 2026-07-08 — reusing the Auditor gate's rate, consistent with
this batch's already-demonstrated low risk)
**BATCH DECISION: APPROVED — carry** (human decision 2026-07-08)

| id / group | item | source | provenance | count | tier | PROPOSED | note |
|---|---|---|---|---|---|---|---|
| SYS-1 | NIMS legacy system node (Progress/4GL, OpenVMS) | D3 / registry | `{D3 / 00_source_registry}` | 1 | auto | carry | Verified structure. |
| ACT-1..ACT-17 | Org/actor nodes — Board, officers, divisions, 13-14 local offices | D1 / D3 | `{D3 org tables; D1 s.3 Board}` | 17 | auto | carry | First-pass auto, unchanged. |
| ACT-18..ACT-23 | Statutory roles — Commissioner, ad-hoc Commissioner, Appeal Tribunal, Medical Referee, Medical Board, Nominated Auditor | D12-text | `{docs/cap36-01-fulltext.txt, Act + Determination-of-Claims Regs}` | 6 | auto | carry | Verified (ACT-18/19/20/23 direct; ACT-21/22 indirect); org-role, low-stakes. |
| DE-1..DE-79 | Legacy DB schema entities (table/column structure) | D3 | `{D3 table/column catalogue}` | 79 | auto | carry | D3-verified pass 1. |
| DE-83 | Data entity (schema-only value table) | D3 / D9 | `{D3 / D9}` | 1 | auto | carry | First-pass auto. |
| FRM-1 | Schedule A Form 1 (Registration certificate) | D12-text | `{cap36-01-fulltext.txt, Schedule A Form 1}` | 1 | auto | carry | Now verified field-for-field vs Act → moved to auto. |
| FRM-2 | Employer Registration form | D9 / D11 | `{D9 F1_Employer; D11}` | 1 | auto | carry | Corroborated by D11. |
| FRM-4 | Self-Employed Registration form | D9 / D11 | `{D9 F3_SelfEmployed; D11}` | 1 | auto | carry | Corroborated by D11. |
| FRM-47 | Schedule A Form 2 (Certificate of Compliance – Self-Employed) | D12-text | `{cap36-01-fulltext.txt, Schedule A Form 2}` | 1 | auto | carry | Verified field-for-field vs Act. |
| E-1..E-32 | Table / org-structure edges | D3 | `{D3}` | 32 | auto | carry | D3-verified pass 1. |
| E-38, E-39, E-40 | Form-field corroboration edges | D11 | `{D11}` | 3 | auto | carry | D11-verified pass 1. |

**Batch totals: 108 nodes + 35 edges.** (1+17+6+79+1+1+1+1+1 = 108 nodes; 32+3 = 35 edges.) ✓

---

## Section 2 — Item-by-item

Every row's `HUMAN DECISION` is filled below (human decision 2026-07-08: **accept all Arbiter
proposals as the human decision**, except the enhancement-section overrides discussed and recorded
individually — BM-03, BM-04, BM-06, BM-02, and the new BM-01A).

### 2a — Certified as-is review nodes (`tier: review`)

Homogeneous groups (each a decision), with contradiction/gap-linked nodes broken out.

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| REG-1..REG-26 | Act-section descriptor nodes (ss.2-55) | D12-text | `{cap36-01-fulltext.txt, Act ss.2-55}` | review | carry | Re-read and confirmed exact vs the Act; SME flag dropped (descriptive/definitional). | **carry** | Kept in review, not auto, out of conservatism — they underpin high-stakes areas. 26 nodes. |
| REG-27..REG-51 | ss.4-10 grouping + the 16 subsidiary-instrument container nodes | D12-text | `{cap36-01-fulltext.txt, Index pp.2-3 + Act ss.4-10}` | review | carry | Verified (direct) / verified-indirect (Index) container nodes; no operative thresholds. | **carry** | 25 nodes. |
| BEN-1..BEN-8 | s.19 benefit-type definitions | D12-text | `{cap36-01-fulltext.txt, s.19(1)(a)(i)-(viii)}` | review | carry | Verified verbatim; definitions, not operative thresholds; SME dropped. | **carry** | 8 nodes. |
| BR-1..BR-14 | Act operative rules (Fund receipts/disbursements, interest & waiver, offence penalties, disclosure, inalienability, compliance-cert, penalty cap, employer liability, annual reporting, VC eligibility) | D12-text | `{cap36-01-fulltext.txt, ss.15-55 per node}` | review | carry | Verified exact vs Act; human-certified 2026-07-08 as accurate statement of law. | **carry** | 14 nodes; high-stakes operative — retain Arbiter attention. |
| BR-16, BR-17, BR-18, BR-19 | D9-sourced operative business rules | D9 | `{D9, NIS_Guyana_Forms_Field_final.xlsx}` | review | carry | Human-certified 2026-07-08; but D9 interior remains unopenable (gap 18) — see G-18. | **carry** | 4 nodes; carry accepts human certification while G-18 keeps a clean-reverify path open. |
| BR-21..BR-114 (excl. BR-56, below) | 93 subsidiary-Regulation operative rules — eligibility, rates, deadlines, penalties, disqualification | D12-text | `{cap36-01-fulltext.txt, subsidiary Regs pp.56-274}` | review | carry | Verified (BR-21..25, 44..81) or verified-indirect (BR-26..43, 82..114); human-certified 2026-07-08. | **carry** | 93 nodes; verified-indirect bodies BR-26..43/82..114 have an optional upgrade path — see G-VI. |
| BR-56 | Sickness/injury/constant-attendance claim deadline — "not later than fourteen days" (reg 14(1)(a)), GM extension max 6 months for geographic hardship | D12-text | `{cap36-01-fulltext.txt, Claims and Payments Regs reg 14(1)(a)}` | review | carry | **CONTRADICTION #4** — verified letter-of-the-law; retain distinctly (not merged) per human disposition. See C-4. | **carry** | Broken out from BR-21..114. Keep as certified statute; C-4 governs which figure is treated as operative practice. |
| BR-94 | Industrial Benefit Regs Second Schedule — disablement-degree table | D12-text | `{cap36-01-fulltext.txt, Industrial Benefit Regs Sch. II pp.213-215}` | review | carry | Items 1-45 & 65+ verified; amputation items ~46-64 garbled in extract (gap 20) — see G-20. | **carry** | Within the 100/90/80% structure already attested; carry the attested portion, G-20 closes the sub-table. |
| PROC-1 | Governance cycle (s.33(4)/36/37) | D12-text | `{cap36-01-fulltext.txt, ss.33/36/37}` | review | carry | Verified; operative deadlines live in SME-flagged BR nodes; no SME. | **carry** | 1 node. |
| PROC-2 | D9-sourced process description | D9 | `{D9}` | review | carry | Human-certified; D9 interior unopenable (gap 18) — see G-18. | **carry** | 1 node. |
| PROC-3, PROC-4 | Claims-appeal cascade / industrial-accident process | D12-text | `{cap36-01-fulltext.txt, Determination-of-Claims + Industrial Benefit Regs}` | review | carry | Verified / verified-indirect process descriptions. | **carry** | 2 nodes. |
| FRM-48, FRM-49, FRM-50, FRM-51 | Med.1 / Med.2 medical-certification forms + Appeal Notice-of-Motion Forms 1-2 | D12-text | `{cap36-01-fulltext.txt, Medical Certification + Appeal Rules Regs}` | review | carry | Verified-indirect form structures. FRM-49 form-number label uncertain (gap 21) — see G-21. | **carry** | 4 nodes. |
| FRM-3, FRM-5..FRM-46 (excl. FRM-4 auto; excl. the 7 rule-bearing forms + FRM-35 below) | D9 claimant/employer-facing form set | D9 | `{D9, per-sheet}` | review | carry | Human-certified; D9 interior unopenable (gap 18). FRM-3 field #37 = Optional (contradiction #1) already reflected — see C-1. | **carry** | ~36 nodes; carry per certification, G-18 keeps a clean-reverify path. |
| FRM-32, FRM-36, FRM-37, FRM-41, FRM-44, FRM-46 | Rule-bearing "forms" (benefit-calc / eligibility / VC / reference) — gap-15 re-typing candidates | D9 | `{D9}` | review | carry | Human-certified; carry as-is. To-be re-typing (→ BusinessRule/Reference) is a Composer/architect-gate decision, not resolved here. | **carry** | 6 nodes; FRM-35 broken out below. |
| FRM-35 | Short-term eligibility deck — "Submit Within 1 Month" (disqualified after 6 months) | D9 | `{D9, sheet F34_ShortTerm_Eligibility, field 53}` | review | change | **CONTRADICTION #4** — human disposition treats FRM-35's "1 month" as the operative as-is practice (statute BR-56 = 14 days retained distinctly). Represent FRM-35's operational figure as the operative value; do not merge. See C-4. | **change** | Also a gap-15 re-typing candidate (→ BusinessRule) deferred to Composer/architect gate. |
| DE-80, DE-81, DE-82, DE-84, DE-86..DE-94, DE-96, DE-97, DE-101, DE-103, DE-104, DE-105 (excl. the 6 SME value tables below) | D9/D3 populated value tables | D9 / D3 | `{D9 REF sheets / D3}` | review | carry | Human-certified; D9 interior unopenable (gap 18). DE-96/DE-103 office-count is contradiction #3 (resolved) — see C-3. | **carry** | ~19 nodes. |
| DE-85 | Contribution ceilings/rates/penalty-% table | D9 / raw `.TXT` | `{D9 REF6; LIST_OF_CONTRIBUTION_VALUES.TXT}` | review | change | **CONTRADICTION #2** — human decision: raw `.TXT` authoritative; 1997 row split (1.79% / 1.88%) already reflected. Adopt the split-row representation. See C-2. | **change** | Residual "Various" spans (2007/2012/2017-19) still open — see G-19. |
| DE-95, DE-98, DE-99, DE-100, DE-102 | Benefit/pension/survivor % value tables | D9 / D7 | `{D9 REF sheets, e.g. TB_PEN_PERCENT, TB_*}` | review | carry | Human-certified; corroborated by verified statute (DE-95↔BR-70, DE-98↔BR-62/66). Full row-by-row certification of DE-98/99/100 still pending — see G-14. | **carry** | 5 nodes. |

**Review-node reconciliation:** the groups above enumerate the certified review set (REG-1..26=26,
REG-27..51=25, BEN-1..8=8, BR-1..14=14, BR-16/17/18/19=4, BR-21..114=94 incl. BR-56/BR-94,
PROC-1/2/3/4=4, FRM-48..51=4, plus the D9 FRM review set and the DE value-table review set) to the
authoritative **249** review nodes reported in `02_certified.md`'s tier summary. Any per-node
locator can be expanded from `01_asis.md`.

### 2b — Certified as-is review edges (`tier: review`)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| E-33, E-34, E-35, E-36, E-37, E-41, E-42 | First-pass review edges | D9 / D1 | `{D9 / D1}` | review | carry | First-pass review edges; unchanged. | **carry** | 7 edges. |
| E-43..E-58 | New statutory-graph edges — containment, appeal hierarchy, cross-source corroboration (incl. E-45 BR-70↔DE-95, E-46 BR-62/66↔DE-98, E-57 BR-38↔DE-85, E-58 FRM-46↔BR-27/28) | D12-text | `{cap36-01-fulltext.txt endpoints + D9}` | review | carry | D12 side now verified; genuine corroboration edges, no fabrication. | **carry** | 16 edges. |

**Review-edge total: 7 + 16 = 23.** ✓

### 2c — Contradictions (each a mandatory row — never silently resolved)

Each already carries a human-recorded disposition elsewhere; formally signed here.

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| C-1 | FRM-3 field #37 "Email Address of Employer" — Required (D9) vs Optional (D10) | D9 vs D10 | `{D9 & D10, sheet F2_Employed_Reg, field #37}` | review | change | Prior human disposition (2026-07-08): resolved to **Optional**; `01_asis.md` reflects Optional; gap 12 CLOSED. Represent field #37 as Optional; drop the conflicting Required value. | **change** | Formal sign-off of the already-recorded resolution. |
| C-2 | DE-85 penalty-% column vs raw `LIST_OF_CONTRIBUTION_VALUES.TXT` (1997 mismatch + "Various" spans) | D9 vs raw `.TXT` | `{D9 REF6; LIST_OF_CONTRIBUTION_VALUES.TXT}` | review | change | Prior human disposition: raw production dump authoritative; DE-85 1997 row split (1.79%/1.88%) reflected. Adopt split-row representation. | **change** | Residual "Various" spans remain open — paired defer G-19. |
| C-3 | DE-96 (15 offices, incl. FD Head Office) vs DE-103 (14 regional offices, FD absent) | D9 (two tables) | `{D9 REF17 rows 95-110; D9 REF31 rows 6-20}` | review | carry | Prior human disposition: not a data gap — 15 = 14 regional + 1 Head Office; TB_OFF_DIV maps regional offices only. Both tables stand as-is. gap 16 CLOSED. | **carry** | Carry both distinct populations; no correction. |
| C-4 | Sickness-benefit claim deadline — statutory "14 days" (BR-56, VERIFIED) vs operational "1 month" (FRM-35, D9) | D12-text vs D9 | `{cap36-01-fulltext.txt reg 14(1)(a) → BR-56; D9 F34 field 53 → FRM-35}` | review | change | Prior human disposition (2026-07-08): follow the **operational document — 1 month** as operative as-is practice; statute may be outdated relative to practice. BR-56 retained as certified letter-of-the-law; both values kept distinctly, never merged (surfaced-not-merged guardrail). Proposal reflects that on the FRM-35/BR-56 representation. | **change** | Also the flagship candidate for BM-05 (rules-as-code). Both node rows (BR-56 carry, FRM-35 change) above trace to this row. |

### 2d — Enhancements (candidates — never auto-carried, item-by-item regardless of sourcing strength)

Every `BM-*` is `status: candidate`. Four rows (BM-02, BM-03, BM-04, BM-06) and one new row (BM-01A)
carry a human decision that overrides or clarifies the Arbiter's original proposal, discussed and
recorded 2026-07-08; all others accept the Arbiter's proposal as-is.

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| BM-01 | Online self-service portal (registration status, contribution statements, benefit-claim status, document upload) | Benchmarker | `{04_enhancements.md BM-01; GOV.UK Service Standard; Barbados NIS / T&T NIBTT portals}` | review | new-from-intent | No online self-service anywhere in the 357-node graph; delivery team already building it in Salesforce Experience Cloud (EXP-001/006/009/056; SIG-004/006/009). Intent is primary; benchmark corroborates. | **new-from-intent** | Needs scope decision (which forms first) + channel strategy. |
| BM-01A | Authenticate NIS's future digital channels (self-service portal, etc.) against Guyana's shared, Keycloak-based whole-of-government authentication layer — a common login/SSO token across participating government services, of which NIS will be one — rather than building bespoke NIS login | Human project decision (2026-07-08) | `{human-confirmed: shared Keycloak-based Guyana government authentication "super site," NIS included}` | review | new-from-standard | **Added 2026-07-08**: distinct from BM-03. This is a confirmed architectural decision — NIS will share a common authentication token with other Guyana government digital services via Keycloak — not a request for the Composer to design a login system. Directly scopes how BM-01 (self-service portal) and any other NIS-facing digital channel authenticates users. | **new-from-standard** | Scope for the Composer: **integrate with the shared authentication layer**; do not design a bespoke NIS login/SSO. Does not resolve BM-03 (biometric identity/de-dup remains separate and deferred). |
| BM-02 | API interoperability layer to external registries (GRA TIN, Commercial Registry business-reg verification) — once-only data reuse | Benchmarker | `{BM-02; X-Road once-only; ISSA ICT B.1}` | review | new-from-standard | Standard "once-only" pattern; EXP-052 has this as an open Phase-1/2 scoping question. Requires external data-sharing agreements outside NIS's unilateral control. | **new-from-standard** | Human decision 2026-07-08: proceed, with the internal Medical-Section cross-registration (SIG-002) flagged as the immediately-actionable slice, independent of the external GRA/Commercial-Registry data-sharing agreement. |
| BM-03 | Biometric/national-ID de-duplication for registration & contributor matching (proof-of-life verification, merging duplicate contributor records) | Benchmarker | `{BM-03; MOSIP; World Bank ID4D}` | review | defer — needs SME | **Confirmed 2026-07-08**: a national identity initiative does exist, but this project has no call or say over it — biometric identity/de-duplication policy remains a national-level question outside NIS's or this project's authority. Matches EXP-013 (biometric "proof of life") and EXP-045 (de-dup), but stays deferred pending that separate initiative. | **defer — needs SME** | Distinct from BM-01A (shared login/authentication) — this row is about *identity verification/uniqueness*, not *how a user logs in*. SIG-003 corroborates the manual life-certificate driver. |
| BM-04 | Digital reciprocal-benefit data exchange with CARICOM schemes (replacing paper CARICOM forms) | Benchmarker | `{BM-04; ISSA Guideline 77; UNU-EGOV CARICOM programme}` | review | defer — needs SME | No stakeholder-intent match anywhere in `03_expectations.md`; depends on regional CARICOM coordination, not a unilateral NIS build — needs SME/regional scoping. | **defer — needs SME** | Human decision 2026-07-08: keep logged as a suggestion only, not an active workstream for this project. |
| BM-05 | Rules-as-code — computable/machine-readable engine for statutory rates/thresholds/deadlines, alongside the legal text | Benchmarker | `{BM-05; OECD "Cracking the Code"; NZ Better Rules}` | review | new-from-intent | Directly answers contradiction #4 and matches EXP-004/037/038 + EXP-058 (codify Debt-Mgmt rules). Significant SME/legal-drafting exercise, not a pure IT build. | **new-from-intent** | Would have made C-4 structurally impossible to leave unnoticed. |
| BM-06 | Machine-readable/API-published statutory rate & schedule register (incl. the garbled Second-Schedule disablement table) | Benchmarker | `{BM-06; legislation.gov.uk / CLML}` | review | drop | **Reclassified 2026-07-08**: this depends entirely on a different government body's own legislative-publication practice (the Attorney General's Chambers / legislative drafting office), not a digital-service capability this project can build or decide — human judged it out of scope rather than merely deferred. Kept in the log for the record. | **drop** | Distinct from BM-05 (computability vs publication format), which remains in scope. Gap 20 (BR-94's garbled sub-table) still needs a manual/table-aware re-extract regardless — see G-20. |
| BM-07 | Master Data Management programme + canonical entity model (contribution rates, org reference data) | Benchmarker | `{BM-07; ISSA ICT C.1 MDM}` | review | new-from-intent | Addresses DE-77/DE-85 and DE-96/DE-103 reconciliation observations; matches EXP-007/011/012/015. Foundational to BM-14. | **new-from-intent** | ERD step (EXP-015) still an unfulfilled NIS commitment. |
| BM-08 | Populate & enforce RBAC policy — close the empty `REF23_Security_Access_Matrix` | Benchmarker | `{BM-08; ISSA ICT B.2}` | review | new-from-intent | Matches EXP-010/021/024; certified graph attests zero access-control facts (gap 11). Needs the live NIMS RBAC config read out. | **new-from-intent** | Paired with gap G-11. |
| BM-09 | Digital case-management & status tracking for the statutory claims/appeal cascade | Benchmarker | `{BM-09; GOV.UK point 14; HMCTS reform}` | review | new-from-intent | Matches EXP-003; SIG-006/007 are NIS's own self-reported multi-year stuck cases — the exact failure mode this targets. | **new-from-intent** | Significant systems + process investment. |
| BM-10 | SMS/mobile notification channel for claim/appeal deadlines & receipt confirmation | Benchmarker | `{BM-10; ISSA ICT B.3 Mobile}` | review | new-from-intent | Matches EXP-030/031; SIG-008/010 corroborate the awareness/channel gap. Reduces time-bar risk under either C-4 figure. | **new-from-intent** | |
| BM-11 | Data-analytics / actuarial + fraud monitoring dashboard between the statutory 5-year reviews | Benchmarker | `{BM-11; ISSA ICT B.4 Analytics}` | review | new-from-intent | Matches EXP-027 (fraud detection) & EXP-008 (Debt-Mgmt dashboards); SIG-005 confirms no proactive detection today. | **new-from-intent** | Governance + tooling investment. |
| BM-12 | Assisted-digital / offline-parity channel design preserving in-person local-office service | Benchmarker | `{BM-12; GOV.UK point 5}` | review | new-from-intent | Matches EXP-049 (offline/degraded-mode across 13-14 offices); a design constraint on BM-01/02/09, not a system itself. | **new-from-intent** | SIG-010 confirms offices remain primary channel. |
| BM-13 | Structured, non-truncating payee-name data standard (ISO 20022 model) for voucher/payment capture | Benchmarker | `{BM-13; BIS ISO 20022; J.P. Morgan}` | review | new-from-standard | Directly answers EXP-054 (bank-rejected payments from truncated names); a narrow data-model design decision for the Composer. | **new-from-standard** | No need to adopt ISO 20022 messaging wholesale — take the field-length lesson. |
| BM-14 | Single real-time view of benefit entitlement across "claim" + "coupon" channels, checked at issuance | Benchmarker | `{BM-14; ISSA Guideline 105; World Bank social registries}` | review | new-from-intent | Answers EXP-055 (cited spectacle-benefit overpayment risk). Depends on BM-07 unifying claim/coupon under one entitlement key first. | **new-from-intent** | Sequenced after BM-07. |
| BM-15 | Digital data-correction / dispute-resolution workflow (case tracking, named authority, audit trail) | Benchmarker | `{BM-15; ISSA Service Quality — Non-conformities}` | review | new-from-intent | Spans EXP-046/047 + SIG-005/007; no correction/dispute workflow exists in the graph. | **new-from-intent** | Needs a decision on who holds correction authority (Composer/architect). |
| BM-16 | Formal current-state baseline data-flow mapping (TOGAF ADM Phase C) across registration/contributions/benefits incl. bank interfaces & manual handoffs | Benchmarker | `{BM-16; TOGAF ADM Phase C}` | review | new-from-intent | Explicitly requested (EXP-057) and reinforces EXP-015; a documentation/discovery deliverable that likely feeds `06_structure_proposal.md` directly. | **new-from-intent** | Not a system build. |

### 2e — Open gaps routed for closure (the `defer` loop back to Librarian/Excavator)

Open `02_gap_ledger.md` items needing a source or SME before they can be certified or built. `defer`
outcomes re-enter as a scoped Librarian/Excavator re-run.

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| G-02 | `NIS Forms Reference.xlsx` — in registry but not locatable this pass | registry | `{01 - Discoveries/FPD/NIS Forms Reference.xlsx}` | review | defer — needs source | Confirm the file still exists; scoped Excavator re-run if found. Gap-ledger item 2, still OPEN. | **defer — needs source** | |
| G-03 | Raw `tb_*.TXT` legacy DB lookup-table dumps — ~65+60 files, structure attested via D3 but not opened individually | raw `.TXT` | `{legacy tb_*.TXT dumps}` | review | defer — needs source | Open specific raw dumps only if literal production values are needed downstream. Gap item 3, partially narrowed. | **defer — needs source** | |
| G-11 | `REF23_Security_Access_Matrix` — permission-matrix structure only, no populated Yes/No values | D9 | `{D9, REF23_Security_Access_Matrix}` | review | defer — needs source | Populate from live NIMS RBAC config; zero access-control facts attested today. Gap item 11. Feeds BM-08. | **defer — needs source** | |
| G-14 | DE-98 (66 rows) / DE-99 ("first 50 of 180") / DE-100 (149 rows) — sampled, not exhaustively transcribed | D9 | `{D9 REF sheets}` | review | defer — needs source | Full row-by-row certification needed before verbatim to-be use, despite statute corroboration. Gap item 14. | **defer — needs source** | |
| G-18 | D9 interior unopenable — D9-only content (BR-16/17/18/19, PROC-2, FRM-5..46 detail, DE-84/86-105) not directly re-verified | D9 | `{D9, NIS_Guyana_Forms_Field_final.xlsx}` | review | defer — needs source | Expose the local D9 copy (per-sheet CSV) for a clean verification pass. Items human-certified 2026-07-08 but D9 stays unopenable. Gap item 18, still OPEN. | **defer — needs source** | Carry proposals on the D9 nodes above accept the human certification; this defer keeps a clean re-verify path. |
| G-19 | DE-85 "Various" penalty-% sub-period spans (2007/2012/2017-19) not captured | raw `.TXT` | `{LIST_OF_CONTRIBUTION_VALUES.TXT}` | review | defer — needs source | Capture the "Various" sub-period boundaries from the raw dump / an authoritative rate schedule. Residual of contradiction #2. Gap item 19. | **defer — needs source** | Paired with C-2. |
| G-20 | Industrial Benefit Regs Second Schedule — amputation sub-table items ~46-64 garbled in the text extract | D12-text | `{cap36-01-fulltext.txt pp.213-215 → BR-94}` | review | defer — needs source | Needs a table-aware re-extract or manual read of the source pages. Human-deferred, low-stakes. Gap item 20. | **defer — needs source** | Refines a % band within the already-attested 100/90/80% structure. |
| G-21 | Medical Certification Regs — "Med.N" form-number label uncertain for the Certificate-of-Confinement form | D12-text | `{cap36-01-fulltext.txt pp.240-243 → FRM-49}` | review | defer — needs source | Low-priority visual check of the source pages; field content already captured. Human-deferred, low-stakes. Gap item 21. | **defer — needs source** | |
| G-VI | Verified-indirect BR bodies (BR-26..43, BR-82..114) — container/citation/page confirmed, bodies not line-by-line re-read | D12-text | `{cap36-01-fulltext.txt pp.64-90 & 164-274}` | review | defer — needs source | Optional upgrade to fully-verified by a targeted read; low-risk given flawless fidelity everywhere checked. Not blocking. | **defer — needs source** | Already carried above (in BR-21..114); this row offers the human the explicit upgrade option. |

### 2f — Stakeholder intent not otherwise carried by an enhancement (Arbiter-added for completeness)

The Arbiter is the only place as-is, intent, and enhancement meet, so intent must not be lost. Most
intent is carried into the to-be via the `new-from-intent` enhancement proposals in 2d (EXP→BM
mapping in `04_enhancements.md`). The rows below route the intent items the Benchmarker explicitly
did **not** enhance because they are internal scoping/configuration decisions or unanswered
open questions — they need a decision/SME before they can become to-be elements. Grouped by theme;
external signals `SIG-*` inform the reviews above and are not independent to-be elements.

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| EXP-016 | NIMS integration architecture — replace / integrate / parallel-run decision (Phase 1) | Listener (intent) | `{03_expectations.md EXP-016}` | review | defer — needs SME | Architecture decision, not a discovered gap with a benchmark; needs SME/architect. | **defer — needs SME** | |
| EXP-018, EXP-019, EXP-020 | Data residency / sovereignty confirmation (on-prem GY store; offshore OCR clearance; cloud-hosting sign-off) | Listener (intent) | `{EXP-018/019/020}` | review | defer — needs SME | Legal/compliance + Board sign-off required before design; not yet obtained. | **defer — needs SME** | |
| EXP-021, EXP-022, EXP-023 | Password/MFA policy; ISO standard pursued; digital-signature legal/technical standard | Listener (intent) | `{EXP-021/022/023}` | review | defer — needs SME | Config/standards decisions unresolved in the open-questions register. | **defer — needs SME** | |
| EXP-029, EXP-030, EXP-031, EXP-032 | Audit data-retention/legal-hold rules; notification timing/frequency/opt-out; per-stage registration notifications; email-gateway config | Listener (intent) | `{EXP-029..032}` | review | defer — needs SME | Notification-design + retention decisions not yet made; SIG-010 corroborates the channel gap. | **defer — needs SME** | Partly reinforces BM-10. |
| EXP-033, EXP-034, EXP-035, EXP-036 | Sage / MMG / bank payment-channel integration specifics + accounting-code mapping constraint | Listener (intent) | `{EXP-033..036}` | review | defer — needs SME | Vendor/finance integration decisions, not an ICT-standard gap; SIG-011 confirms MMG is live. | **defer — needs SME** | |
| EXP-037, EXP-038, EXP-039 | Configurable late-payment interest rate; configurable benefit/contribution ceilings; voucher-status tracking field | Listener (intent) | `{EXP-037..039}` | review | new-from-intent | Concrete configurability asks; largely realized via BM-05 (rules-as-code) and BM-01/BM-09 status tracking. | **new-from-intent** | Cross-referenced by BM-05. |
| EXP-040, EXP-041, EXP-042, EXP-043 | Document-digitization pipeline; chain-of-custody register; DMS product/location selection; digital doc-verification replacing "Y flag" | Listener (intent) | `{EXP-040..043}` | review | defer — needs SME | Digitization program + product-selection decisions still open at Session 16. | **defer — needs SME** | |
| EXP-044, EXP-045, EXP-046, EXP-047 | Extended/accented name support; record merge/de-dup; wrong-NIS-number correction workflow; employer-cessation coverage rule | Listener (intent) | `{EXP-044..047}` | review | new-from-intent | Data-quality + correction gaps; carried by BM-07 (MDM/EXP-044/045) and BM-15 (EXP-046/047). | **new-from-intent** | EXP-046/047 "raised, unanswered" — SME input needed on authority. |
| EXP-048, EXP-049, EXP-050, EXP-051, EXP-052 | Peak concurrent volumes; offline/degraded mode; DR/BCP RTO/RPO; standard-reports catalogue; external-integration scope | Listener (intent) | `{EXP-048..052}` | review | defer — needs SME | NFR/scoping items requiring NIS-supplied figures/decisions; EXP-049→BM-12, EXP-052→BM-02 carry the design side. | **defer — needs SME** | |
| EXP-053 | Target-state PII data model (Salesforce PSS + PostgreSQL) — folded from the gap ledger, `to-be`/`intent` | Listener (intent) | `{EXP-053; NIS - PII Data Model.docx Parts 2-3}` | review | defer — needs SME | Forward-looking design; not independently re-read by the Listener — verify before adoption. | **defer — needs SME** | |
| SIG-001..SIG-011 | External signals — NIS-published current-system issues (FAQ, 47th Anniversary Address, Contact Us) | Listener (external signal) | `{03_expectations.md §2; nis.org.gy, captured 2026-07-08}` | review | (evidence — hand-reviewed) | Per guardrail, each signal is `tier: review` and hand-reviewed; they corroborate the enhancement/gap rows above (mapped in `03_expectations.md`) and are not independent to-be elements. | **acknowledged — evidentiary only** | No signal is auto-carried; corroboration noted per row above (e.g. SIG-006/007→BM-09). |

---

## Queue summary

| Bucket | Count |
|---|---|
| **Batch (auto-carry)** — nodes | 108 |
| **Batch (auto-carry)** — edges | 35 |
| Item-by-item — review nodes (grouped; reconciles to certified total) | 249 |
| Item-by-item — review edges | 23 |
| Item-by-item — enhancements (`BM-01..16` + `BM-01A`) | 17 |
| Item-by-item — contradictions (`C-1..C-4`) | 4 |
| Item-by-item — gaps routed (`G-*`) | 9 |
| Item-by-item — stakeholder-intent routing rows (Arbiter-added) | 10 group-rows over EXP-016..053 + 1 SIG-001..011 row |

---

## Human decisions recorded 2026-07-08 (enhancement dispositions, discussed individually)

- **BM-03** confirmed `defer — needs SME`, unchanged in substance. A national digital-identity
  initiative does exist, but the user was explicit: this project has no call or say over it.
  Biometric proof-of-life/de-duplication stays a separate, deferred, national-level question.
- **New row `BM-01A` added**: NIS's future digital channels will authenticate against a shared,
  Keycloak-based whole-of-government authentication layer (a "super site" for Guyana government
  services, NIS included) — a confirmed architectural decision, distinct from BM-03. Scope for the
  Composer: integrate with shared auth; do not build bespoke login, and do not treat this as
  resolving BM-03's separate biometric-identity question. Recorded in memory for future capability
  slices.
- **BM-04** confirmed `defer — needs SME`, kept in the log as a logged suggestion for future
  CARICOM-level coordination — not an active workstream for this project.
- **BM-06** changed from `defer — needs SME` to **`drop`**: this is a legislative-publication
  practice change belonging to a different government body (the Attorney General's Chambers /
  legislative drafting office), not a digital-service capability this project can build or decide.
  Kept in the log for the record, not carried forward as a to-be candidate.
- **BM-02** confirmed `new-from-standard`, with its internal, NIS-controllable slice (fixing the
  Medical Section's separate internal re-registration, per SIG-002) flagged as the immediately
  actionable piece, independent of the external GRA/Commercial-Registry data-sharing agreement.
- **All other dispositions** (batch, review nodes/edges, contradictions, remaining enhancements,
  gaps, intent-routing rows) **accepted as originally proposed by the Arbiter**, per human decision
  2026-07-08, at a 10% sampling rate for the auto-carry batch.

---

## GATE — CLEARED

**Owner: Product lead + SME. Decision gate closed 2026-07-08.**

Both required conditions are now met:
1. The **Batch (auto-carry)** section has `SAMPLING RATE: 10%` and `BATCH DECISION: APPROVED — carry`,
   signed by the human.
2. **Every `HUMAN DECISION` cell in Section 2 is filled** — all review node groups, all review edge
   groups, all 17 enhancements (16 original + BM-01A), all 4 contradictions, all 9 gap rows, and all
   intent-routing rows.

No contradiction was silently resolved — each of C-1..C-4 carries its own explicit signed row. No
enhancement was auto-carried — each carries its own explicit disposition regardless of sourcing
strength.

**The Composer may now run** for `cross-cutting`: build the to-be graph from this decision log and
propose the journey/touchpoint structure for architect approval.

---

## §3 — Corrections (backward flow; post-architect-gate)

Corrections flow backward through this log and a Composer rebuild — never by editing a downstream
file by hand. Each row is a human-decided correction; the Composer re-run applies it, and the
affected gate must be re-approved.

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| COR-1 | **Journey-scope the data edges of shared processes** so per-journey traversal (map highlight, agent-derived BRD scope) yields journey-accurate data reach — same correction as registration REG-COR-1, now applied to cross-cutting. Analysis of the four shared processes: `P_AUTH` (J1/J2/J8, `idtoken` only) and `P_ENTITLEMENT_VIEW` (J3/J8, both journeys legitimately view the same position) are journey-independent — no scoping. Candidates: **`P_CASE`** (J3 officer works the case `claim:CRU` + reads `disputecase`; J8 beneficiary only tracks own claim status — read) and **`P_SELFSERVE_STATUS`** (`contribution:R` reach into J8 is persona-ambiguous: legitimate for a pensioner, absent for a survivor-beneficiary). | Human instruction 2026-07-09 ("same for cross-cutting"), following registration REG-COR-1 | `{registration/05_decision_log.md §3 REG-COR-1; tools/requirements-structure-map/references/data-contract.md (journeys qualifier)}` | review | Composer re-run qualifies shared-process data edges **only where the certified facts / recorded intent support journey-dependence** (the contract allows one entity to appear as several edges with different `ops` and `journeys`, e.g. `claim:CRU only J3` + `claim:R only J8`). Where the facts are silent (e.g. beneficiary/pensioner contribution visibility), leave the edge unscoped and flag it in the structure proposal for the architect — never scope on guesswork. Structure change ⇒ architect gate re-approval before the Projector re-runs. | **APPROVED — apply journey-scoped data edges per REG-COR-1 pattern, 2026-07-09.** Edge-level scoping is Composer-proposed, architect-disposed. | Contract/validator/template already updated in `tools/requirements-structure-map/` (backward-compatible). `06_tobe.json`/`06_structure_proposal.md` prior `GATE: APPROVED` superseded — re-approval needed. Projector re-run afterward produces **map + BRD only** (standing scope); existing `07_backlog.md`/`07_prds/` stay as-is from the prior run. Weaver must honour `journeys` when stitching. |

---
