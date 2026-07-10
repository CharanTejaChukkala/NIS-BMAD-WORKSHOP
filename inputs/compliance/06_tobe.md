# 06 — To-Be Graph (Composer) — Compliance

Companion to `06_tobe.json` (the map data contract) and `06_structure_proposal.md` (the structural
choices for the architect gate). This file is the human-readable summary + the dual-provenance
table. **Content is applied from the approved decision log; structure is proposed, not decided.**

- **Source of content:** `05_decision_log.md` (GATE: APPROVED 2026-07-09 — all 109 rows disposed;
  48-item auto-carry batch approved at a 25% sample; 61 item-by-item rows filled), with bodies from
  `02_certified.md`, `03_expectations.md`, `04_enhancements.md`.
- **Validation:** `python3 tools/requirements-structure-map/scripts/build.py outputs/compliance/06_tobe.json`
  → **PASS, 0 errors, 0 warnings** (`3 personas, 5 journeys, 16 touchpoints, 7 capabilities, 7 processes`).

---

## Node counts

| Layer | Count | Notes |
|---|---|---|
| Personas | 3 | applicant · verifier · complianceofficer |
| Journeys | 5 | J-CERT · J-NL · J-ADJ · J-ENF · J-VERIFY |
| Touchpoints | 16 | 4 + 3 + 4 + 3 + 2 |
| Capabilities | 7 | C_CERT · C_NL · C_ADJUD · C_ENF · C_ELIG · C_VERIFY · C_GOV |
| Processes | 7 | one per capability |
| Systems | 13 | nims (legacy) + 12 target/channel/external |
| Data entities | 9 | comp_application/certificate/nonliability/investigation/disapproval/screen/eligibility/docregister/employer |
| Relational edges | ≈ 88 | persona→journey, journey→touchpoint, touchpoint→process, process→capability/system/data/emit, step→system, entity→master |

**NEEDS SME CERTIFICATION carried forward: 25 distinct high-stakes BusinessRules** — BR-4, 5, 7, 11,
12, 14, 15, 16, 17, 18, 31, 32, 33, 34, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46 — each built as a
process rule with an explicit `cert: "NEEDS SME CERTIFICATION"` flag. Placement: 10 in
`P_CERT_APPLY` (category eligibility/fee/validity), 11 in `P_NL_DETERMINE` (non-liability grounds +
validity), 1 in `P_ADJUDICATE` (BR-11 follow-up deadline), 1 in `P_ELIG_CHECK` (BR-12 indebtedness),
2 in `P_ENFORCE` (BR-31 grounds, BR-32 prosecution).

**Disposition application summary (all 109 rows):**
- **48 `tier: auto` (§1 batch)** — carried per the batch approval (systems S-1; regulations R-1/R-2
  as rule refs; DE-1/2/3; actors A-1..A-15 folded into personas + role text; forms F-3/F-4/F-5/F-6/F-8;
  process P-1; and 21 auto BusinessRules).
- **25 high-stakes BusinessRules** — carried with `NEEDS SME CERTIFICATION` preserved as a node
  property (see above).
- **17 enhancements (ENH-C-01..17)** — composed as `mode: enhancement` with dual provenance (as-is /
  corpus-silence citation + external benchmark URL). See mapping table below.
- **NOT built as resolved facts:** C-1, C-2, G-7/D12, P-2/G-5, G-1..G-4 (see "Open / deferred" below).

---

## How the load-bearing open items are represented (nothing silently resolved)

| Item | Disposition | How it appears in the graph — WITHOUT being resolved |
|---|---|---|
| **C-1** — disapproval-letter signatory | `defer — needs SME` | `BR-23` and `BR-27` are held **OPEN** as an `open`-flagged rule on `P_ADJUDICATE` (and on `comp_disapproval`); **no signatory is asserted** on `F-7`. The rule text records both sides (D3 p.11 vs App. VII p.22) and states the SME must adjudicate. The `ENH-C-01` approval matrix is deliberately **signatory-agnostic** — it absorbs whichever role C-1 resolves to, and explicitly does not resolve C-1. |
| **C-2** — F-1/F-2 form-revision metadata | `defer — needs SME` | `F-1`/`F-2` are **carried** in `comp_application` and referenced in `BR-3`, but their official-code **revision suffix/date is held UNRESOLVED** (an `open` flag) — R0/Oct-2019 vs R1/Oct-2022 is **not asserted**. `ENH-C-11`'s document register prevents future drift **without** adjudicating the present conflict. |
| **G-7** — Student.docx (D12) | `defer — needs SME` | The 14-template Non-Liability family (`F-9`) is **carried** (`comp_nonliability`), but **D12's specific membership is flagged OPEN** on `P_NL_DETERMINE` — **not asserted either way**. Rule text records the confirmed mislabeling and that reclassification (misfiled / distinct student-employee category / imprecise folder name) is an SME call; notes D12 underpins only the structural BR-36/47/48 that hold true of it. |
| **P-2 / G-5** — Non-Liability SOP | `defer — needs source` | `P_NL_DETERMINE` is built as an **inferred placeholder** — its process node carries the certified *grounds and output* rules (BR-36..48) but its `open` flag states the **procedure is not fully specified** (attested:false, no SOP in the corpus). Re-enters via a scoped Excavator/Auditor re-run (Session 14 §4 + Carter's promised procedure) or SME interview. **No procedural steps are asserted as certified.** |
| **GAP-debt** — grounds (a)/(f) + Board agreement | `carry — informational (to Weaver)` | Flagged as a cross-capability boundary on `BR-31` (P_ENFORCE), `C_ELIG`/`P_ELIG_CHECK`, `comp_eligibility` and `comp_employer` — **carried forward for the Weaver**, never merged. A-14 (National Insurance Board) and the canonical Employer/debt entities are the Weaver's to resolve. |

All of the above are also listed in the JSON `deferred` block with their re-entry path.

---

## Dual-provenance table (every to-be node traces to a decision-log id + source `{file, locator}`)

Each node in `06_tobe.json` carries a `prov` array with both a decision-log disposition and a source
locator. Representative rows (full detail per node in the JSON):

| Node | decision-log id(s) | source `{file, locator}` | mode |
|---|---|---|---|
| persona `applicant` | carry A-1/A-2 (§1); ENH-C-03 (§2g) | `02_certified.md` A-1(D1)/A-2(D2); `04_enhancements.md` ENH-C-03 | to-be |
| persona `verifier` | carry A-13 (§1); ENH-C-12 (§2g) | `02_certified.md` A-13(D3 p.11); `04_enhancements.md` ENH-C-12 | to-be |
| persona `complianceofficer` | carry A-3..A-12/A-15 (§1); ENH-C-01 (§2g) | `02_certified.md` A-3..A-15 (D3 pp.4-12/D8-21); `04_enhancements.md` ENH-C-01 | to-be |
| journey `J-CERT` | carry P-1/BR-1..35 (§1/§2a); ENH-C-15/17 | `05_decision_log.md` §1/§2a/§2g | to-be |
| journey `J-NL` | carry F-9/BR-36..48 (§1/§2a); P-2 defer; ENH-C-03 | `05_decision_log.md` §1/§2a/§2b/§2g | to-be |
| journey `J-ADJ` | carry BR-6..35/F-5 (§1); F-7 held (C-1); ENH-C-01/05/16 | `05_decision_log.md` §1/§2a/§2c/§2d/§2g | to-be |
| journey `J-ENF` | carry BR-31/32 (§2a); ENH-C-06/07; GAP-debt→Weaver | `05_decision_log.md` §2a/§2e/§2g | to-be |
| journey `J-VERIFY` | ENH-C-12/13 (§2g) | `04_enhancements.md` ENH-C-12/13 | to-be |
| capability `C_CERT` | carry BR-1..34 (§1/§2a); ENH-C-15; F-1/F-2 held (C-2) | `05_decision_log.md` §1/§2a/§2g/§2d | to-be |
| capability `C_NL` | carry BR-36..48/F-9 (§1/§2a); P-2 defer; G-6/G-7 | `05_decision_log.md` §1/§2a/§2b/§2e/§2g | to-be |
| capability `C_ELIG` | carry BR-12 (§2a); ENH-C-02/04; GAP-debt→Weaver | `05_decision_log.md` §2a/§2e/§2g | to-be |
| process `P_CERT_APPLY` | carry P-1/BR-1..34 (§1/§2a); F-1/F-2 held (C-2) | `05_decision_log.md` §1/§2a/§2d/§2g | to-be |
| process `P_NL_DETERMINE` | P-2 inferred placeholder (§2b); carry BR-36..48 (§1/§2a) | `05_decision_log.md` §2b/§1/§2a/§2e/§2g | to-be |
| process `P_ADJUDICATE` | carry BR-6..35 (§1); BR-11 (§2a); BR-23/27 open (§2c/2d) | `05_decision_log.md` §1/§2a/§2c/§2d/§2g | to-be |
| data `comp_application` | carry F-1/F-2 (§2a, key held C-2); ENH-C-03/05 | `05_decision_log.md` §2a/§2g | to-be |
| data `comp_nonliability` | carry F-9 (§2a, D12 held G-7); ENH-C-10 | `05_decision_log.md` §1/§2a/§2e/§2g | to-be |
| data `comp_employer` | carry A-1/A-2 (§1); Weaver boundary (GAP-debt) | `05_decision_log.md` §1/§2e | to-be |

*(Every remaining node in the JSON follows the same dual-provenance pattern; the 25 SME rules each
carry both a `ref` to the certified/decision-log id and a `cert: "NEEDS SME CERTIFICATION"` flag.)*

---

## Enhancement placement (17 approved, all `mode: enhancement`, dual provenance)

| id | driver | placed in |
|---|---|---|
| ENH-C-01 no-hard-stop approval matrix (new-from-intent) | EXP-C-01; signatory-agnostic re C-1 | C_ADJUD / P_ADJUDICATE + T-ADJ1/4 |
| ENH-C-02 cross-module debt/court check (new-from-intent) | EXP-C-02; SIG-C-02 | C_ELIG / P_ELIG_CHECK + T-CERT2/NL2/ADJ3 |
| ENH-C-03 employed-person non-liability form (new-from-intent) | EXP-C-03 | C_NL / P_NL_DETERMINE + T-NL1/2 |
| ENH-C-04 inactivity-period declaration (new-from-intent) | EXP-C-04 | C_ELIG / P_ELIG_CHECK + T-ADJ3 |
| ENH-C-05 lifecycle case tracking (new-from-intent) | EXP-C-05; replaces DE-2/DE-3 | C_ADJUD / P_ADJUDICATE + T-CERT3/ADJ1 |
| ENH-C-06 enforcement escalation tracker (new-from-intent) | EXP-C-06 | C_ENF / P_ENFORCE + T-ENF2/3 |
| ENH-C-07 automated monthly compliance notice (new-from-intent) | EXP-C-07 | C_ENF / P_ENFORCE + T-ENF1 |
| ENH-C-08 digital signatures (ECT Act + Keycloak) (new-from-intent) | EXP-C-08 | C_GOV / P_DOC_GOV + T-CERT1/NL3 |
| ENH-C-09 ISO 9001:2015 documented information (new-from-intent) | EXP-C-09; P-2 SOP format | C_GOV / P_DOC_GOV |
| ENH-C-10 C100F## control numbers for F-9 (new-from-standard) | as-is gap G-6/F-9 | C_GOV / P_DOC_GOV + C_NL |
| ENH-C-11 version-controlled document register (new-from-standard) | C-2 drift (no adjudication) | C_GOV / P_DOC_GOV + comp_docregister |
| ENH-C-12 verification portal (new-from-standard) | as-is gap; BR-25/29 | C_VERIFY / P_VERIFY + T-VER1 |
| ENH-C-13 continuous status monitoring (new-from-standard) | as-is gap; BR-14/15/18 | C_VERIFY / P_VERIFY + T-VER2 |
| ENH-C-14 OCR pipeline for D4-D7 (new-from-standard) | gaps G-1..G-4 | C_GOV / P_DOC_GOV |
| ENH-C-15 Trusted Traders scope review (new-from-standard) | F-8 usage (Finding 3) | C_CERT / P_CERT_APPLY |
| ENH-C-16 compliance↔appeals referral (new-from-intent) | EXP-C-10 (Weaver boundary) | C_ADJUD / P_ADJUDICATE + comp_investigation |
| ENH-C-17 payment reconciliation (new-from-standard) | SIG-C-01 | C_CERT / P_CERT_APPLY + T-CERT2 |

---

## Open / deferred / unresolved (not composed as fact) — routed back

| id | disposition | re-enters at |
|---|---|---|
| C-1 (disapproval signatory) | defer — needs SME | SME adjudication (BR-23/BR-27/F-7 signatory) |
| C-2 (F-1/F-2 revision) | defer — needs SME | document-owner/SME confirmation |
| G-7 / D12 (Student.docx) | defer — needs SME | SME reclassification (Librarian/Excavator loop if a new category) |
| P-2 / G-5 (Non-Liability SOP) | defer — needs source | scoped Excavator/Auditor re-run (Session 14 §4 + Carter's procedure) or SME interview |
| G-1..G-4 (D4-D7 scans) | defer — needs source | Excavator re-run once OCR-able copies are supplied |
| GAP-debt (grounds a/f + Board) | carry → Weaver | Weaver cross-capability entity resolution |

**Count of deferred/unresolved items held open (not composed as resolved fact): 6** (C-1, C-2,
G-7/D12, P-2/G-5, G-1..G-4 group, GAP-debt) — plus BR-23/BR-27 held open under C-1.

---

## GATE — AWAITING HUMAN REVIEW

See `## GATE — ARCHITECT APPROVAL REQUIRED` in `06_structure_proposal.md`. This to-be graph is
**NOT validated for projection** until a human architect signs off the structural proposal. The
Projector must not run before that sign-off.
