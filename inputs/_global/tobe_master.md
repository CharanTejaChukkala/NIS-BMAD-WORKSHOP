# Unified to-be master graph — canonical entity registry & cross-capability links

**Weaver run — once, globally.** Woven from all seven architect-approved `06_tobe.json`
(each carries `GATE: APPROVED` on its `06_structure_proposal.md`, verified before weaving):
`cross-cutting`, `registration`, `benefits`, `contributions`, `compliance`, `debt-management`,
`refunds-appeals`.

**Method — merge and link only, invent no logic.** Every slice's approved graph is carried
intact and **namespaced by capability** (`cc:`, `reg:`, `ben:`, `con:`, `comp:`, `dm:`, `ra:`)
so nothing collides and each node's origin is explicit in its id. Shared platform systems are
merged into one registry. Two shared master entities are resolved into canonical nodes **by
official code**. Cross-capability references become explicit edges. Everything stays `mode=to-be`.

> **NOT FINAL.** This master graph is gated at the **Global Reconciliation Gate**. It is not
> projected until architect + product decide every conflict in `conflicts.md` (the 4-way
> insurable-earnings ceiling first) and approve this canonical entity registry.

## Validation

```
python3 tools/requirements-structure-map/scripts/build.py outputs/_global/tobe_master.json
→ Built (39 personas, 42 journeys, 135 touchpoints, 61 capabilities, 71 processes)
  0 errors, 0 warnings — referential integrity passes across the whole system.
```

Every cross-capability edge resolves; no dangling references and no coverage gaps introduced by
the weave.

## What was merged (totals)

| layer | master total | note |
|---|---|---|
| personas | 39 | namespaced per capability (journey anchors kept per-slice) |
| journeys | 42 | namespaced |
| touchpoints | 135 | namespaced |
| capabilities | 61 | namespaced |
| processes | 71 | namespaced; data edges re-pointed to canonical entities where merged |
| systems | 20 | **merged by id** into one shared registry |
| dataEntities | 67 | namespaced, **incl. 2 canonical** (10 capability-local records folded) |

Per-slice contribution (pre-merge): cross-cutting 8p/8j/22t/15c/17pr/15e · registration
5/5/18/8/11/8 · benefits 7/8/27/10/13/12 · contributions 3/3/11/6/6/10 · compliance 3/5/16/7/7/9
· debt-management 7/8/23/8/9/9 · refunds-appeals 6/5/18/7/8/12.

## Canonical entity registry (code → contributing capabilities → merged provenance)

Identity is by **official code**, never by name. Both canonical entities are mastered in **MDM**
across every contributor, so the merges are clean (no master conflict).

### `INSURED_PERSON` — Insured Person · code = **NIS number** · master = `mdm`
Folds five capability-local records (all `mdm`):

| capability | folded node | as named locally |
|---|---|---|
| cross-cutting | `cc:insured` | Insured Person master record |
| registration | `reg:reg_person` | Insured-person registration record |
| benefits | `ben:ben_person` | Insured person / claimant reference |
| contributions | `con:con_contributor` | Self-employed / insured contributor reference |
| refunds-appeals | `ra:ra_person` | Insured person / applicant / claimant reference |

All contributors' `prov` blocks are preserved on the canonical node (7 provenance entries).
The merge produced **23 cross-capability edges** — every process that read a local person record
now edges to `INSURED_PERSON` (across cross-cutting, registration, benefits, contributions,
refunds-appeals).

### `EMPLOYER` — Employer · code = **employer registration number** · master = `mdm`
Folds five capability-local records (all `mdm`):

| capability | folded node | as named locally |
|---|---|---|
| cross-cutting | `cc:employer` | Employer record |
| registration | `reg:reg_employer` | Employer registration record |
| contributions | `con:con_employer` | Employer reference |
| compliance | `comp:comp_employer` | Employer / applicant reference (cross-capability boundary) |
| refunds-appeals | `ra:ra_employer` | Employer reference (principal / secondary) |

All contributors' `prov` preserved (7 entries). The merge produced **11 cross-capability edges**
to `EMPLOYER` (cross-cutting, registration, contributions, compliance, refunds-appeals).

### `NIS Board / General Manager` — canonical governance actor · **no official code**
Resolved at the **registry (documentation) level, not by a hard node merge.** The identity-by-code
rule cannot key an actor that has no official code, and each slice's architect deliberately kept
its own internal role framing, so force-merging the personas would over-merge distinct approved
roles. Recorded here as one canonical governance actor embodied across the system by:

| capability | persona / reference | embodiment |
|---|---|---|
| cross-cutting | `cc:board` | NIS Board & Executive (Fund governance) |
| benefits | `ben:benefitsofficer` | Benefits Officer / Medical Board / **General Manager** |
| debt-management | `dm:authority` | Finance Controller / **Chairman NI Board** / Subcommittee / **General Manager** |
| refunds-appeals | `ra:nisofficer` | NIS Processing & Approval Hierarchy (GM approvals) |
| compliance | `comp` (mdm ref) | "canonical … NIS Board" flagged as cross-capability boundary |

No graph mutation; flagged for product/architect confirmation at the gate.

### `dm:dm_debtor` — compound debtor reference (NOT force-merged)
Debt-management's `dm_debtor` = "Debtor reference (employer / self-employed)" spans **both**
canonical entities. It is kept as its own namespaced node (master `mdm`) rather than split, which
would invent structure. It **resolves to** `EMPLOYER` + `INSURED_PERSON` at their debtor facet;
recorded here for the gate rather than mutated.

## Systems — merged shared platform registry (20 systems)

Every line-of-business slice declared its platform systems as "reuse of the cross-cutting X,
resolved by the Weaver". Systems are keyed by id, so merging by id asserts no false identity — no
system id means two different things across slices. **11 shared platform systems** were merged
across multiple capabilities; cross-cutting's canonical description is retained and a merge note
appended:

- `core`, `interop`, `mdm`, `notify`, `rulesengine`, `casemgmt` — all 7 capabilities
- `authgw` (6), `portal` (6), `officeapp` (6), `payments` (5), `nims` (4)

**9 single-capability systems kept distinct** (no merge, no invented identity): `analytics` (cc),
`benefitslegacy` (ben), `contriblegacy` (con — contributions itself flagged its "NIMS" name as
*inferred/unverified*, so it was **not** folded into `nims`), `legacy` (ra), `esched`/`finance`
(con), `docregister`/`verifyportal` (comp), `dms` (ra).

## Cross-capability links created

1. **Undrawn Benefit — benefits.B-26 → refunds-appeals (RESOLVED, gap closed).**
   `benefits` left `B-26` (Undrawn Benefit, voucher re-issue to nominee) as a
   `defer — needs source` placeholder on `ben:P_PAY` — "not built", re-enter route was to read
   `Application_for_Undrawn_Benefit.pdf`. `refunds-appeals` fully built that content (official form
   code **B700F1 UB R0** / F-1: entity `ra:ra_ub_claim`, process `ra:P_UB_CLAIM`, rules
   BR-13..BR-18) and explicitly flagged it to cross-link to `benefits.B-26`. The Weaver added an
   explicit read edge `ben:P_PAY → ra:ra_ub_claim` (LINK ONLY — Undrawn Benefit logic remains
   mastered in refunds-appeals; no new logic invented). **This closes a gap benefits could not
   close on its own.** `B-26` stays recorded in the benefits `deferred` block for provenance.

2. **Shared master entities (RESOLVED).** The 34 process→entity edges to `INSURED_PERSON` /
   `EMPLOYER` (above) are themselves the cross-capability links: e.g. benefits, refunds-appeals and
   compliance processes now read the person/employer master that registration and cross-cutting
   also write, through one canonical node.

## Form-code reconciliations (see conflicts.md for statuses)

- **`C100F1A CS R0` — confirmed ONE canonical form** across `registration` (self-employed
  registration boundary, edges E-28/E-29, gap G-7) and `contributions` (self-employed monthly
  contribution declaration, GAP-5). Both slices carried it and flagged it for the Weaver without
  merging; confirmed here as a single official form used in two capabilities (documentation-level —
  it is a referenced form, not a standalone node in either graph).
- **`NOTICE_OF_DISALLOWANCE_VC.pdf` (F-7)** — already dropped from refunds-appeals and re-tagged to
  `registration` at the registry level; **not built into any graph**. Content still needs OCR once
  re-homed. Status noted; no weave action.
- **`Refund form.pdf` (F-8)** — duplication across refunds-appeals / cross-cutting / benefits is
  **unresolved** (`defer — needs source`): 5 filename matches with differing timestamps, sameness
  **not confirmable**. Correctly left an open gap; the Weaver does **not** assert identity. Flagged
  for source retrieval, not merged.

## Provenance & mode

Every node retains its original `prov` (dual provenance: capability decision-log id + source
`{file, locator}`) and `mode = to-be`. Canonical nodes carry a Weaver merge note plus the full
union of every contributor's provenance. The per-slice `deferred` blocks (open/deferred items) are
preserved verbatim under a top-level `deferred` map keyed by capability — the Weaver touched none
of them.

## GATE — GLOBAL RECONCILIATION REQUIRED

This master graph is **not final.** It is not projected into unified system deliverables until:
1. **Every conflict in `conflicts.md` has a human decision** — first the 4-way insurable-earnings
   ceiling dispute (financial materiality), then the contribution-record mastering divergence.
2. **This canonical entity registry is approved** by architect + product (the `INSURED_PERSON` and
   `EMPLOYER` merges, the NIS Board/GM canonical actor, and the `dm_debtor` compound treatment).

Any conflict whose resolution would change a rule (the ceiling) is a **decision, not a weave** —
it routes back to the relevant capability's Arbiter as `defer` and that slice re-runs; it is never
fixed in the master. After approval, the **Projector runs once** on `tobe_master.json` to produce
the unified map + BRD.
