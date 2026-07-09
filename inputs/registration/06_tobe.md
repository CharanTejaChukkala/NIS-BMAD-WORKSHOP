GATE: APPROVED

# 06 — To-Be Graph: Registration (Composer)

> **Correction REG-COR-1 (2026-07-09) applied and re-approved.** The data edges of the shared
> processes `P_REG_ACCOUNT` and `P_REG_APPROVE` are journey-scoped (see the amendment in
> `06_structure_proposal.md`, architect gate re-approved 2026-07-09). No rule content, node sets,
> touchpoints, journeys, or descriptions changed — data-edge `journeys` qualifiers only.

**Mode: `to-be` for every node.** This is the validated map data contract for the `registration`
capability, composed by APPLYING the human-approved decision log
(`05_decision_log.md`, GATE: APPROVED · SAMPLING RATE 10% · BATCH DECISION: APPROVED — carry). No
new logic was invented: every node's rule/content traces to a decision-log id and a source
`{file, locator}` (dual provenance). The **structure** — journeys, touchpoint ordering, capability
boundaries, and how registration reuses the cross-cutting spine — is the Composer's **proposal**,
recorded in `06_structure_proposal.md` for the architect gate. It is **not** validated for
projection until the architect signs off.

Companion data file: `06_tobe.json`. Validator: **PASS** —
`5 personas, 5 journeys, 18 touchpoints, 8 capabilities, 11 processes, 10 systems, 8 data entities`,
0 errors, 0 warnings.

---

## What was applied (disposition → node)

| Disposition | Source rows | Result in the graph |
|---|---|---|
| **carry** (auto batch, §1) | 42 nodes / 56 edges — REG-PROC-1..10, REG-BR-3/5, REG-DE-13..30, REG-ACT-1..12 | Folded into the 5 personas, the LoB processes (account/employer/employee/self-employed/VC/approval), the `reg_person`/`reg_employer` data model, and the `C_REG_DATA` governance process. Edges are represented as trigger/emit/data/step relationships. |
| **carry** (review, §2a/§2b) | 25 nodes / 12 edges — REG-FRM-1..9, REG-BR-1/2/4, REG-DE-1..12, REG-SYS-1 | Account touchpoints (REG-FRM-6..9/REG-SYS-1), downstream self-service (REG-FRM-1/2), doc gate (REG-BR-2), VC eligibility (REG-BR-1, **SME-certified**), number-gen (REG-BR-4, **SME-certified**), reference data (REG-DE-1..11), RBAC matrix (REG-DE-12 → BM-08). Existence-only forms REG-FRM-3/4/5 carried as such (field content = G-4). |
| **new-from-intent** | REG-02, REG-04, REG-05, REG-08, REG-09 + firm §2f rules REG-EXP-029/039/040/060 | Portal→full-registration transaction (REG-02); case-tracking/SLA (REG-04); capture-time validation (REG-05); extended-name/alias model (REG-08); digital credential (REG-09); compliance-before-number (REG-EXP-029); one-number-for-life (REG-EXP-039); VC-existing-holders-only (REG-EXP-040); Trade-Name/contact fields (REG-EXP-060). |
| **new-from-standard** | REG-01, REG-03 (fold into BM-02), REG-06, REG-07 | Bot/abuse mitigation on both create-account forms (REG-01); electronic TIN/Business-Reg verification (REG-03 as a **step** referencing BM-02, not a duplicate capability); ISO 3166 + governed reference data (REG-06); digital doc-verification-flag replacing 'Y-flag' (REG-07). |
| **reuse (§2d-x, no new node)** | BM-01A, BM-02, BM-05, BM-07, BM-08, BM-10, BM-12, BM-15 | Referenced by `trace`, by shared systems (`authgw`, `interop`, `rulesengine`, `mdm`, `casemgmt`, `notify`), and at the step level — **never re-modelled** as registration capabilities. |
| **defer — NOT composed** | G-1..G-7; ~32 un-enhanced §2f REG-EXP rows; REG-SIG-001..005 (evidentiary) | Listed under "Unresolved / routed back" below. |

---

## The graph at a glance

**Personas (5):** Employer · Employed Person · Self-Employed Person · Voluntary Contributor ·
Registration Officer / Inspector (internal approval hierarchy).

**Journeys (5):**
- **J-ER** Employer — Register my business & get an Employer Number online
- **J-EE** Employed Person — Register & get my NIS number
- **J-SE** Self-Employed — Register (compliance-first)
- **J-VC** Voluntary Contributor — Register as a VC (existing holders only)
- **J-OFF** Officer/Inspector — Review, approve & issue registration

**Capabilities (8):** `C_ACCOUNT`, `C_EMPLOYER_REG`, `C_EMPLOYEE_REG`, `C_SELFEMP_REG`, `C_VC_REG`,
`C_REG_APPROVAL` (domain *Registration — line of business*); `C_REG_DATA`, `C_REG_DOCS` (domain
*Registration data & documents*). No cross-cutting foundational capability (auth/RBAC/rules/MDM/
notify/interop/dispute) is re-created — they are reused.

**Processes (11):** `P_REG_ACCOUNT`, `P_ER_SUBMIT`, `P_EE_SUBMIT`, `P_EE_SELFSERVE`, `P_SE_SUBMIT`,
`P_SE_COMPLIANCE`, `P_VC_SUBMIT`, `P_REG_CASE`, `P_REG_APPROVE`, `P_REG_DOCVERIFY`,
`P_REG_DATA_GOV`.

**Systems (10):** `portal`, `officeapp`, `nims`, `core` (registration-owned); `authgw`, `interop`,
`mdm`, `casemgmt`, `notify`, `rulesengine` (reused cross-cutting shared services).

**Data entities (8):** `reg_person`, `reg_employer`, `reg_identifier`, `reg_refdata`,
`reg_accessmatrix`, `reg_document`, `reg_case`, `reg_credential`.

---

## Dual-provenance table (node → decision-log id + source {file, locator})

Every to-be node carries `mode=to-be` and the `prov` block below (reproduced from `06_tobe.json`).

### Personas
| Node | Decision-log id | Source {file, locator} |
|---|---|---|
| employer | carry §1 REG-ACT-1; new-from-intent REG-02 | 02_certified.md REG-ACT-1; 04_enhancements REG-02 |
| employee | carry §1 REG-ACT-2; new-from-intent REG-02/REG-EXP-039 | 02_certified.md REG-ACT-2; 05 §2f REG-EXP-039 |
| selfemployed | carry §1 REG-ACT-3; new-from-intent REG-EXP-029 | 02_certified.md REG-ACT-3; 03_expectations REG-EXP-029 |
| voluntary | carry §2a REG-BR-1 (SME); new-from-intent REG-EXP-040 | 02_certified.md REG-BR-1; 05 §2f REG-EXP-040 |
| regofficer | carry §1 REG-ACT-5..12; new-from-intent REG-04 | 02_certified.md REG-ACT-5..12; 05 §2d REG-04 |

### Journeys
| Node | Decision-log id | Source {file, locator} |
|---|---|---|
| J-ER | new-from-intent REG-02; new-from-standard REG-03; carry REG-PROC-2/6 | 05 §2d REG-02/REG-03; 02_certified REG-PROC-2/6 |
| J-EE | new-from-intent REG-02/REG-EXP-039; carry REG-PROC-3/REG-BR-4 | 05 §2d/§2f; 02_certified REG-PROC-3/REG-BR-4 |
| J-SE | new-from-intent REG-EXP-029/REG-02; carry REG-PROC-4 | 05 §2f REG-EXP-029; 02_certified REG-PROC-4 |
| J-VC | carry REG-PROC-5/REG-BR-1 (SME); new-from-intent REG-EXP-040 | 02_certified REG-PROC-5/REG-BR-1; 05 §2f REG-EXP-040 |
| J-OFF | carry REG-PROC-7/8; new-from-intent REG-04 | 02_certified REG-PROC-7/8; 05 §2d REG-04 |

### Touchpoints
| Node | Decision-log id | Source {file, locator} |
|---|---|---|
| T-ER1 | carry REG-FRM-8/REG-SYS-1; new-from-standard REG-01; reuse BM-01A | 02_certified REG-FRM-8/REG-SYS-1; 05 §2d REG-01/§2d-x BM-01A |
| T-ER2 | new-from-intent REG-02/REG-EXP-060; new-from-standard REG-03/REG-07; carry REG-PROC-6/REG-BR-2 | 05 §2d/§2f; 02_certified REG-PROC-6/REG-BR-2 |
| T-ER3 | new-from-intent REG-04 | 05 §2d REG-04 |
| T-ER4 | reuse BM-10 (REG-EXP-047/048); new-from-intent REG-09 | 05 §2d-x BM-10; §2d REG-09 |
| T-EE1 | carry REG-FRM-6/7/REG-SYS-1; reuse BM-01A | 02_certified REG-FRM-6/7/REG-SYS-1; 05 §2d-x BM-01A |
| T-EE2 | new-from-intent REG-02/REG-05/REG-08/REG-EXP-039; carry REG-PROC-3/REG-BR-4 | 05 §2d/§2f; 02_certified REG-PROC-3/REG-BR-4 |
| T-EE3 | carry REG-FRM-1/2; new-from-intent REG-02 (REG-EXP-058) | 02_certified REG-FRM-1/2; 05 §2d REG-02 |
| T-EE4 | reuse BM-10 (REG-EXP-047/048) | 05 §2d-x BM-10 |
| T-SE1 | carry REG-SYS-1; reuse BM-01A/BM-12 | 02_certified REG-SYS-1; 05 §2d-x BM-01A/BM-12 |
| T-SE2 | new-from-intent REG-EXP-029/060/REG-02; carry REG-PROC-4 (E-28/29 → G-7) | 05 §2f/§2d/§2e; 02_certified REG-PROC-4 |
| T-SE3 | reuse BM-10 (REG-EXP-047) | 05 §2d-x BM-10 |
| T-VC1 | new-from-intent REG-EXP-040; reuse BM-01A | 05 §2f REG-EXP-040; §2d-x BM-01A |
| T-VC2 | carry REG-PROC-5/REG-BR-1 (SME); reuse BM-05 (REG-EXP-031) | 02_certified REG-PROC-5/REG-BR-1; 05 §2d-x BM-05 |
| T-VC3 | reuse BM-10 (REG-EXP-047) | 05 §2d-x BM-10 |
| T-OFF1 | carry REG-PROC-7; new-from-intent REG-04 | 02_certified REG-PROC-7; 05 §2d REG-04 |
| T-OFF2 | carry REG-BR-2; new-from-standard REG-07/REG-03 | 02_certified REG-BR-2; 05 §2d REG-07/REG-03 |
| T-OFF3 | new-from-intent REG-EXP-029; carry REG-PROC-4 | 05 §2f REG-EXP-029; 02_certified REG-PROC-4 |
| T-OFF4 | carry REG-PROC-8/REG-BR-4 (SME); new-from-intent REG-EXP-039/REG-09 | 02_certified REG-PROC-8/REG-BR-4; 05 §2f/§2d |

### Capabilities
| Node | Decision-log id | Source {file, locator} |
|---|---|---|
| C_ACCOUNT | carry REG-SYS-1/REG-PROC-9/10/REG-FRM-6..9; new-from-standard REG-01; reuse BM-01A | 02_certified + 05 §2d REG-01/§2d-x BM-01A |
| C_EMPLOYER_REG | new-from-intent REG-02; new-from-standard REG-03; carry REG-PROC-2/6/REG-BR-2 | 05 §2d + 02_certified |
| C_EMPLOYEE_REG | new-from-intent REG-02/REG-EXP-039; carry REG-PROC-3/REG-BR-4/REG-FRM-1/2 | 05 §2d/§2f + 02_certified |
| C_SELFEMP_REG | new-from-intent REG-EXP-029/REG-02; carry REG-PROC-4 (E-28/29 → G-7) | 05 §2f/§2d/§2e + 02_certified |
| C_VC_REG | carry REG-PROC-5/REG-BR-1 (SME); new-from-intent REG-EXP-040; reuse BM-05 | 02_certified + 05 §2f/§2d-x |
| C_REG_APPROVAL | carry REG-PROC-7/8; new-from-intent REG-04; reuse BM-09/BM-10 | 02_certified + 05 §2d/§2d-x |
| C_REG_DATA | carry REG-DE-13..30/REG-BR-3/5; new-from-intent REG-05/REG-08; new-from-standard REG-06; reuse BM-07/BM-08 | 02_certified + 05 §2d/§2d-x |
| C_REG_DOCS | carry REG-BR-2/REG-FRM-3/4/5; new-from-standard REG-07; new-from-intent REG-09; reuse BM-02 | 02_certified + 05 §2d |

### Processes
| Node | Decision-log id | Source {file, locator} |
|---|---|---|
| P_REG_ACCOUNT | carry REG-PROC-9/10/REG-FRM-6..9/REG-SYS-1; new-from-standard REG-01; reuse BM-01A; **REG-COR-1 journey-scoped edges** | 02_certified + 05 §2d/§2d-x/§3 REG-COR-1; G-5/G-6 not asserted |
| P_ER_SUBMIT | new-from-intent REG-02/REG-EXP-060; new-from-standard REG-03/REG-07; carry REG-PROC-6/REG-BR-2 | 05 §2d/§2f + 02_certified |
| P_EE_SUBMIT | new-from-intent REG-02/REG-05/REG-08/REG-EXP-039; carry REG-PROC-3/REG-BR-4 | 05 §2d/§2f + 02_certified |
| P_EE_SELFSERVE | carry REG-FRM-1/2; new-from-intent REG-02 (REG-EXP-058) | 02_certified + 05 §2d |
| P_SE_SUBMIT | new-from-intent REG-EXP-029/060/REG-02; carry REG-PROC-4 (E-28/29 → G-7); reuse BM-12 | 05 §2f/§2d/§2e + 02_certified |
| P_SE_COMPLIANCE | new-from-intent REG-EXP-029; carry REG-PROC-4 | 05 §2f + 02_certified; REG-EXP-026 deferred |
| P_VC_SUBMIT | carry REG-PROC-5/REG-BR-1 (SME); new-from-intent REG-EXP-040; reuse BM-05 | 02_certified + 05 §2f/§2d-x |
| P_REG_CASE | new-from-intent REG-04; carry REG-PROC-7; reuse BM-09 | 05 §2d + 02_certified |
| P_REG_APPROVE | carry REG-PROC-8/REG-BR-4 (SME); new-from-intent REG-EXP-039/REG-09; reuse BM-10; **REG-COR-1 journey-scoped edges** | 02_certified + 05 §2f/§2d/§2d-x/§3 REG-COR-1 |
| P_REG_DOCVERIFY | carry REG-BR-2; new-from-standard REG-07/REG-03 (fold BM-02) | 02_certified + 05 §2d |
| P_REG_DATA_GOV | carry REG-DE-1..30/REG-BR-3/5; new-from-standard REG-06; new-from-intent REG-05/REG-08; reuse BM-07 | 02_certified + 05 §2d/§2d-x; G-2/G-3 open |

### Data entities
| Node | Decision-log id | Source {file, locator} |
|---|---|---|
| reg_person | carry REG-DE-13..24; new-from-intent REG-05/REG-08; reuse BM-07 | 02_certified REG-DE-13..24 (image-verified); 05 §2d/§2d-x |
| reg_employer | carry REG-DE-25..30; new-from-intent REG-EXP-060; reuse BM-07 | 02_certified REG-DE-25..30 (image-verified); 05 §2f/§2d-x |
| reg_identifier | carry REG-BR-4 (SME); new-from-intent REG-EXP-039 | 02_certified REG-BR-4; 05 §2f; REG-EXP-032 deferred |
| reg_refdata | carry REG-DE-1..11 (existence-only); new-from-standard REG-06 | 02_certified REG-DE-1..11; 05 §2d REG-06; G-3 open |
| reg_accessmatrix | carry REG-DE-12 (structure-only); reuse BM-08 | 02_certified REG-DE-12; 05 §2d-x BM-08; G-2 open |
| reg_document | carry REG-BR-2; new-from-standard REG-07/REG-03 | 02_certified REG-BR-2; 05 §2d; REG-EXP-011 deferred |
| reg_case | new-from-intent REG-04; carry REG-PROC-7; reuse BM-09 | 05 §2d REG-04; 02_certified REG-PROC-7 |
| reg_credential | carry REG-FRM-5 (existence-only); new-from-intent REG-09 | 02_certified REG-FRM-5; 05 §2d REG-09; G-1 open |

---

## Unresolved / routed back (NOT composed — no to-be node)

Per the standing process, `defer — *` items and un-enhanced intent rows are **not** composed. They
re-enter at the Librarian/Excavator (needs source) or via SME interview (needs SME) as scoped
re-runs, and route back to the Arbiter. **Nothing below was invented into the graph.** Where a
deferred item is *adjacent* to a composed node, the node's `desc`/`rules` explicitly flag the open
sub-claim (e.g. G-4 on REG-FRM-3/4/5, G-5 on REG-SYS-1, G-1 on the physical card) without asserting
the missing content.

### Gaps (7) — route to Librarian/Excavator, then Arbiter
| id | item | disposition | route |
|---|---|---|---|
| G-1 | `NIS Card Template.PNG` physical card layout unsourced | defer — needs source | OCR/visual-inspection re-run (adjacent to `reg_credential`/REG-09) |
| G-2 | RBAC grant cells unreadable (REG-DE-12) | defer — needs source | Open the .xlsx directly / SME reconstruct (adjacent to `reg_accessmatrix`/BM-08) |
| G-3 | 11 lookup-table row content unsampled (REG-DE-1..11) | defer — needs source | Scoped re-open of the .TXT files (adjacent to `reg_refdata`/REG-06) |
| G-4 | R400F5/F5A/F6 field content unsourced (REG-FRM-3/4/5) | defer — needs source | Source the forms (REG-SIG-005 is a lead) |
| G-5 | `esched.nis.org.gy` domain provisional (REG-SYS-1) | defer — needs source | Confirm from an authoritative NIS source |
| G-6 | Portal-screen forms have placeholder codes (REG-FRM-6..9) | defer — needs source | Obtain official codes if issuance confirmed (low priority) |
| **G-7** | **C100F1A/F200F1 cross-capability boundary (E-28/E-29)** | **defer — needs SME** | **Route to the `contributions` slice + the Weaver — NOT a registration re-run.** The two edges are carried so the link survives; final shared-entity resolution is the Weaver's. |

### Un-enhanced stakeholder intent (§2f) — ~32 rows, route to SME (or source)
Not composed as to-be nodes (business-rule / policy / architecture decisions with no benchmark):
REG-EXP-003/004/006/007/008/012/013/014 (employer approval/enforcement, 8); 009/011 (portal config,
2); **010** (form-reference list, needs source); 016/017/025 (employee legacy/migration, 3);
019/021/022/024 (employee exceptions/workflows, 4); 026/028/030 (self-employed compliance/policy, 3);
032/034/035/036/037 (VC rules, 5); 038 (acceptable-ID breakdown); 046 (Privacy Policy — go-live
blocker); 049 (multi-office data architecture); 052 (GM digital-signature legal standing); 053
(downloadable forms scope); **055** (foreign-national/illegal-entrant policy — **highest-sensitivity
item, flagged "above our pay grade"**). External signals REG-SIG-001..005 are evidentiary only (not
to-be nodes; REG-SIG-005 is a lead for G-4).

---

## Guardrail attestation
- **No new logic.** Every to-be node's content traces to a decision-log disposition (`carry` /
  `new-from-intent` / `new-from-standard`) plus a source `{file, locator}`; `defer` items are absent.
- **Cross-cutting not duplicated.** BM-01A/02/05/07/08/09/10/12/15 are reused by `trace`, shared
  systems, and steps — no registration copy of any cross-cutting capability was created. REG-03 is a
  step referencing BM-02, per the decision log's fold-in.
- **Entities keyed on official codes** (REG-DE/FRM/PROC/BR/ACT ids; NIS number via REG-BR-4),
  resolved within `to-be` only. The `reg_person`/`reg_employer` ↔ cross-cutting `insured`/`employer`
  correspondence is left for the **Weaver** (cross-capability, by official code).
- **Contradictions:** none for this slice (confirmed in §2c).
- **Validator:** PASS (0 errors, 0 warnings).
- **Structure is proposed, not decided** — see `06_structure_proposal.md`.

---

## GATE — APPROVED (architect, 2026-07-08) — SUPERSEDED by REG-COR-1 (2026-07-09)

The 2026-07-08 architect approval of S-0 through S-8 stands for structure, but is **withdrawn for
projection** because correction **REG-COR-1** (journey-scoped data edges on the shared processes
`P_REG_ACCOUNT` and `P_REG_APPROVE`) has been applied. The graph is **NOT validated for projection**
until the architect re-approves `06_structure_proposal.md` (reopened architect gate).

- **Validation result (post-correction):** PASS — 0 errors, 0 warnings.
- **Node counts (unchanged):** 5 personas · 5 journeys · 18 touchpoints · 8 capabilities ·
  11 processes · 10 systems · 8 data entities.
- **Deferred / unresolved (not composed):** 7 gaps (G-1..G-7; G-7 routes to contributions + Weaver)
  + ~32 un-enhanced §2f intent rows + 5 evidentiary external signals.

**The Projector must NOT run until the reopened architect gate in `06_structure_proposal.md` is
signed off.**
