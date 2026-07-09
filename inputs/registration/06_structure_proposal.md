GATE: APPROVED
<!-- Architect gate re-approved 2026-07-09 (chiranjeevi.velugaleti) after REG-COR-1 amendment:
     journey-scoped data edges on P_REG_ACCOUNT / P_REG_APPROVE approved as proposed, including
     the judgment calls (P_REG_APPROVE keeps J-OFF on both entities; P_REG_DATA_GOV and
     P_REG_CASE left unscoped). Prior approval of S-0..S-n structure unchanged. -->

# 06 — Structure Proposal: Registration (Composer → Architect gate)

**Agents propose — humans dispose.** Rule *content* in `06_tobe.json` is APPLIED from the approved
decision log and is not up for debate here. This file lists every **structural** choice the Composer
made — choices that are *not* facts from the decision log — so a human **architect** can **approve,
change, or reject** each one before the graph is treated as validated and the Projector runs.

Legend for your decision column: **A** = approve · **C** = change (note the change) · **R** = reject.

---

## S-0 — Overarching stance: registration is a line-of-business slice that REUSES the cross-cutting spine

**Choice.** Unlike cross-cutting (a foundational spine with thin journeys), registration is modelled
with **five real end-user journeys** and genuine touchpoints, but it does **not** re-model any
cross-cutting foundational capability. Authentication (BM-01A), once-only interoperability (BM-02),
rules-as-code (BM-05), MDM (BM-07), RBAC (BM-08), case management (BM-09), notifications (BM-10),
offline parity (BM-12) and dispute (BM-15) are **reused** — referenced by `trace`, by shared systems
in the `systems` map, and at the **step** level inside registration processes — never copied as
registration capabilities.
**Rationale.** The decision log (§2d-x) folds these findings into already-decided cross-cutting rows;
duplicating them would double-count decisions the human already made cross-cuttingly and would break
the Weaver's single-source-of-truth for the spine.
**Architect decision (A/C/R): ____**

---

## S-1 — Persona set (5)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-1a | Split the four **external registrant** personas — Employer, Employed Person, Self-Employed, Voluntary Contributor — rather than one "applicant". | Each has a materially different flow (different forms, approval routing, eligibility), certified as distinct actors REG-ACT-1..4. | ____ |
| S-1b | Collapse the **internal approval hierarchy** (Inspector s.31, Senior Inspector, Chief Inspector/Office Mgr/Supervisor, Records Officer, Records Section, Supervisor-Registration, Dispatch Clerk, and GM-for-VC) into ONE `regofficer` persona, with the specific roles preserved as step actors / rule text. | Keeps the persona layer readable; the role granularity lives in `REG-PROC-7` content and step actors, not in persona proliferation. | ____ |
| S-1c | The Voluntary Contributor persona is scoped as an **existing NIS-number holder** (not a new registrant). | REG-EXP-040 firm rule: VC option only for existing holders. | ____ |

**Alternative if you reject S-1b:** model Inspector, Records Officer and GM as separate personas
(adds 2 personas). Note the cross-cutting graph used a single `nisofficer` persona precedent.

---

## S-2 — Journey set & boundaries (5)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-2a | One journey **per external persona** (J-ER, J-EE, J-SE, J-VC) plus one **internal** journey (J-OFF). | Matches the launch guidance for a genuine LoB slice; each external registration type is a real, distinct user journey. | ____ |
| S-2b | The **officer approval** work is a **separate journey (J-OFF)**, not touchpoints appended to each external journey. | Approval/issuance is one shared back-office process across all four registrant types; modelling it once (J-OFF) avoids repeating REG-PROC-7/8 in four journeys. | ____ |
| S-2c | **No separate "downstream self-service" journey** — replacement-card / change-of-name (REG-FRM-1/2) is a touchpoint (T-EE3) inside J-EE. | These are post-registration insured-person actions (REG-EXP-058), naturally part of the employed-person journey rather than a sixth journey. | ____ |

**Alternative:** a distinct "Manage my NIS record" self-service journey could hold T-EE3 (and future
change-of-address, etc.). Flagged because it may grow post-registration.

---

## S-3 — Touchpoint ordering (18)

| Journey | Proposed order | Rationale | A/C/R |
|---|---|---|---|
| J-ER | 1 create account → 2 submit registration → 3 track status → 4 status/number notification | Account exists today (as-is); REG-02 adds submit; REG-04 adds tracking; BM-10 notifies. | ____ |
| J-EE | 1 create account → 2 submit & generate NIS number → 3 downstream self-service → 4 notification | Same spine; self-service (T-EE3) placed after registration since it presupposes a registered person. | ____ |
| J-SE | 1 create account → 2 submit (compliance-first) → 3 notification | Compliance-first sequencing (REG-EXP-029) is carried inside T-SE2/J-OFF, not as a separate applicant touchpoint. | ____ |
| J-VC | 1 sign in (existing holder) → 2 submit & eligibility check → 3 notification | REG-EXP-040 places VC entry behind an existing-holder sign-in, not account creation. | ____ |
| J-OFF | 1 work queue & route → 2 verify documents → 3 assess SE compliance → 4 approve/generate/issue | Mirrors REG-PROC-7 routing then REG-PROC-8 issuance; doc-verify and SE-compliance are distinct gates. | ____ |

**Note (inferred edges E-42/E-47/E-48/E-49).** The decision log flags four review edges as
*inferred, not source-stated*: portal "presupposes-completion-of" ordering (E-42/E-47) and
portal-key ↔ legacy-key identity bridges (E-48/E-49). The **account-before-submit ordering** (S-3,
seq 1 → 2 in every journey) and the **portal-account ↔ legacy-record identity** (reflected in
`reg_person`/`reg_employer` mastering) rest partly on those inferences. They are carried but marked
inferred — **please confirm the ordering and the identity bridge are acceptable as inferences.**
**Architect decision (A/C/R): ____**

---

## S-4 — Capability set & boundaries (8)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-4a | Six **line-of-business** capabilities: `C_ACCOUNT`, `C_EMPLOYER_REG`, `C_EMPLOYEE_REG`, `C_SELFEMP_REG`, `C_VC_REG`, `C_REG_APPROVAL` (domain *Registration — line of business*). | One capability per registrant type + a shared approval/issuance capability; matches the journey shape. | ____ |
| S-4b | Two **data/document** capabilities: `C_REG_DATA` (data model, capture validation, reference data) and `C_REG_DOCS` (document verification & credentials) (domain *Registration data & documents*). | REG-05/06/08 (data) and REG-BR-2/REG-07/REG-09 (documents) are cross-persona concerns better modelled as their own capabilities than scattered across the four registrant capabilities. | ____ |
| S-4c | **`C_ACCOUNT` is a registration capability, but authentication inside it is a reused cross-cutting service** (BM-01A) via an `authgw` step, not a registration `C_AUTH`. | Account creation (REG-SYS-1) is registration-owned; the login layer is not. | ____ |
| S-4d | **No** `C_REG_AUTH`, `C_REG_RBAC`, `C_REG_RULES`, `C_REG_NOTIFY`, `C_REG_INTEROP`, `C_REG_MDM`, `C_REG_DISPUTE` capabilities. | These would duplicate cross-cutting C_AUTH/C_RBAC/C_RULES/C_NOTIFY/C_INTEROP/C_MDM/C_DISPUTE. Reused instead (S-0). | ____ |

**Alternative if you reject S-4b:** fold `C_REG_DATA`/`C_REG_DOCS` content into each registrant
capability (fewer capabilities, but the 18-schema data model and doc-verification get repeated).

---

## S-5 — How the cross-cutting spine is referenced (reuse mechanism)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-5a | **REG-03 is a step** (`P_ER_SUBMIT` / `P_REG_DOCVERIFY`, system `interop`) that references **BM-02**, not an independent capability node. | Explicit decision-log instruction (§2d, "fold into BM-02"). | ____ |
| S-5b | **REG-DE-12** (RBAC matrix) is a **data entity** (`reg_accessmatrix`, master `authgw`) that folds into **BM-08**; grant cells NOT asserted (G-2). | Carries the certified structure without inventing access-control facts. | ____ |
| S-5c | **REG-BR-1 automation** is a step (`P_VC_SUBMIT`, system `rulesengine`) referencing **BM-05**; the eligibility *rule itself* is carried (SME-certified). | Rule content carried; automation is the cross-cutting rules engine. | ____ |
| S-5d | **Per-stage notifications** (REG-EXP-047/048) are **system-initiated touchpoints** (T-ER4/EE4/SE3/VC3) **emitted by `P_REG_APPROVE`**, referencing **BM-10**. | Reuses the notification hub; keeps registration status visible without a registration notification service. | ____ |
| S-5e | **Remote/hinterland access** (REG-EXP-027/056) is a **policy rule** on `P_SE_SUBMIT` referencing **BM-12**, not a registration channel. | Reuse of the assisted-digital/offline-parity design. | ____ |
| S-5f | Shared systems (`authgw`, `interop`, `mdm`, `casemgmt`, `notify`, `rulesengine`) appear in registration's `systems` map so processes/steps can bind to them. | The map data contract is validated per-capability; the systems must be present locally for referential integrity. Names carry a "reused from cross-cutting BM-xx" tag. | ____ |

---

## S-6 — Data mastering (where registration entities live)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-6a | `reg_person` and `reg_employer` master in **`mdm`** (not `nims`), noted as corresponding to cross-cutting `insured`/`employer`. | Consistent with the approved cross-cutting decision S-11 (reference/master entities master in MDM immediately). The Weaver resolves the shared entity by official code. | ____ |
| S-6b | `reg_identifier`, `reg_refdata` master in **`mdm`**; `reg_accessmatrix` in **`authgw`**; `reg_document`, `reg_credential` in **`core`**; `reg_case` in **`casemgmt`**. | Reference/identifier data → MDM; access policy → auth layer; documents/credentials → registration core; cases → shared case platform. | ____ |
| S-6c | The 18 legacy `IP_*`/`ER_*` schemas (REG-DE-13..30) are **folded into two aggregate entities** (`reg_person` = 12 IP tables, `reg_employer` = 6 ER tables) with the constituent tables + field counts in `desc`, rather than 18 separate data-entity nodes. | Keeps the L6 layer legible while preserving the field-for-field carry provenance; mirrors how cross-cutting folded DE-1..18 into `insured`/`employer`. | ____ |

**Alternative if you reject S-6a:** master `reg_person`/`reg_employer` in `nims` (the honest as-is
system of record, since the schemas literally live in NIMS today). This would create a deliberate
**Weaver conflict** with cross-cutting's MDM-mastered `insured`/`employer` for the human to resolve
at the global gate. The Composer chose consistency (S-6a) over surfacing that conflict — flag if you
prefer the conflict surfaced.

---

## S-7 — Process granularity (11)

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-7a | **One shared `P_REG_ACCOUNT`** process triggered by all four external "create account / sign in" touchpoints, rather than four per-persona account processes. | Account creation is the same REG-SYS-1 flow for IP and ER; avoids four near-identical processes. | ____ |
| S-7b | **Self-employed compliance is its own process** (`P_SE_COMPLIANCE`), separate from `P_SE_SUBMIT` and `P_REG_APPROVE`. | REG-EXP-029 (compliance-before-number) is a firm sequencing rule that deserves an explicit process gate. | ____ |
| S-7c | **Case-tracking (`P_REG_CASE`) is separate from approval/issuance (`P_REG_APPROVE`).** | Tracking (REG-04, reused BM-09) is a distinct concern from the statutory routing + number generation + issuance (REG-PROC-7/8, REG-BR-4). | ____ |
| S-7d | **`P_REG_DATA_GOV` is `kind: independent`** (governance/config), while capture-time validation *rules* (REG-05/08) are ALSO embedded in the submit processes. | Reference-data governance is scheduled/independent; the enforcement of validation happens at capture — both places cite REG-05. | ____ |

---

## S-8 — What was deliberately NOT structured into the graph

| # | Choice | Rationale | A/C/R |
|---|---|---|---|
| S-8a | The persona-specific approval-chain designs (REG-EXP-061/062/063: 2-tier employee, 5/3-tier Georgetown/local, GM-sole VC) are **NOT** composed as firm rules — only the certified as-is chain (REG-PROC-7) is, with REG-04 instrumenting it. | 061/062/063 are proposed intent that *corroborates* REG-04 (case-tracking) but were not dispositioned as firm to-be rules; composing them would be inventing decided design. | ____ |
| S-8b | **G-7** (C100F1A/F200F1 boundary) is carried as edges/notes only and explicitly **routed to the contributions slice + Weaver**, not resolved in registration. | Decision-log §2e: cross-capability boundary, not a registration re-run. | ____ |
| S-8c | All `defer` gaps (G-1..G-6) and ~32 un-enhanced §2f intent rows are **absent** from the graph; adjacent nodes flag the open sub-claim in `desc` without asserting content. | No new logic; deferred items re-enter upstream. REG-EXP-055 (foreign nationals) is flagged as the highest-sensitivity omission. | ____ |

---

## Summary for sign-off

- **Validation:** PASS — 0 errors, 0 warnings.
- **Counts:** 5 personas · 5 journeys · 18 touchpoints · 8 capabilities · 11 processes · 10 systems ·
  8 data entities.
- **Deferred / unresolved (not composed):** 7 gaps + ~32 §2f intent rows + 5 evidentiary signals.
- **Load-bearing structural calls to weigh first:** S-0 (reuse-not-remodel), S-1b (single officer
  persona), S-3 note (inferred ordering/identity edges), S-4d (no duplicate spine capabilities),
  S-6a (MDM vs NIMS mastering — consistency vs surfaced Weaver conflict).

**Until this file is signed off, `06_tobe.json` is NOT validated for projection.** On approval (or
`GATE: APPROVED` at the top), the Projector may run for `registration`.

## Architect sign-off (2026-07-08)

**Approved as-is — all S-0 through S-8 choices accepted**, including S-6a (MDM mastering for
`reg_person`/`reg_employer`, consistent with the cross-cutting precedent, no Weaver conflict
surfaced). The inferred touchpoint-ordering/identity edges noted in S-3 are accepted as reasonable
inferences. `06_tobe.json` is approved for projection.

---

## Amendment — REG-COR-1 (2026-07-09)

**This amendment supersedes the 2026-07-08 architect approval for projection purposes.** It applies
decision-log correction **REG-COR-1** (`05_decision_log.md` §3): the map contract now supports an
optional `journeys` qualifier on process data edges (`{ "e", "ops", "journeys":[...] }`), and shared
processes whose data touch depends on the invoking journey must have their edges scoped so that
per-journey traversal (map highlight, agent-derived BRD/PRD scope) yields journey-accurate data
reach. **No rule content, node set, touchpoint, journey, description, or other provenance changed —
only data-edge `journeys` qualifiers were added, plus a `prov` entry citing §3 REG-COR-1 on each
qualified process.**

### What was qualified

| Process | Trigger / reach | Edge | Journey list | Why |
|---|---|---|---|---|
| **P_REG_ACCOUNT** (shared — triggered by T-ER1/J-ER, T-EE1/J-EE, T-SE1/J-SE, T-VC1/J-VC) | 4 journeys | `reg_person` (CR) | `["J-EE","J-SE","J-VC"]` | The person record is created only on the person journeys. Self-employed applicants use the **insured-person** portal account screen (Self-Employed Y/N flag, REG-SYS-1) — person-side, not employer-side (REG-DE-19/20 `IP_SELF_EMPLOYED*` key on `SSN*`, no `ER_*` FK). |
| | | `reg_employer` (CR) | `["J-ER"]` | The employer record is created only on the employer journey. This removes the incorrect transitive reach of J-EE/J-SE/J-VC to `reg_employer` through the shared account process. |
| **P_REG_APPROVE** (triggered by T-OFF4/J-OFF; **emits** T-ER4/J-ER, T-EE4/J-EE, T-SE3/J-SE, T-VC3/J-VC — so all five journeys reach it via emit-back traversal) | 5 journeys | `reg_person` (RU) | `["J-EE","J-SE","J-VC","J-OFF"]` | Officer approval updates a person record for the three person journeys; the officer journey (J-OFF) legitimately touches person records too, so J-OFF is retained. J-ER (employer registration) does not touch a person record. |
| | | `reg_employer` (RU) | `["J-ER","J-OFF"]` | Officer approval updates an employer record for the employer journey; J-OFF legitimately touches employer records, so J-OFF is retained. Person journeys J-EE/J-SE/J-VC do not touch an employer record — this is the edge that previously leaked `reg_employer` into J-SE's closure via the emit-back path. |

**Left unscoped on P_REG_APPROVE (deliberate):** `reg_identifier` (CRU — every journey is issued a
number: NIS number for persons, Employer Registration Number for J-ER), `reg_credential` (CR — a
card/certificate is issued in every journey), and `reg_case` (RU — every journey has a case). These
touches are genuinely journey-independent, so the "all journeys" default is correct.

### Judgment call on P_REG_APPROVE (architect to review)

The officer journey (J-OFF) legitimately touches **both** person and employer records, so its edges
could have stayed fully unscoped. Instead I **retained J-OFF on both `reg_person` and `reg_employer`
but excluded the journeys that do not concern each entity** (J-ER off `reg_person`; J-EE/J-SE/J-VC
off `reg_employer`). This keeps the officer's own node view complete while making the *emit-back*
per-journey traversal accurate — e.g. J-SE now reaches `reg_person` (its own record) through the
emitted notification path but no longer reaches `reg_employer`. The alternative (leave P_REG_APPROVE
fully unscoped) would keep the J-SE→`reg_employer` false reach the correction exists to remove.

### Swept but deliberately left UNSCOPED

| Process | Reason not scoped |
|---|---|
| **P_REG_CASE** (shared — T-ER3/J-ER + T-OFF1/J-OFF) | Its only data edge is `reg_case`, which is relevant to both invoking journeys equally; there is no journey-dependent entity split, and the person journeys never trigger it, so no false reach exists. |
| **P_REG_DATA_GOV** (`kind: independent`; reads `reg_person` R + `reg_employer` R + `reg_refdata` CRUD) | This is the reference-data **governance** process flagged in REG-COR-1's sweep. Its dual read of person and employer records is genuine cross-entity governance that does **not** depend on any invoking journey, and as an *independent* (scheduled) process it is not reached by any journey's trigger/emit traversal. Scoping it would have no traversal effect and would misrepresent journey-agnostic governance as journey-specific. **Flagged for architect confirmation.** |
| P_ER_SUBMIT, P_EE_SUBMIT, P_EE_SELFSERVE, P_SE_SUBMIT, P_SE_COMPLIANCE, P_VC_SUBMIT, P_REG_DOCVERIFY | Genuinely journey-specific — each is triggered by exactly one journey's touchpoint, so no cross-journey leak is possible. Left untouched per REG-COR-1's instruction to leave journey-specific processes alone. |

---

## GATE — AWAITING HUMAN REVIEW (architect)

**Owner: human architect.** The graph is **NOT validated for projection** until this reopened gate
is signed off (the 2026-07-08 approval is superseded by REG-COR-1). Please check:

1. **Each scoped edge's journey list against the certified facts:**
   - `P_REG_ACCOUNT.reg_person` = `["J-EE","J-SE","J-VC"]` and `.reg_employer` = `["J-ER"]` — confirm
     against REG-DE-19/20 (SE keys on `SSN*`, no `ER_*` FK), REG-PROC-4 (R400F4A → person-side), and
     REG-SYS-1 (SE uses the insured-person account screen, Self-Employed Y/N flag).
   - `P_REG_APPROVE.reg_person` = `["J-EE","J-SE","J-VC","J-OFF"]` and `.reg_employer` =
     `["J-ER","J-OFF"]` — confirm the officer-journey retention judgment call above is correct.
2. **J-SE's transitive closure no longer includes `reg_employer`** — verify SE registration reaches
   only the person side (`reg_person`, `reg_identifier`, `reg_credential`, `reg_case`,
   `reg_document`) via P_REG_ACCOUNT, P_SE_SUBMIT, P_SE_COMPLIANCE and the emitted T-SE3.
3. **J-ER and J-OFF still reach `reg_employer`** — J-ER via P_REG_ACCOUNT + P_ER_SUBMIT + emit-back
   from P_REG_APPROVE; J-OFF via P_REG_APPROVE.
4. **The P_REG_DATA_GOV unscoped decision** (governance reads both person and employer; left
   journey-agnostic) — confirm you agree it should not be journey-scoped.

**Validation (post-correction):** PASS — 0 errors, 0 warnings (build.py, run to a scratch path; the
Projector re-runs only after this gate). **Node counts unchanged:** 5 personas · 5 journeys · 18
touchpoints · 8 capabilities · 11 processes · 10 systems · 8 data entities. **Deferred / unresolved
(not composed), unchanged:** 7 gaps (G-1..G-7) + ~32 un-enhanced §2f intent rows + 5 evidentiary
external signals.

**Do not run the Projector until this file carries a fresh `GATE: APPROVED`.**
