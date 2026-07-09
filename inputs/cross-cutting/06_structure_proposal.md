GATE: APPROVED
<!-- Architect gate re-approved 2026-07-09 (chiranjeevi.velugaleti) after COR-1 amendment:
     journey-scoped data edges on P_CASE / P_SELFSERVE_STATUS approved as proposed.
     Open question dispositioned: P_SELFSERVE_STATUS contribution:R stays UNSCOPED
     (pensioner-vs-survivor visibility deferred to SME per COR-1's rule — never scope on
     guesswork); beneficiaries do not track dispute cases (disputecase J3-only confirmed);
     J1 does not read vouchers/claims (confirmed — T3 belongs to J8).
     Prior r2 structural approvals unchanged. -->

# 06 — Structure Proposal: cross-cutting (Composer → Architect)

**Agents propose — humans dispose.** Everything in `06_tobe.json` divides into two kinds of claim:
**content** (rule text, figures, definitions) which is *applied* from `05_decision_log.md` and is
not up for debate here; and **structure** (how content is grouped and connected) which is the
Composer's *proposal* and is exactly what this file asks the architect to approve, change, or reject.

`cross-cutting` has no single end-user journey the way registration or benefits will. It is mostly
legislative/foundational/org-structure content plus foundational enhancements (shared auth, MDM,
RBAC, rules-as-code, analytics, case management). The central structural judgement below is: **model
cross-cutting primarily as a reusable foundational spine of shared capabilities that the
line-of-business slices will hang off — not as a set of end-user journeys — while still using thin,
honest journeys to satisfy the schema and to anchor the genuinely user-facing enhancements.**

Please mark each choice ✅ approve / ✏️ change / ❌ reject.

---

## A. The overarching framing

**S-1. Cross-cutting = a foundational spine, expressed as two capability domains.**
The 15 capabilities are split into **"Platform foundations"** (11, mostly `reuse: core`) and
**"Statutory & governance"** (4, `reuse: country`).
*Rationale:* the platform-foundation capabilities are shared services other slices invoke and should
port across Caribbean deployments; the statutory ones encode Cap. 36:01 and vary by jurisdiction —
so the reuse split (core vs country) is the honest place for local variation to live. [ ]

**S-2. Keep thin journeys rather than omitting them.** Journeys/touchpoints are schema-required and,
more importantly, they anchor the user-facing enhancements (portal, notifications, case management).
*Rationale:* dropping journeys would hide the real user touchpoints the enhancements introduce;
seven thin persona-anchored journeys keep the graph honest without pretending cross-cutting is a
line-of-business flow. [ ]

---

## B. Personas (7)

**S-3. Seven personas: employer, insured, nisofficer, adjudicator, auditor, sysadmin, board.**
*Rationale:* covers the external contributors (employer, insured), internal operators (officer,
adjudicator, auditor), the platform owner the foundational enhancements imply (sysadmin), and the
statutory governance body (board) — the actors the decision-log content actually serves. [ ]

**S-4. Insured Person folds employed + self-employed + voluntary contributor + beneficiary into one
persona.** *Rationale:* the certified content (FRM-3/FRM-4, BEN-1..8) treats them as one contributor
lifecycle; splitting them is a line-of-business-slice concern, not cross-cutting. **Architect may
prefer to split beneficiary/pensioner out** given the life-certificate/proof-of-life themes. [✏️ CHANGE]
**Architect decision (2026-07-08): split "Beneficiary/Pensioner" into its own persona.** Stakeholder
intent (`EXP-013`) is specifically framed around pensioners — elderly, unable to sign, ad hoc
overseas WhatsApp-video life-certificate process — corroborated by `SIG-003`/`SIG-008`. This is a
distinct need, not a generic "insured person" concern; the Composer should rebuild with a
`beneficiary` persona alongside `insured`.

**S-5. Statutory roles (Commissioner, Appeal Tribunal, Medical Board — ACT-18..23) collapse into one
"Statutory Adjudicator" persona; the Board/officers/divisions/offices (ACT-1..17) become the `board`
persona plus the `orgref` data entity.** *Rationale:* these are org-structure facts, not distinct
journey-owning actors; representing them as one adjudicator persona + reference data avoids inventing
seven thin personas with no journeys. [ ]

---

## C. Journeys & touchpoint ordering (7 journeys, 20 touchpoints)

**S-6. Journey set and their persona anchoring:** J1 insured (self-service), J2 employer (register &
remit), J3 officer (administer/cases/payments), J4 adjudicator (determine & appeal), J5 auditor
(oversee/monitor), J6 board (govern the Fund), J7 sysadmin (configure the platform).
*Rationale:* one journey per persona keeps the map legible; each journey is the natural home for the
enhancements and statutory content that persona touches. [ ]

**S-7. Touchpoint ordering within journeys is proposed as a logical sequence, not an observed
as-is flow** (e.g. J1: authenticate → view statement/entitlement → check status → receive
notification; J2: authenticate → register once-only → submit contributions → reminder).
*Rationale:* cross-cutting has no single documented end-to-end flow, so `seq` reflects a sensible
interaction order the architect can reorder freely; nothing downstream depends on it being the true
current sequence. [ ]

**S-8. Authentication is a first touchpoint in both self-service journeys (T1, T5) and points at the
shared gov auth process.** *Rationale:* BM-01A is a confirmed architectural decision that every NIS
digital channel authenticates via the shared Keycloak layer — making it the entry touchpoint keeps
that constraint visible rather than buried. [ ]

**S-9. System-initiated touchpoints (T4, T8 notifications; T12 claim-ready; T15 fraud alert; T17
report-due) are emitted by processes, not triggered by users.** *Rationale:* mirrors the schema's
notification pattern; these are pushes, not user actions. [ ]

---

## D. Capability boundaries (15)

**S-10. The 11 platform-foundation capabilities are drawn one-per-enhancement-theme** (auth,
self-service, interop, MDM, RBAC, rules-as-code, notify, analytics, case, dispute, pay-data), and the
4 statutory capabilities are drawn along Cap. 36:01's own structure (Fund governance; contribution &
registration framework; benefit entitlement framework; claims determination & appeals).
*Rationale:* each capability is a noun that stands alone and is realized by ≥1 process; the statutory
split follows the Act's own division so a future SME can map a capability to a part of the statute.
**Boundary calls the architect may want to revisit:**
- C_PAYDATA merges BM-13 (payee-name standard) and BM-14 (single entitlement view) — related but
  arguably separable. [✅ APPROVE AS-IS] **Architect decision (2026-07-08): keep merged** — both are
  narrow, small data-model fixes; splitting into two capabilities adds no structural value.
- C_MDM absorbs BM-16 (baseline data-flow mapping) as a feeding process rather than its own
  capability. [✅ APPROVE AS-IS] **Architect decision (2026-07-08): keep as a feeding process, not its
  own capability** — it's a one-off discovery/documentation deliverable, not a running service.
- C_ANALYTICS carries both actuarial/fraud monitoring (BM-11) and the auditor's audit-trail access
  (EXP-024/026) — could split "audit access" into C_RBAC instead. [✏️ CHANGE] **Architect decision
  (2026-07-08): split it.** Audit-trail access (`EXP-024`, unrestricted Internal Audit access) is
  fundamentally a permissions/access-control question — move it into `C_RBAC`. Fraud/actuarial
  monitoring (`BM-11`) stays in `C_ANALYTICS`.

---

## E. Systems & data mastering (11 systems, 15 data entities)

**S-11. Data-entity `master` assignment is a PROPOSAL, not a decided fact.** Canonical/reference
entities (insured, employer, contribrates, orgref, benefitvalues) → `mdm`; operational/transactional
entities (contribution, benefit, claim, voucher) → `core`; statute → `rulesengine`; accessmatrix &
idtoken → `authgw`; auditlog → `analytics`; disputecase & medicalcert → `casemgmt`.
*Rationale:* this expresses the MDM pattern BM-07 proposes (one governed master per reference
concept), but the decision log did **not** decide where each entity is mastered — the architect must
confirm, especially the mdm-vs-core-vs-legacy-nims split during the NIMS transition. **This is the
single biggest structural assumption in the graph.** [✏️ CHANGE] **Architect decision (2026-07-08):**
canonical/reference entities (insured, employer, contribrates, orgref, benefitvalues) → master in the
**new MDM immediately** (low-risk, high-value early consolidation, exactly BM-07's target).
Operational/transactional entities (contribution, benefit, claim, voucher) → **stay mastered in
legacy `nims` during Phase 1** (per S-12: both systems will coexist), with a planned cutover to `core`
at a defined migration point rather than day one. Statute → `rulesengine`; accessmatrix/idtoken →
`authgw`; auditlog → `analytics`; disputecase/medicalcert → `casemgmt` — unchanged.

**S-12. `nims` (SYS-1) is kept as a legacy system present in to-be, but no to-be data entity is
mastered in it.** *Rationale:* EXP-014 keeps legacy NIMS through Phase-1 go-live, so the system node
belongs in the graph; but the to-be intent (EXP-011/012) is to master data in the new model, so
mastering is proposed on `mdm`/`core`. Architect may instead master transactional data in `nims`
for Phase 1. [✏️ CHANGE] **Architect decision (2026-07-08): both systems will coexist.** Master
transactional/operational entities (contribution, benefit, claim, voucher) in `nims` during Phase 1;
canonical/reference entities move to the new MDM immediately (see revised S-11). Plan a defined
cutover point for transactional data later rather than assuming a day-one full migration.

**S-13. Two channel systems (`portal`, `officeapp`) rather than one.** *Rationale:* external
self-service and internal officer work are distinct channels; keeping them separate also carries the
BM-12 assisted-digital/offline-parity constraint (in-person office service preserved). [ ]

---

## F. Enhancement-representation choices

**S-14. BM-12 (assisted-digital / offline parity) is represented as a channel-design constraint, not
a capability or process.** *Rationale:* the decision log itself calls BM-12 "a design constraint on
BM-01/02/09, not a system itself" — so it lives as the dual-channel structure (portal + officeapp)
and the officer journey J3, not as its own node. Architect may prefer an explicit capability to make
it more visible. [ ]

**S-15. BM-16 (baseline data-flow mapping) is an independent process `P_ARCH_BASELINE` under C_MDM,
not a runtime capability.** *Rationale:* it is a discovery/documentation deliverable that feeds the
target-state model; modelling it as an independent (scheduled/one-off) process keeps it in the graph
without implying it is a running service. [ ]

**S-16. Contradiction C-4 is represented as two co-located but distinct rules inside
`P_ADJUDICATE_APPEAL`** — a `policy` rule for the statutory 14-day text (BR-56) and an `eligibility`
rule for the operative 1-month practice (FRM-35), each cross-referencing C-4.
*Rationale:* honours the surfaced-not-merged guardrail and the human disposition (operate on 1 month;
keep 14 days as the certified law) while making the divergence impossible to miss and tagging it as
the BM-05 flagship. The architect should confirm this dual representation is acceptable rather than
collapsing to one figure. [✅ APPROVED AS-IS — 2026-07-08]

**S-17. Statutory operative rules (`BR-*`) are carried as typed `rules` inside the four statutory
processes, at the decision log's group granularity, with a representative-but-faithful selection of
figures** (e.g. the actual penalty amounts, pension %/caps, deadlines) rather than all 94 rules as
separate nodes. *Rationale:* the map schema expresses business logic as process/step rules, not as
standalone rule nodes; representing every one of the ~94 BR rules individually would bloat the graph
without adding structural information — the full set is enumerated and traced in `01_asis.md` /
`02_certified.md` and can be expanded per rule on request. **The architect should confirm this
granularity is acceptable, or direct which additional rules to surface explicitly.**
[✅ APPROVED AS-IS — 2026-07-08]

---

## G. What is deliberately NOT here (and why)

- **Deferred items (36)** — 9 gaps, BM-03/BM-04, and 25 intent-routing rows — are NOT composed;
  they re-enter at the Librarian/Excavator or need an SME. Composing them would be inventing content.
- **Dropped item (1)** — BM-06 excluded per the human `drop` decision.
- **Data-entity re-typing (gap-15)** — the decision log explicitly deferred FRM re-typing to this
  architect gate; only FRM-35 was re-expressed (as the C-4 operative rule). The architect should
  decide whether FRM-32/36/37/41/44/46 become BusinessRule/Reference nodes in a rebuild.

---

## Architect sign-off

- [ ] Approved as-is
- [x] **Approved with changes (2026-07-08)** — S-4 (split beneficiary/pensioner persona), S-10
  (split audit-trail access into C_RBAC; C_PAYDATA and C_MDM/BM-16 grouping approved as-is), S-11
  (revised data-mastering strategy: canonical/reference → MDM now, transactional → stays in legacy
  `nims` through Phase 1), S-12 (confirmed dual-system coexistence). S-16 and S-17 approved as-is.
  **The Composer must rebuild `06_tobe.json`/`06_tobe.md` from the decision log reflecting these
  changes — do not hand-edit the JSON.**
- [ ] Rejected

**GATE STATUS: Architect decisions recorded. Awaiting Composer rebuild before this graph is approved
for projection.**

---

## AS-BUILT — Composer rebuild r2 complete (2026-07-08)

The Composer has rebuilt `06_tobe.json` / `06_tobe.md` from `05_decision_log.md` (no hand-edits to
the JSON), applying every architect decision above. The architect's sign-off record above is
preserved unchanged. This section records how each choice was realized so the architect can confirm
the rebuild matches the approved changes. **Validation: PASS (exit 0, no errors, no warnings).**

| S-# | Architect decision | As-built in rebuild r2 | Status |
|---|---|---|---|
| S-1 | Spine = two capability domains (Platform foundations / Statutory & governance) | Unchanged — 11 + 4 capabilities across the two domains | as approved |
| S-2 | Keep thin journeys | Unchanged — now **8** thin persona-anchored journeys (was 7; +J8) | as approved |
| S-3 | Persona set | Now **8** personas — the base 7 **plus `beneficiary`** (see S-4) | as approved |
| **S-4** | **Split beneficiary/pensioner out** | Added `beneficiary` (Beneficiary / Pensioner) persona + journey **J8** (auth T21 → entitlement view T22 → claim/voucher status T3 → deadline/status notification T4). `insured` renamed to **Insured Contributor** and J1 narrowed to the contribution record/statements. BEN-1..8 (as recipient) and BM-14 anchor to `beneficiary`; EXP-013/SIG-003/SIG-008 pensioner proof-of-life recorded as the persona driver (biometric mechanism BM-03 stays deferred). | **CHANGE applied** |
| S-5 | Statutory roles → one adjudicator persona + orgref | Unchanged | as approved |
| S-6..S-9 | Journey anchoring, touchpoint ordering, auth-first, system-initiated pushes | Unchanged in principle; extended to J8 (auth-first T21; system push T4 emitted by P_NOTIFY) | as approved |
| **S-10** | **Move audit-trail access to C_RBAC; analytics keeps only BM-11; C_PAYDATA & C_MDM/BM-16 as-is** | EXP-024/026 audit-access policy rule moved from `P_ANALYTICS`→`P_RBAC`; `C_RBAC` renamed scope to include audit-access governance; `C_ANALYTICS`/`P_ANALYTICS` keep only the BM-11 fraud/actuarial monitoring + anomaly alert. T14/T20 descriptions updated. C_PAYDATA (BM-13+BM-14) and C_MDM (BM-16 feeding process) left exactly as first built. | **CHANGE applied** |
| **S-11** | **Revised mastering: reference→MDM now, transactional→NIMS Phase 1** | `insured, employer, contribrates, orgref, benefitvalues` → `mdm`. `contribution, benefit, claim, voucher` → `nims` (was `core`). `statute`→`rulesengine`; `accessmatrix`/`idtoken`→`authgw`; `auditlog`→`analytics`; `disputecase`/`medicalcert`→`casemgmt` unchanged. | **CHANGE applied** |
| **S-12** | **NIMS coexistence — active Phase-1 master** | `nims` system label updated to "Phase-1 master for transactional data"; it now masters the four transactional entities (per S-11), not an empty legacy node. | **CHANGE applied** |
| S-13 | Two channel systems (portal + officeapp) | Unchanged | as approved |
| S-14 | BM-12 as channel-design constraint | Unchanged | as approved |
| S-15 | BM-16 as independent process P_ARCH_BASELINE under C_MDM | Unchanged | as approved |
| **S-16** | C-4 dual-rule inside P_ADJUDICATE_APPEAL | Unchanged — both BR-56 (statutory) and FRM-35 (operative) present as distinct rules | **approved as-is** |
| **S-17** | Representative BR-* rule granularity | Unchanged | **approved as-is** |

**Node-count delta:** personas 7→8, journeys 7→8, touchpoints 20→22, capabilities 15 (unchanged),
processes 17 (unchanged), systems 11 (unchanged), data entities 15 (4 masters moved core→nims).
Total schema nodes 92→96; typed rules 37 (one audit-access rule relocated P_ANALYTICS→P_RBAC, net
unchanged).

**Open structural item — deferred (architect decision, 2026-07-08):** broader `FRM-*` re-typing
(gap-15 candidates FRM-32/36/37/41/44/46 → BusinessRule/Reference) is **deferred to the relevant
line-of-business capability slices** (registration for VC-eligibility forms; benefits for
benefit-calc forms), not resolved here. Rationale: these forms' correct re-typing depends on domain
context that only exists once those capabilities' own Excavator/Composer passes run — cross-cutting
forcing a re-typing now would mean guessing at capability boundaries prematurely. Each relevant
Excavator should pick this up when it reaches the forms in question (already logged as gap-15 in
`02_gap_ledger.md`); no action needed in `06_tobe.json` for this capability.

**GATE: APPROVED (architect, 2026-07-08).** Rebuild r2 confirmed to match every recorded decision
(S-4/S-10/S-11/S-12 changes; S-16/S-17 as-is). The FRM-* re-typing item above is formally deferred to
the relevant future capability slices, not left as an unresolved blocker. `06_tobe.json` is validated
and approved for projection. The Projector may now run for `cross-cutting`.


---

## Amendment — COR-1 (2026-07-09) · journey-scoped data edges (Composer proposal, architect to dispose)

**The `GATE: APPROVED (architect, 2026-07-08)` recorded in the AS-BUILT section above is SUPERSEDED
for the two amended processes.** Scoped correction **COR-1** (`05_decision_log.md` §3, HUMAN
DECISION: APPROVED 2026-07-09) mirrors registration REG-COR-1: give the shared processes
journey-scoped data edges so per-journey traversal (map highlight, agent-derived BRD scope) yields
journey-accurate data reach. The data contract now allows one entity to appear as several edges with
different `ops` and `journeys` (`{ "e":…, "ops":"…", "journeys":["J…"] }`; omitted = all journeys).
**Data edges only were changed — no rule content, nodes, touchpoints, journeys, descriptions or other
provenance.** build.py re-validated: PASS, exit 0, 0 errors.

### Shared-process sweep (processes triggered by touchpoints of more than one journey)
Trigger analysis of all 17 processes confirms exactly four shared processes; no others were missed
(every remaining process is triggered by touchpoints of a single journey, or is `kind: independent`
and reached by no journey traversal — so none need scoping):

| process | journeys reached | trigger touchpoints | scoping decision |
|---|---|---|---|
| `P_AUTH` | J1 / J2 / J8 | T1, T5, T21 | **NOT scoped** — touches `idtoken` only; journey-independent. |
| `P_ENTITLEMENT_VIEW` | J3 / J8 | T11, T22 | **NOT scoped** — both journeys legitimately view the same entitlement position (`benefit`/`voucher`/`claim`, all R); certified facts give no basis to differentiate. |
| `P_CASE` | J3 / J8 | T9, T3 | **SCOPED** (see below). |
| `P_SELFSERVE_STATUS` | J1 / J8 | T2, T22 | **SCOPED + one edge deliberately left UNSCOPED** (see below). |

### Edges SCOPED (grounded in certified facts / recorded intent)

**`P_CASE` (`C_CASE`) — claim/appeal case management**
- `claim` split into **`{ops:CRU, journeys:["J3"]}`** + **`{ops:R, journeys:["J8"]}`**.
  *Grounding:* J3 (NIS Officer, T9 "Work case & status queue") works the case — creates/updates claim
  records (BM-09 / EXP-003; SIG-006/007 the stuck-case failure mode). J8 (Beneficiary, T3 "Check
  claim, voucher & query status") only tracks their own claim status — read-only (EXP-056).
- `disputecase` scoped to **`["J3"]`** (was unscoped R).
  *Grounding:* the data-correction / dispute workflow (`disputecase` = wrong NIS number, employer
  cessation, de-dup) is an officer function (J3; the dedicated `P_DISPUTE` is J3-only via T10). The
  beneficiary self-service touchpoints (T3, T22) track claim / voucher / **query** status — where the
  EXP-056 "query" is an outstanding information request on a claim, **not** a formal dispute case.
  No certified fact or recorded intent has beneficiaries tracking dispute/appeal-case status, so J8 is
  not placed on `disputecase`.

**`P_SELFSERVE_STATUS` (`C_SELFSERVICE`) — serve record/statement/status online**
- `voucher` scoped to **`["J8"]`** and `claim` scoped to **`["J8"]`** (both were unscoped R).
  *Grounding:* J1 (Insured Contributor) reaches this process only via T2 "View contribution statement
  & gaps" — a contribution-only view (EXP-006). The benefit-side entities `voucher` and `claim` are
  served to the beneficiary via T22 "View benefit entitlement position" (EXP-055/056); J1 has no
  touchpoint that reads a voucher or a claim, so those edges are not J1's.

### Edge deliberately LEFT UNSCOPED (open question for the architect / SME)

**`P_SELFSERVE_STATUS` · `contribution:R` — left UNSCOPED (applies to all journeys).**
J1 (Insured Contributor) definitely reads contributions (T2 / EXP-006). The reach into **J8** is
**persona-ambiguous**: legitimate for a **pensioner** viewing their own contribution history, but
absent for a **survivor-beneficiary** who never contributed. The certified facts and recorded intent
are **silent** on whether the beneficiary/pensioner self-service view should expose contribution
history. Per COR-1's disposition — *where the facts are silent, leave the edge unscoped and flag it;
never scope on guesswork* — the edge is left unscoped (so J8 retains the position rather than having
access silently removed) and raised here.

> **OPEN QUESTION for the architect / SME:** Should the beneficiary/pensioner self-service view
> (J8) expose the member's own **contribution history** (`contribution:R`)? If **yes for pensioners
> only**, the persona split (pensioner vs survivor-beneficiary) may need to surface in the journey
> model before this edge can be scoped accurately. Until decided, `contribution:R` stays unscoped
> (reaches all journeys, including J8).

### What did NOT change
`P_AUTH` and `P_ENTITLEMENT_VIEW` (both genuinely shared) were left entirely unscoped per the COR-1
analysis. No other process was touched. No rule, node, touchpoint, journey, description or existing
`prov` entry was altered — each amended process only had one `prov` entry **appended** citing
`§3 COR-1`.

---

## GATE — AWAITING HUMAN REVIEW (architect)

**Owner: human architect. This graph is NOT validated for projection until this gate is signed off.**
The prior architect approval (2026-07-08, r2) is superseded for the two amended processes by COR-1;
the Projector must not run until the architect re-approves this amended structure proposal.

Please check:
1. **`P_CASE` claim split** — `claim:CRU→[J3]` (officer works case) + `claim:R→[J8]` (beneficiary
   tracks own status). Correct read/write reach per journey?
2. **`P_CASE` `disputecase:R→[J3]`** — confirm beneficiaries (J8) do **not** track dispute/appeal-case
   status in scope, i.e. the EXP-056 "query" is a claim query, not a dispute case.
3. **`P_SELFSERVE_STATUS` `voucher:R→[J8]` and `claim:R→[J8]`** — confirm the insured-contributor
   journey (J1) legitimately does not read vouchers/claims.
4. **OPEN QUESTION — `P_SELFSERVE_STATUS` `contribution:R` left UNSCOPED:** decide whether J8
   (beneficiary/pensioner) should see contribution history. This is the one edge the facts could not
   resolve; an SME/architect decision is needed before it can be scoped (or confirmed to stay
   unscoped).
5. **`P_AUTH` and `P_ENTITLEMENT_VIEW` left unscoped** — confirm no scoping is warranted.

On approval, the Projector re-runs for `cross-cutting` producing **map + BRD only** (standing scope);
the existing `07_backlog.md` / `07_prds/` from the prior run stay as-is.
