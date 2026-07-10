# 06 — To-Be Graph (Composer) — Benefits

**Applied from `05_decision_log.md` (GATE: APPROVED 2026-07-09).** Rule *content* of every node
traces to a decision-log id and a source `{file, locator}` (dual provenance, `mode = to-be`). Graph
*structure* — journey shape by benefit branch, touchpoint ordering, capability boundaries, and how the
branch claims share the eligibility / medical / adjudication / payment / governance spine — is the
Composer's **proposal**, disposed at the architect gate in `06_structure_proposal.md`. This graph is
**NOT validated for projection** until that file is signed off.

## Validation

- `python3 tools/requirements-structure-map/scripts/build.py outputs/benefits/06_tobe.json` →
  **PASS — 0 errors, 0 warnings.**

## Node & edge counts

| Layer | Count |
|---|---|
| Personas | 7 |
| Journeys | 8 |
| Touchpoints | 27 |
| Capabilities | 10 |
| Processes | 13 |
| Systems | 11 |
| Data entities | 12 |
| **Total nodes** | **88** |
| Relational edges (journey→persona 8 · touchpoint→journey 27 · touchpoint→process/triggers 27 · process→touchpoint/emits 5 · process→capability 13 · process→system 13 · process→data 36 · entity→master 12 · step→system 6) | **≈ 147** |

## Disposition applied (174 decision-log rows)

| Disposition | Rows | How applied |
|---|---|---|
| `carry` — 90 `tier: auto` (batch, 20% sample) | 90 | Benefit-type register (B-1..B-25 → `ben_benefit`), actors (A-1..A-13 → personas + step actors), regulations (R-1/R-2), forms (F-1..F-11 → touchpoints/process rules), process/doc rules (BR-6,7,23,24,32,37,39,44,45,51,52,53,54), data entities (DE-1..DE-14 → 12 `ben_*` entities), processes (P-1..P-12), systems (S-1/S-3) |
| `carry` — 40 `tier: review` high-stakes, NEEDS SME CERTIFICATION | 40 → **38 built** | Composed as process `rules` with a `cert: "NEEDS SME CERTIFICATION"` property + inline `[NEEDS SME CERTIFICATION]` marker. **BR-50** de-duplicated into **BR-29** (single node). **BR-14** NOT built (deferred, see below). **BR-3** built as calc **structure only** with its floor value flagged unresolved (C-2). |
| `defer — needs SME` (contradictions + linked rules) | 4 | **C-1, C-2, C-3, BR-14** — represented as explicit **open items**, never a guessed value (see below) |
| `defer — needs source` (review-for-source) | 4 | **B-26, F-4, BR-41, P-11** — known-gap flags on adjacent nodes; no content fabricated |
| `defer — needs source` (gap ledger) | 18 | GAP-01..GAP-18 — listed in the JSON `deferred` block; the source-relevant ones flagged in node desc (GAP-11 → `ben_carecoupon`; GAP-16/17 → `P_DATA_GOV`; GAP-07/15 → `P_PROVIDER_ONBOARD`; S-2/GAP-18 BoG rate quarantined) |
| `drop` | 1 | **GAP-19 / BR-55** — excluded entirely (D6-only, redundant) |
| `new-from-intent` / `new-from-standard` (enhancements) | 14 | **BM-01,02,05,06,07,08,09,11,13,14,15,16,17,18** composed as `mode: enhancement` with dual provenance (benchmark + as-is/corpus-silence citation) |
| `drop — ignored for now` (enhancements) | 4 | **BM-03, BM-04, BM-10, BM-12** — NOT built; recorded in the JSON `deferred` block with revisit notes |

**38 distinct high-stakes rules carry the NEEDS SME CERTIFICATION flag forward** = the 40 certified
SME rows minus **BR-14** (not built, deferred) minus **BR-50** (de-duplicated into BR-29). Among the
38, **BR-3** additionally carries an UNRESOLVED-floor flag (C-2), and **BR-26** carries at the
human-corrected value (disablement % rounds to the nearest multiple of **10**, not 5).

## How the three open contradictions / deferred rules are represented (surfaced, never resolved)

- **C-3 / BR-14 — Survivors' Widower minimum age (D4 ">45" vs D2 ">55").** NOT built as a value. An
  explicit `open` rule on `P_SURV_CLAIM` / `C_SURV` states "OPEN — NOT BUILT … NO value is asserted
  … re-enters at a scoped Excavator/SME re-run." Every other Survivors rule is built; only the
  widower age is held open.
- **C-2 / BR-3 floor — OAP rate floor ("50% Public Service Min Wage", subject to change).** BR-3's
  calc **structure** (40% + 1%/50 over 750, ceiling 60% AWIE) IS built, but the floor is a `calculation`
  rule carrying `open: "C-2 — OAP rate floor UNRESOLVED, pending SME"` and inline text refusing to
  assert the value. The parameter register (`ben_parameter`, BM-16) holds it unresolved.
- **C-1 — Insurable-earnings ceiling (D4 220,000 vs external 280,000).** Held UNRESOLVED in
  `ben_parameter` and on `C_ELIG` / `P_DATA_GOV`; BM-16 (rules-as-code parameter engine) is
  **architecture-only** and explicitly asserts neither value — it stores whichever an SME certifies.

All four re-enter at the Librarian/Excavator per the gap-closure loop. `defer — needs source` items
(B-26, F-4, BR-41/P-11, GAP-01..18) are likewise flagged, never fabricated.

## Structural corrections applied from the decision log (§2B)

- **BR-19** (remarriage/gratuity) is attached to **Survivors' Pension (B-5)** via D2 (citation
  corrected from the wrong D4 p.14-15) — NOT conflated with the identical-looking Industrial-Death
  rule at D4 p.51.
- **BR-20** (Industrial Death rates) and **BR-21** (lump-sum cap) are attached to **Industrial Death
  Benefit (B-7 / DTP)**, NOT Survivors — edges `B-7 --hasRule--> BR-20`, `B-7 --hasRule--> BR-21`,
  `A-7 (GM) --approves--> BR-21`. Both rules carry explicit "RE-ATTRIBUTED to B-7" text so no implicit
  Survivors association remains.
- **BR-50** de-duplicated into **BR-29** (single SIB-eligibility rule).

## Dual-provenance table (every node → decision-log id + source)

### Personas
| id | node | decision-log disposition | source `{file, locator}` |
|---|---|---|---|
| claimant | Insured Person / Claimant | carry A-1 (§1) + new-from-intent BM-01 | 02_certified A-1 (D4 p.3); 04_enh BM-01 |
| employer | Employer | carry A-2 (§1) + new-from-intent BM-08 | 02_certified A-2 (D4 p.20-22) |
| selfemployed | Self-Employed Person | carry A-3, BR-52 (§1) + new-from-intent BM-07 | 02_certified A-3/BR-52 (D10) |
| survivor | Survivor / Dependant | carry A-12 (§1) + §2A/2B survivors rules | 02_certified A-12 (D4 p.11-13) |
| pensioner | Pensioner / Nominee | carry A-9/A-10, BR-7/BR-53 (§1) + new-from-intent BM-13 | 02_certified A-9/A-10 (D8) |
| provider | Medical Practitioner / Care Provider | carry A-6 (§1) + BM-08/BM-14/BM-15 | 02_certified A-6 (D9) |
| benefitsofficer | Benefits Officer / Board / GM | carry A-5/A-6/A-7/A-8 (§1) + BM-06/BM-17 | 02_certified A-5/A-7/A-8/A-6 |

### Journeys
| id | node | disposition | source |
|---|---|---|---|
| J-LTB | Long-Term claim (Old Age/Invalidity) | carry P-1/P-2, B-1..4, BR-1..11 + BM-01/07 | §1 + 2A/2B; 01_asis P-1/P-2 |
| J-SURV | Death-triggered claim | carry B-5..8, BR-12..24; BR-20/21→B-7; BR-14 deferred | §1 + 2A/2B; 2E C-3 |
| J-STB | Short-Term claim | carry B-11/12/16..23, BR-29..49; BR-50 deduped; BR-41 deferred | §1 + 2A/2B/2C |
| J-IND | Industrial claim | carry B-9/10/13/14/15/24, BR-25..51 + BM-01 | §1 + 2A/2B/2C |
| J-CARICOM | CARICOM totalisation | carry B-25/F-10/BR-28 + BM-09 | §1 + 2B; 2G BM-09 |
| J-PAY | Receive & manage payment | carry BR-7/53/54, P-7/8/12, DE-14 + BM-13; B-26 deferred | §1 + 2G BM-13; 2D B-26 |
| J-PROV | Provider onboarding & med evidence | BM-08/14/15 + carry F-7/F-8; F-4 deferred | 2G; 2D F-4 |
| J-OFF | Adjudicate/approve/authorize | carry P-10/BR-52 + BM-02/06/07 | §1 + 2G |

### Capabilities
| id | node | disposition | source |
|---|---|---|---|
| C_LTB | Long-Term adjudication | carry B-1..4/R-1/R-2/BR-1..11; BR-3 floor open | §1 + 2A/2B; 2E C-2 |
| C_SURV | Survivors/Death/Funeral | carry B-5..8/BR-12..24; BR-20/21→B-7; BR-14 open | §1 + 2A/2B; 2E C-3 |
| C_STB | Short-Term adjudication | carry B-11/12/16..23/BR-29..49; BR-50 deduped | §1 + 2A/2B/2C |
| C_IND | Industrial adjudication | carry B-9/10/13/14/15/24/BR-25..51 | §1 + 2A/2B/2C |
| C_CARICOM | CARICOM adjudication | carry B-25/F-10/BR-28 + BM-09 | §1 + 2B/2G |
| C_ELIG | Eligibility & calculation | BM-07 + BM-16; carry BR-52; C-1/C-2 open | 2G; §1 BR-52; 2E |
| C_MEDEVID | Medical evidence & providers | carry BR-25/26/27/F-7/F-8 + BM-08/14/15 | §1 + 2A/2B/2G |
| C_ADJUD | Adjudication/appeals/status | carry A-5..8 + BM-02/06 | §1 + 2G |
| C_PAY | Disbursement | carry BR-7/53/54/P-7/8/12/DE-14 + BM-13; B-26 open | §1 + 2G/2D |
| C_GOV | Data/parameters/history/access | carry DE-1..14 + BM-05/16/17/18; C-1/C-2 open | §1 + 2G/2E |

### Processes (13) — see the JSON `prov` block on each for full provenance
`P_LTB_CLAIM`, `P_SURV_CLAIM`, `P_STB_CLAIM`, `P_IND_CLAIM`, `P_CARICOM` (branch claims) ·
`P_ELIG_CALC`, `P_MED_EVIDENCE`, `P_PROVIDER_ONBOARD`, `P_ADJUDICATE`, `P_APPEAL`, `P_PAY` (shared
spine) · `P_DATA_GOV`, `P_ACCESS_GOV` (independent governance). Every carried rule cites its BR-/B-/DE-
id + `02_certified.md`/`01_asis.md` locator; every enhancement rule cites its BM-id + `04_enhancements.md`
benchmark. NEEDS SME CERTIFICATION rules carry a `cert` property; open items carry an `open` property.

### Data entities (12)
`ben_person`, `ben_benefit`, `ben_claim`, `ben_beneficiary`, `ben_disablement`, `ben_carecoupon`,
`ben_medevidence`, `ben_provider`, `ben_payment`, `ben_appeal`, `ben_parameter`, `ben_contribution`.
Each folds its legacy `BN_*` schema (DE-1..DE-14) or is a new-from-intent entity (`ben_provider` BM-15,
`ben_parameter` BM-16); `ben_person` and `ben_contribution` are flagged cross-capability boundaries the
**Weaver** resolves by official code (NIS number), like registration's G-7.

## Deferred / unresolved items (not composed — route back)

12 grouped entries in the JSON `deferred` block: **4 needs-SME** (BR-14/C-3, C-1, C-2/BR-3-floor),
**1+18+1 needs-source/drop** (B-26, F-4, BR-41/P-11, GAP-01..18, GAP-19/BR-55 dropped), and **4 dropped
enhancements** (BM-03/04/10/12). None are built as resolved content.

## GATE — AWAITING HUMAN REVIEW (architect)

See `06_structure_proposal.md` — the graph is NOT validated for projection until a human architect
signs off the structure proposal.
