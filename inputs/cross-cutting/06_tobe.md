GATE: APPROVED

> **Correction COR-1 (2026-07-09) applied and re-approved** (architect gate re-approved 2026-07-09, see `06_structure_proposal.md`). The data edges of two shared processes — `P_SELFSERVE_STATUS` and `P_CASE` — are journey-scoped so per-journey traversal yields journey-accurate data reach (mirrors registration REG-COR-1). `P_SELFSERVE_STATUS`'s `contribution:R` edge stays deliberately unscoped — pensioner-vs-survivor visibility deferred to SME. No rule content, nodes, touchpoints, journeys or descriptions changed — data edges only.

# 06 — To-Be Graph: cross-cutting (Composer) — REBUILD r2

**Status: re-composed, referential-integrity-validated, architect-confirmed for projection (r2 + COR-1).**
This is the map data contract (`06_tobe.json`) made readable. Content is *applied* from the
human-approved decision log (`05_decision_log.md`, GATE: APPROVED). Structure is *proposed* — see
`06_structure_proposal.md`. **This is rebuild r2**: after the architect reviewed the first structure
proposal and recorded five structural decisions (2026-07-08), the Composer rebuilt the graph from the
decision log (no hand-edits to the JSON), applying those decisions. Nothing about the underlying
content/decisions changed — only structure. Do not run the Projector until the architect confirms the
rebuild.

## Precondition check (done first, per standing process)
`05_decision_log.md` was re-opened and confirmed: `GATE: APPROVED`, `SAMPLING RATE: 10%`, `BATCH
DECISION: APPROVED — carry`, and every item-by-item `HUMAN DECISION` cell filled (batch, review
nodes/edges, all 17 enhancements incl. BM-01A, all 4 contradictions, all 9 gap rows, all
intent-routing rows). Precondition satisfied — the Composer proceeded with the rebuild.

## What changed vs the first build (architect decisions applied)
| # | Architect decision | What the rebuild did |
|---|---|---|
| **S-4** | Split "Insured Person" into two personas | Added a distinct **`beneficiary`** (Beneficiary / Pensioner) persona alongside **`insured`** (Insured Contributor). Added journey **J8** (view entitlement, claim & track status) anchored to `beneficiary`; moved the benefit-receipt touchpoints (claim/voucher status T3, deadline/status notification T4) and the entitlement view (new T22) to J8; J1 is now insured-only (contribution record/statements). BEN-1..8 as experienced by a recipient and BM-14 now anchor to `beneficiary`; the EXP-013/SIG-003/SIG-008 pensioner proof-of-life driver is recorded on the persona (the biometric mechanism BM-03 remains deferred, not composed). |
| **S-10** | Move audit-trail access to C_RBAC; analytics keeps only actuarial/fraud | Removed the "Internal Audit unrestricted audit-trail access" policy rule (EXP-024/026) from **C_ANALYTICS / P_ANALYTICS**; added it to **C_RBAC / P_RBAC** (now "Administer & enforce RBAC and audit-access policy"). C_ANALYTICS keeps only BM-11 (actuarial/fraud monitoring + anomaly alert). T20 and T14 descriptions updated accordingly. C_PAYDATA (BM-13+BM-14 merged) and C_MDM (BM-16 as feeding process) left as-is per architect approval. |
| **S-11** | Revised data mastering | Canonical/reference entities (**insured, employer, contribrates, orgref, benefitvalues**) master in **`mdm`** immediately. Operational/transactional entities (**contribution, benefit, claim, voucher**) now master in **`nims`** for Phase 1 (was `core`), reflecting a planned later cutover. statute→`rulesengine`; accessmatrix/idtoken→`authgw`; auditlog→`analytics`; disputecase/medicalcert→`casemgmt` — unchanged. |
| **S-12** | NIMS coexistence | `nims` (SYS-1) is now an **active Phase-1 mastering system** for the four transactional entities, not a present-but-empty legacy node. Its system label notes the Phase-1 master role. |
| **S-16, S-17** | Approved as-is | Unchanged: C-4's dual-rule representation inside `P_ADJUDICATE_APPEAL`; the representative-but-faithful `BR-*` rule granularity. |

## Validation result
`python3 tools/requirements-structure-map/scripts/build.py outputs/cross-cutting/06_tobe.json`
→ **PASS (exit 0), no errors, no warnings.** Referential integrity holds: every journey→persona,
touchpoint→journey/triggers, process→system/capability/data/emits, and dataEntity→master reference
resolves (including the four transactional entities now mastered in `nims`).

## Node counts (rebuild r2)
| Layer | First build | Rebuild r2 |
|---|---|---|
| Personas (L1) | 7 | **8** (+`beneficiary`) |
| Journeys (L2) | 7 | **8** (+J8 beneficiary) |
| Touchpoints (L2) | 20 | **22** (+T21 auth, +T22 entitlement view) |
| Capabilities (L3) | 15 | 15 (unchanged; audit-access moved between C_ANALYTICS→C_RBAC) |
| Processes (L4) | 17 | 17 |
| Systems (L5) | 11 | 11 |
| Data entities (L6) | 15 | 15 (4 masters moved core→nims) |
| **Total schema nodes** | 92 | **96** |
| Typed business rules carried inside processes | 37 | **37** (one audit-access rule moved P_ANALYTICS→P_RBAC; net unchanged) |

## How the decision log was applied (unchanged from first build except where noted)

### Composed (content present in the graph)
- **carry / change (certified as-is)** — the Cap. 36:01 statutory spine and legacy schema are
  carried at the decision log's *group* granularity. Statutory operative rules (`BR-*`) are carried as
  typed `rules` inside the four Statutory & governance processes; legacy data (`DE-*`, forms
  `FRM-*`) as data entities; org structure (`ACT-*`) as personas + the `orgref` entity; benefit
  definitions (`BEN-1..8`) inside `P_BENEFIT_DETERMINE` (and surfaced to the `beneficiary` persona).
  - **Already-corrected values applied:** FRM-3 field #37 = **Optional** (C-1); DE-85 1997 penalty-%
    = **split rows 1.79% / 1.88%** (C-2); DE-96 office count = **14 regional + 1 Head Office** (C-3).
  - **C-4 surfaced-not-merged:** `P_ADJUDICATE_APPEAL` carries **two distinct rules** — the statutory
    "not later than fourteen days" (BR-56, `carry`) **and** the operative "1 month / disqualified
    after 6 months" (FRM-35, `change`). Never merged; both flagged as the flagship BM-05 candidate.
    (S-16, unchanged.)
- **new-from-intent** — BM-01, BM-05, BM-07, BM-08, BM-09, BM-10, BM-11, BM-14, BM-15, BM-16;
  plus EXP-037/038/039 and EXP-044/045/046/047. (BM-12 represented as a channel-design constraint.)
- **new-from-standard** — BM-02, **BM-01A** (shared Keycloak whole-of-government auth), BM-13.

### Not composed
- **drop** — **BM-06** excluded entirely.
- **defer — *** — listed under "Unresolved / routed back" below; NOT in the graph.

### Representation notes
- **BM-12** (assisted-digital / offline-parity) is a *design constraint on* BM-01/02/09, carried as
  the dual-channel structure (`portal` + `officeapp`) and the `nisofficer` office-application journey
  J3, not a standalone node.
- **BM-16** (baseline data-flow mapping) is the independent process `P_ARCH_BASELINE` under C_MDM.

## Dual-provenance table (every node → decision-log id + source {file, locator}, mode=to-be)

Machine-readable provenance is on each node's `prov` block in `06_tobe.json`. Summary below.

### Personas (8)
| node | disposition / decision | source {file, locator} |
|---|---|---|
| employer | carry FRM-2 + new-from-intent BM-01 | 02_certified.md FRM-2 (D9 F1_Employer/D11); 05_decision_log 2d BM-01 |
| insured (contributor) | carry FRM-3/4 (+ VC s.15/BR-14) + new-from-intent BM-01 | 02_certified.md FRM-3/4; 05_decision_log 2d BM-01 (EXP-006/009/056) |
| **beneficiary (pensioner)** — *new, S-4* | carry BEN-1..8 (as recipient) + new-from-intent BM-14/EXP-039/055/056; driver EXP-013 | 02_certified.md s.19; 05_decision_log 2d BM-14; 2f EXP-039; EXP-013/SIG-003/SIG-008 |
| nisofficer | carry ACT-1..17 + new-from-intent BM-09/BM-15 | 02_certified.md D3 org tables, D1 s.3; 05_decision_log 2d BM-09/BM-15 |
| adjudicator | carry ACT-18..23/PROC-3/4 + change FRM-35 (C-4) | 02_certified.md Commissioner/Tribunal/Medical; 05_decision_log 2c C-4 |
| auditor | new-from-intent BM-11; audit access EXP-024/026 (via RBAC, S-10) | 05_decision_log 2d BM-11; 2f EXP-024/026/027 |
| sysadmin | new-from-intent/standard BM-05/07/08 | 05_decision_log 2d BM-05/07/08 (EXP-037/038/010) |
| board | carry ACT-1..10/BR-1..14/PROC-1 | 02_certified.md ss.15-55, s.33/36/37 |

### Journeys (8, persona-anchored — structure proposed)
| node | persona | disposition | source |
|---|---|---|---|
| J1 Access my contribution record… | insured | new-from-intent BM-01; carry FRM-3/4 | 05_decision_log 2d; EXP-006/009/056 |
| J2 Register & remit | employer | new-from-intent BM-01 + new-from-standard BM-02 + carry FRM-2/BR-21..43 | 05_decision_log 2d; EXP-001/052 |
| J3 Administer digitally | nisofficer | new-from-intent BM-09/BM-15 + new-from-standard BM-13 | 05_decision_log 2d; EXP-003/046/047/054 |
| J4 Determine claims & appeals | adjudicator | carry PROC-3/4, BR-44..114, BR-56 + change FRM-35 | 05_decision_log 2a/2c |
| J5 Oversee & monitor | auditor | new-from-intent BM-11 | 05_decision_log 2d; EXP-024/026/027 |
| J6 Govern the Fund | board | carry PROC-1, BR-1..14, REG-19/20 | 02_certified.md s.33/36/37 |
| J7 Configure the platform | sysadmin | new-from-intent/standard BM-05/07/08 | 05_decision_log 2d; EXP-037/038/010/011/012 |
| **J8 View entitlement, claim & track status** — *new, S-4* | beneficiary | new-from-intent BM-01/BM-14; carry BEN-1..8 | 05_decision_log 2d; EXP-039/055/056; EXP-013 driver |

### Capabilities (15, boundaries proposed)
| node | domain / reuse | disposition | source |
|---|---|---|---|
| C_AUTH | Platform foundations / country | new-from-standard BM-01A | 05_decision_log 2d BM-01A |
| C_SELFSERVICE | Platform foundations / core | new-from-intent BM-01 | 2d BM-01; EXP-001/006/009/056 |
| C_INTEROP | Platform foundations / country | new-from-standard BM-02 | 2d BM-02; EXP-052; SIG-002 |
| C_MDM | Platform foundations / core | new-from-intent BM-07/BM-16 | 2d BM-07/BM-16; EXP-007/011/012/015/057 |
| C_RBAC | Platform foundations / core | new-from-intent BM-08 **+ EXP-024/026 audit access (moved in, S-10)** | 2d BM-08; EXP-010; G-11; 2f EXP-024/026 |
| C_RULES | Platform foundations / country | new-from-intent BM-05, EXP-037/038/039 | 2d BM-05; 2f EXP-037..039; C-4 |
| C_NOTIFY | Platform foundations / core | new-from-intent BM-10 | 2d BM-10; EXP-030/031 |
| C_ANALYTICS | Platform foundations / core | new-from-intent BM-11 **(audit access removed, S-10)** | 2d BM-11; EXP-027/008 |
| C_CASE | Platform foundations / core | new-from-intent BM-09 | 2d BM-09; EXP-003; SIG-006/007 |
| C_DISPUTE | Platform foundations / core | new-from-intent BM-15, EXP-044..047 | 2d BM-15; 2f EXP-044..047 |
| C_PAYDATA | Platform foundations / core | new-from-standard BM-13 + new-from-intent BM-14 | 2d BM-13/BM-14; EXP-054/055 |
| C_GOV | Statutory & governance / country | carry PROC-1, BR-1..14, REG-19/20 | 02_certified.md ss.15-55, s.33/36/37 |
| C_CONTRIB_FW | Statutory & governance / country | carry BR-21..43, FRM-1/2/4/47 + change DE-85 | 05_decision_log 2a; Classification Regs; DE-85 |
| C_BENEFIT_FW | Statutory & governance / country | carry BEN-1..8, BR-61..114, DE value tables | 05_decision_log 2a; s.19; Benefit Regs |
| C_ADJUD | Statutory & governance / country | carry PROC-3/4, BR-44..56, FRM-48..51 + change FRM-35 | 05_decision_log 2a/2c |

### Processes (17 — each carries its decision + source in `06_tobe.json` `prov`)
| node | capability | disposition | source |
|---|---|---|---|
| P_AUTH | C_AUTH | new-from-standard BM-01A | 05_decision_log 2d BM-01A |
| P_SELFSERVE_STATUS | C_SELFSERVICE | new-from-intent BM-01 **· COR-1: data edges journey-scoped — voucher:R/claim:R→[J8]; contribution:R left UNSCOPED (J8 ambiguity flagged)** | 2d BM-01; EXP-006/056; §3 COR-1 |
| P_INTEROP_VERIFY | C_INTEROP | new-from-standard BM-02 | 2d BM-02; EXP-052; SIG-002 |
| P_MDM_GOVERN | C_MDM | new-from-intent BM-07 | 2d BM-07; EXP-007/011/012 |
| P_ARCH_BASELINE | C_MDM | new-from-intent BM-16 | 2d BM-16; EXP-015/057 |
| P_RBAC | C_RBAC | new-from-intent BM-08 **+ EXP-024/026 audit access (S-10)** | 2d BM-08; EXP-010; 2f EXP-024/026; G-11 |
| P_RULES_CONFIG | C_RULES | new-from-intent BM-05, EXP-037/038/039 | 2d BM-05; 2f EXP-037..039; C-4 |
| P_NOTIFY | C_NOTIFY | new-from-intent BM-10 | 2d BM-10; EXP-030/031 |
| P_ANALYTICS | C_ANALYTICS | new-from-intent BM-11, EXP-027 **(audit-access rule removed, S-10)** | 2d BM-11; EXP-025/027 |
| P_CASE | C_CASE | new-from-intent BM-09 **· COR-1: data edges journey-scoped — claim:CRU→[J3] + claim:R→[J8]; disputecase:R→[J3]** | 2d BM-09; EXP-003; SIG-006/007; §3 COR-1 |
| P_DISPUTE | C_DISPUTE | new-from-intent BM-15, EXP-044..047 | 2d BM-15; 2f EXP-044..047 |
| P_PAYEE_CAPTURE | C_PAYDATA | new-from-standard BM-13 | 2d BM-13; EXP-054/039 |
| P_ENTITLEMENT_VIEW | C_PAYDATA | new-from-intent BM-14 | 2d BM-14; EXP-055 |
| P_GOVERN_FUND | C_GOV | carry PROC-1, BR-1..14, REG-19/20 | 02_certified.md ss.15-55, s.33/36/37 |
| P_REG_CONTRIB | C_CONTRIB_FW | carry BR-14/21..43, FRM-1/2/4/47 + change DE-85/C-1 | 05_decision_log 2a/2c |
| P_BENEFIT_DETERMINE | C_BENEFIT_FW | carry BEN-1..8, BR-61..114, DE-95/98/99/100/102 | 05_decision_log 2a; Benefit Regs |
| P_ADJUDICATE_APPEAL | C_ADJUD | carry PROC-3/4, BR-44..50, BR-56, FRM-48..51 + change FRM-35 (C-4) | 05_decision_log 2a/2c |

### Systems (11) & data entities (15)
Systems: `portal`, `officeapp`, `authgw` (BM-01A), **`nims` (SYS-1 carry — now Phase-1 master for
transactional data, S-12)**, `core`, `mdm` (BM-07), `rulesengine` (BM-05), `casemgmt` (BM-09/BM-15),
`notify` (BM-10), `analytics` (BM-11), `interop` (BM-02).

Data-entity masters (S-11, revised) — **structural proposal, disposed at the architect gate:**
| entity | master | class |
|---|---|---|
| insured | `mdm` | canonical/reference — masters in MDM now |
| employer | `mdm` | canonical/reference — masters in MDM now |
| contribrates | `mdm` | canonical/reference — masters in MDM now |
| benefitvalues | `mdm` | canonical/reference — masters in MDM now |
| orgref | `mdm` | canonical/reference — masters in MDM now |
| contribution | **`nims`** | operational/transactional — stays in NIMS for Phase 1 |
| benefit | **`nims`** | operational/transactional — stays in NIMS for Phase 1 |
| claim | **`nims`** | operational/transactional — stays in NIMS for Phase 1 |
| voucher | **`nims`** | operational/transactional — stays in NIMS for Phase 1 |
| statute | `rulesengine` | codified rules — unchanged |
| accessmatrix | `authgw` | RBAC policy — unchanged |
| idtoken | `authgw` | auth token — unchanged |
| auditlog | `analytics` | audit trail (access governed via RBAC, S-10) — unchanged master |
| disputecase | `casemgmt` | case — unchanged |
| medicalcert | `casemgmt` | case — unchanged |

## Unresolved / routed back (NOT composed — re-enter at Librarian/Excavator or Arbiter)

**Deferred (defer — needs source / needs SME): 36 items, routed back.**
- **Gaps (9):** G-02, G-03, G-11, G-14, G-18, G-19, G-20, G-21, G-VI.
- **Enhancements deferred — needs SME (2):** BM-03 (biometric/national-ID de-dup — national-level
  initiative, distinct from BM-01A auth; it is the pensioner proof-of-life mechanism the new
  `beneficiary` persona's driver EXP-013 points at, but it stays deferred), BM-04 (CARICOM exchange).
- **Intent-routing rows deferred (25):** EXP-016; EXP-018/019/020; EXP-021/022/023;
  EXP-029/030/031/032; EXP-033/034/035/036; EXP-040/041/042/043; EXP-048/049/050/051/052; EXP-053.

**Dropped (excluded, not routed back): 1 item.** BM-06.

**Evidentiary only (not to-be nodes):** SIG-001..011 — corroborate the composed rows.

**Composer-surfaced items now dispositioned by the architect (were open in the first build):**
- The `master` system for each data entity — **disposed by S-11** (canonical→mdm, transactional→nims).
- NIMS coexistence — **disposed by S-12** (nims is an active Phase-1 master).
- Beneficiary/pensioner persona — **disposed by S-4** (split out).
- Audit-trail access placement — **disposed by S-10** (moved to C_RBAC).
- Broader `FRM-*` re-typing (gap-15 candidates FRM-32/36/37/41/44/46) remains open — the architect's
  recorded decisions did not direct further re-typing beyond FRM-35 (already the C-4 operative rule).

## GATE — APPROVED (architect, 2026-07-08)

The architect confirmed this rebuild faithfully implements every recorded structural decision
(S-4/S-10/S-11/S-12 changes; S-16/S-17 as-is). The FRM-* re-typing item (gap-15 candidates) is
formally deferred to the relevant future capability slices (registration, benefits), not left as a
blocker. See `06_structure_proposal.md` for the full sign-off record.

- **Validation:** PASS (exit 0, no errors, no warnings).
- **Node counts:** 8 personas · 8 journeys · 22 touchpoints · 15 capabilities · 17 processes · 11
  systems · 15 data entities (96 total; 37 typed rules).
- **Deferred / unresolved:** 36 items routed back (9 gaps + 2 enhancements + 25 intent rows); 1
  dropped (BM-06).

**The graph is approved for projection. The Projector may now run for `cross-cutting`.**
