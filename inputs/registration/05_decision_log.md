GATE: APPROVED

# 05 — Decision Log: registration (Arbiter)

**Agents propose — humans dispose.** This log assembles ONE decision queue over every certified
as-is item, every contradiction, every candidate enhancement, and every open gap for the
`registration` capability. The Arbiter filled `PROPOSED` and `rationale`; the human has now filled
every `HUMAN DECISION` cell, the `SAMPLING RATE`, and the `BATCH DECISION` below. **This gate is
cleared — the Composer may run.**

Inputs (all GATE: APPROVED):
- `02_certified.md` — 67 nodes / 68 edges; **42 nodes + 56 edges `tier: auto`**, **25 nodes + 12
  edges `tier: review`**; 0 fabricated / 0 mismatch / 0 contradictions. The 2 `NEEDS SME
  CERTIFICATION` nodes (REG-BR-1, REG-BR-4) were human-certified at the Auditor gate 2026-07-08 —
  they remain `tier: review` and carry a `carry` disposition here.
- `02_contradictions.md` — **NONE FOUND** (confirmed below in §2c, not silently omitted).
- `02_gap_ledger.md` — several items CLOSED (items 1, 2, 12, 13); **8 net open items** routed below
  as `defer` in §2e.
- `03_expectations.md` — 65 intent items `REG-EXP-001..065`, 5 external signals `REG-SIG-001..005`.
  (The `registration-module-brief.md` BRD-derivative exclusion was already dispositioned at the
  registry level per that file's Human Gate Decisions — no Arbiter action required.)
- `04_enhancements.md` — 9 candidates `REG-01..REG-09`, plus a "Cross-references to existing
  cross-cutting enhancements" section (handled in §2d-x below, not double-counted).

**Note on granularity.** Homogeneous node/edge groups sharing one source, provenance, and
verification status are stated as one row each (with counts and full id ranges, so nothing is
hidden); items that carry a distinct disposition are broken out individually. Node-level
`{file, locator}` provenance lives in `01_asis.md` / `02_certified.md` and can be expanded on
request. The `02_certified.md` tier summary (42 auto + 56 auto-edges / 25 review + 12 review-edges)
is the authoritative count and is reconciled in each section.

---

## Section 1 — Batch (auto-carry)

All `tier: auto` items (verified + low-stakes + uncontradicted + source-verified — for the 23 items
upgraded in Auditor pass 2, directly Read against the coordinator-extracted PNGs, 0 fabrications /
0 mismatches). **PROPOSED = `carry`** for the entire batch, approved as one action by sampled batch
sign-off — not row by row.

**SAMPLING RATE: 10%** (human decision 2026-07-08 — consistent with the cross-cutting precedent)
**BATCH DECISION: APPROVED — carry** (human decision 2026-07-08)

### Auto-carry nodes (42)

| id / group | item | source | provenance | count | tier | PROPOSED | note |
|---|---|---|---|---|---|---|---|
| REG-PROC-1..10 | Registration processes — IP/ER portal self-registration flows (image-verified) + insured-person, self-employed, VC paper flows + R400F1/F4A/F2 back-page checklists & approval routing | `REG PROCESS - AS IS.docx` images / R400F1/F4A/F2 PDFs / doc-flow .docx | `{02_certified.md; docs/_extracted/reg_process_as_is/... image1-9; FORM_R400F1/F4A/F2 PDFs}` | 10 | auto | carry | All verified; portal re-labelling image-confirmed; REG-PROC-7 routing is procedural/org, not benefit stakes. |
| REG-BR-3 | Printed forms carry ISO numbers + revision date | `Document Summary - Mandatory.txt` | `{02_certified.md; Document Summary - Mandatory.txt}` | 1 | auto | carry | Verified exact; low-stakes convention. |
| REG-BR-5 | Asterisk index convention on legacy schemas (single + composite indexes) | `REGISTRATION Database structure.docx` images | `{02_certified.md; reg_db_structure images 1-20}` | 1 | auto | carry | Image-confirmed; low-stakes documentation convention. |
| REG-DE-13..30 | 18 legacy `IP_*` / `ER_*` table schemas — field name / TYPE / SCALE / PICTURE, image-verified field-for-field; counts match certified cross-cutting DE-1..DE-18 exactly | `REGISTRATION Database structure.docx` images 1-20 | `{02_certified.md; reg_db_structure images 1-20; xref cross-cutting DE-1..18}` | 18 | auto | carry | Upgraded to full `verified` in pass 2; 0 contradiction vs cross-cutting. |
| REG-ACT-1..12 | Actors/roles — Employer, Employed/Self-Employed/Voluntary persons, Inspector (s.31), Senior/Chief Inspector, Records Officer, GM, Records Section, Supervisor-Registration, Dispatch Clerk | R400F1/F4A/F2/F13/F23A PDFs; doc-flow .docx; REGISTRATION FORMS NIS.docx | `{02_certified.md; per-form PDFs + doc-flow sources}` | 12 | auto | carry | All verified; org-role, low-stakes. |

**Batch node total: 10 + 1 + 1 + 18 + 12 = 42.** ✓

### Auto-carry edges (56)

| id / group | item | source | provenance | count | tier | PROPOSED | note |
|---|---|---|---|---|---|---|---|
| E-1..E-16 | Employer / self-employed / notification workflow edges | doc-flow .docx / PDFs | `{01_asis.md; 02_certified.md edge tiers}` | 16 | auto | carry | First-pass verified. |
| E-21..E-33 | Document-flow, VC-step, and cross-reference edges — **incl. E-28/E-29 (PROC-4 → C100F1A / F200F1 cross-capability boundary, restored to the JSON per gap item 13)** and E-30..E-33 (VC flow) | doc-flow .docx | `{01_asis.md; 02_certified.md}` | 13 | auto | carry | E-28/E-29 carry the contributions boundary link forward for the Weaver (see §2e note). |
| E-38, E-39, E-40, E-41, E-43, E-44, E-45, E-46 | Portal structural edges — image-verified | `REG PROCESS - AS IS.docx` images | `{02_certified.md; reg_process_as_is images}` | 8 | auto | carry | Upgraded on image verification. |
| E-50..E-67 | 18 schema-enrichment edges — image-verified exact against certified cross-cutting DE-1..DE-18 | schema images + cross-cutting DE set | `{02_certified.md; reg_db_structure images}` | 18 | auto | carry | Genuine corroboration edges, no fabrication. |
| E-68 | REG-BR-5 asterisk-index convention applies-to the schemas | schema images | `{02_certified.md}` | 1 | auto | carry | Image-verified. |

**Batch edge total: 16 + 13 + 8 + 18 + 1 = 56.** ✓

> **Guardrail:** auto-carry is still a human disposition exercised by batch approval — never an
> unreviewed path to production. If the human's sample finds one misclassified item, the **whole
> batch is rejected and re-tiered** (not just the sampled row).

---

## Section 2 — Item-by-item

Every row's `HUMAN DECISION` is filled below (human decision 2026-07-08: **accept all Arbiter
proposals as the human decision**, consistent with the cross-cutting precedent).

### 2a — Certified as-is review nodes (`tier: review`) — 25

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| REG-FRM-1, REG-FRM-2 | R400F13 R0 + R400F23A R0 field sets (replacement card / change-of-name-address) | R400F13 / R400F23A PDFs | `{02_certified.md; FORM_R400F13/F23A PDFs}` | review | carry | Verified exact vs PDF; `review` only per the standing form-field-certification guardrail. | **carry** | Human may batch these 2 verified simple forms at the gate. 2 nodes. |
| REG-FRM-3, REG-FRM-4, REG-FRM-5 | R400F5 / R400F5A / R400F6 — existence attested (in the R400F2 letter); field content NOT sourced | R400F2 letter | `{02_certified.md; FORM R400F2 R0 letter body}` | review | carry | Carry the **existence** node as certified (existence-only); field/layout content is unsourced and routed as a `defer` gap — see G-4. | **carry** | 3 nodes. Do not treat as full form definitions — G-4 must close the field content. |
| REG-FRM-6, REG-FRM-7, REG-FRM-8, REG-FRM-9 | Portal IP/ER create-account + login/reset screens (image-verified, incl. the distinct esched login help-text) | `REG PROCESS - AS IS.docx` images 1-9 | `{02_certified.md; reg_process_as_is images}` | review | carry | Verified field-for-field in-image; `review` only per the form-field guardrail. Placeholder form codes human-accepted (gap G-6). | **carry** | 4 nodes. FRM-8 (ER) has no CAPTCHA — the as-is asymmetry that drives enhancement REG-01. |
| REG-BR-1 | VC eligibility — ≥100 paid contributions + apply within 1 year (eligibility + deadline) | REGISTRATION FORMS NIS.docx | `{02_certified.md; REGISTRATION FORMS NIS.docx "VOLUNTARY CONTRIBUTION"}` | review · SME-certified | carry | Verified exact; corroborates certified cross-cutting BR-27/BR-28. **Human-certified at the Auditor gate 2026-07-08** — carry the certified statute-of-practice. | **carry** | High-stakes operative rule; retain Arbiter attention. Automating this check = cross-ref to BM-05 (see §2d-x). |
| REG-BR-2 | Required documents per registration type (TIN cert, business reg/incorporation, ID, birth cert) | REGISTRATION FORMS NIS.docx + R400F1 box + FRM-46 | `{02_certified.md; triple-corroborated}` | review | carry | Triple-corroborated administrative gate; verified. No SME flag. | **carry** | Underpins enhancement REG-03 (electronic cross-registry verification of this exact set). |
| REG-BR-4 | NIS-number `CHK_FOR_UPDATE` (Luhn) generation algorithm | `NIS number generation logic.txt` | `{02_certified.md; NIS number generation logic.txt}` | review · SME-certified | carry | Verified byte-for-byte; exact match to certified cross-cutting BR-17. **Human-certified 2026-07-08.** | **carry** | Number-generation integrity load-bearing. Live-validation-at-entry = enhancement REG-05; full-format documentation = intent REG-EXP-015. |
| REG-DE-1..11 | 11 registration reference/lookup tables (Countries, Marital_status, Occupation, Regions, Sectors, Wards, ILO classes, etc.) — existence/purpose attested only | `Document Summary.txt` (descriptor) | `{02_certified.md; verified-indirect}` | review | carry | Carry the attested **existence** of the lookup tables; none of the 11 files' row content has been sampled and the descriptor could not be re-surfaced — routed as `defer` — see G-3. | **carry** | 11 nodes. Reference-data governance = enhancement REG-06. |
| REG-DE-12 | Role/Security Access Matrix (Registration) — structure extracted, grant cells unreadable/unpopulated | `ROLE_SECURITY_ACCESS_MATRIX - Registration.xlsx` | `{02_certified.md; verified-structure-only}` | review | carry | Carry the attested **structure**; the actual grant cells (who-can-do-what) are zero access-control facts — routed as `defer` — see G-2. | **carry** | 1 node. Feeds cross-cutting BM-08 (RBAC) + intent REG-EXP-043. |
| REG-SYS-1 | Online self-service portal system node (Drupal-style account module, two account types) | `REG PROCESS - AS IS.docx` images | `{02_certified.md; reg_process_as_is images}` | review | carry | Portal + all 6 screens image-verified; kept `review` **only** because the node bundles the PROVISIONAL `esched.nis.org.gy` domain identification (not in-source) — carry the verified portal, route the domain sub-claim as `defer` — see G-5. | **carry** | 1 node. |

**Review-node reconciliation:** REG-FRM-1/2 (2) + REG-FRM-3/4/5 (3) + REG-FRM-6/7/8/9 (4) + REG-BR-1
(1) + REG-BR-2 (1) + REG-BR-4 (1) + REG-DE-1..11 (11) + REG-DE-12 (1) + REG-SYS-1 (1) = **25**,
matching the `02_certified.md` tier summary. ✓

### 2b — Certified as-is review edges (`tier: review`) — 12

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| E-17, E-18 | Edges touching the SME node REG-BR-4 (NIS-number algorithm) | `01_asis.md` | `{02_certified.md edge tiers}` | review | carry | REG-BR-4 human-certified; carry its edges. | **carry** | 2 edges. |
| E-19, E-20 | Edges touching the SME node REG-BR-1 (VC eligibility) | `01_asis.md` | `{02_certified.md edge tiers}` | review | carry | REG-BR-1 human-certified; carry its edges. | **carry** | 2 edges. |
| E-34 | Reference lookups (REG-DE-5..10) → populate cross-cutting DE-97 | `01_asis.md` (restored to JSON per gap item 13) | `{02_certified.md; gap item 13 patch}` | review | carry | Cross-source populate edge; endpoints DE-5..10 still `review` (row-content unsampled — G-3). Carry the relationship. | **carry** | 1 edge. |
| E-35 | D7-sourced edge — verified-indirect (D7 not re-opened this pass) | `01_asis.md` | `{02_certified.md}` | review | carry | Verified-indirect; carry, no correction. | **carry** | 1 edge. |
| E-36 | Edge to deferred governance node (REG-39) | `01_asis.md` | `{02_certified.md}` | review | carry | Governance deferred; carry the structural edge. | **carry** | 1 edge. |
| E-37 | Edge to the unreadable role/security matrix (REG-DE-12) | `01_asis.md` | `{02_certified.md}` | review | carry | Carry the structural edge; grant-cell content deferred — see G-2. | **carry** | 1 edge. |
| E-42, E-47 | Portal "presupposes-completion-of" edges — an inference, not stated in-image | `REG PROCESS - AS IS.docx` images | `{02_certified.md}` | review | carry | Reasonable structural inference; carry but flag as inferred (not source-stated) so the Composer treats it as such. | **carry** | 2 edges. |
| E-48, E-49 | Portal-key ↔ legacy-key cross-reference bridges — inferred identity | `REG PROCESS - AS IS.docx` images + schemas | `{02_certified.md}` | review | carry | Inferred identity bridges (portal account ↔ legacy record); carry, flagged inferred for the Composer/architect. | **carry** | 2 edges. |

**Review-edge total: 2 + 2 + 1 + 1 + 1 + 1 + 2 + 2 = 12.** ✓

### 2c — Contradictions (confirmed checked, not skipped)

**RESULT: NO CONTRADICTIONS FOUND for `registration`.** `02_contradictions.md` explicitly records
"NO CONTRADICTIONS FOUND" across both Auditor passes (readable sources + the 29 coordinator-extracted
PNGs). The registration slice is heavily corroborative — six independent cross-source checks (VC
eligibility, NIS-number algorithm, 18-table field counts/types, required documents, employer
bulk-registration form set, portal-screens-as-self-service) all **agree**. Per the standing guardrail
the Arbiter never silently omits the contradictions section: **it is confirmed empty here, not
skipped.** There is therefore no contradiction row to disposition. (The provisional
`esched.nis.org.gy` identification and the placeholder portal form codes are *uncertainties*, not
conflicts between two asserted facts — routed as `defer` gaps in §2e, not as contradictions.)

**Human confirmation (2026-07-08): acknowledged, no action needed.**

### 2d — Enhancements (candidates — never auto-carried, item-by-item regardless of sourcing strength)

Every `REG-*` is `mode: enhancement`, `status: candidate`. All 9 accepted as proposed by human
decision 2026-07-08.

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| REG-01 | Add bot/abuse mitigation (rate-limit / risk challenge / CAPTCHA) to the employer "Create new account" form, matching the control already on the insured-person form | Benchmarker | `{04_enhancements.md REG-01; OWASP OAT-019 Account Creation; OWASP Auth Cheat Sheet}` | review | new-from-standard | Closes an as-is asymmetry the Auditor found by direct image comparison (REG-FRM-8 has no CAPTCHA, REG-FRM-6 does). No stakeholder-intent match — purely a standard-derived control gap. Distinct from shared-auth BM-01A (this is pre-authentication abuse, not login). | **new-from-standard** | The only enhancement with no `REG-EXP-`/`REG-SIG-` corroboration; small low-risk fix. Decide which control + whether bundled with BM-01A integration work. |
| REG-02 | Extend the existing self-service portal (today account-creation/login only) to complete the full employer/employee/self-employed **registration transaction** — request & issue an NIS/Employer number online | Benchmarker | `{REG-02; gap item 1 finding; GovStack Registration BB; ISSA Guideline 11}` | review | new-from-intent | Gap ledger item 1 shows today's portal stops one step short of registration; number-issuing path is 100% paper. Directly matches strong attested intent REG-EXP-001/064/065 (+058/059) and is corroborated by NIS's own live site (REG-SIG-001/002/004). Intent primary; benchmark corroborates. | **new-from-intent** | Registration-specific scope of cross-cutting BM-01 (portal decision already made). Needs scope: which persona/forms first, bulk-CSV channel. |
| REG-03 | Apply the shared once-only / API-interoperability layer to the employer document set — electronically verify TIN + Business-Registration/Incorporation certificate at R400F1/F4A submission | Benchmarker | `{REG-03; REG-BR-2; ISSA ICT Guideline 31; GovStack Information Mediation BB}` | review | new-from-standard | The Benchmarker states this is a **direct instantiation of already-decided cross-cutting `BM-02`**, logged for registration-specific evidence (exact two docs, exact two forms), not an independent ask. | **new-from-standard (fold into BM-02)** | Human decision: **fold into BM-02's existing disposition rather than double-count** — this row records the concrete registration scope so the GRA/Commercial-Registry work item can be scoped against REG-BR-2. |
| REG-04 | Digital case-tracking & SLA/turnaround visibility for the registration approval hierarchy (Inspector s.31 → Senior Inspector [Georgetown only] → Chief Inspector/Office Mgr → Records Officer) | Benchmarker | `{REG-04; REG-PROC-7 + REG-ACT-5..8; GOV.UK Service Standard pt.14; GovStack Workflow BB}` | review | new-from-intent | No case-tracking/queue-visibility attested; a geography-constrained 4-tier manual chain. Matches attested intent REG-EXP-002/044/061/062/063/033/051 and the future-state designs REG-EXP-064/065. Distinct from BM-09 (claims/appeal cascade, different actors). | **new-from-intent** | Instruments the chain, does not replace it (policy question out of scope). Decide: delivered inside the REG-02 portal extension or a separate internal case tool. |
| REG-05 | Field-level data-validation at capture for the legacy `IP_*`/`ER_*` schemas — live check-digit (`CHK_FOR_UPDATE`) + PICTURE-format enforcement + automated name+DOB / business-name+owner duplicate-matching at application time | Benchmarker | `{REG-05; REG-DE-13..30 + REG-BR-4; ISSA ICT Guideline 63; ISSA SQ Guideline 13}` | review | new-from-intent | Schemas attest field *shape* but graph is silent on entry-validation. Matches the named blocker REG-EXP-015 ("Salesforce auto-generation cannot be built without it") + REG-EXP-020/005/064 and the folded duplicate-matching REG-EXP-018/062/065. **Explicitly narrower than / distinct from national biometric BM-03** — NIS-controlled field/record validation only. | **new-from-intent** | Needs the live NIMS data-entry layer inspected to confirm what validation already runs (scoped technical discovery — see G-2/G-3 adjacency, not assumed). |
| REG-06 | Adopt recognised code-list standards (ISO 3166 for `COUNTRIES-TXT` first) and move the 11 flat-`.TXT` lookup tables to a governed, versioned reference-data model | Benchmarker | `{REG-06; REG-DE-1..11; ISO 3166; UK Data Standards Authority Catalogue}` | review | new-from-standard | The 11 lookup tables are ungoverned flat files (existence-only; row content unsampled — G-3); portal country field is a free-text-seeded dropdown. Standard exists for countries/ILO classes. Concrete delivery blocker per REG-EXP-042/020/050. | **new-from-standard** | Standard-driven; the 10 Guyana/NIS-specific tables need their own governance model (Composer/architect scope). Paired with G-3. |
| REG-07 | Convert the manual "Y-flag" document-sighting practice into a digital-upload-plus-verification-flag equivalent (photo ID = identity-only; birth certificate = name-verification) | Benchmarker | `{REG-07; REG-EXP-054; REG-BR-2 + REG-PROC-6/7; GOV.UK GPG45}` | review | new-from-standard | The as-is "Y-flag" sighting is an un-auditable manual control that does not scale to a portal. GPG45 is the standard framework for scoring digital/scanned evidence as identity proofing. Distinct from REG-03 (third-party registry lookups) — this is the human-sighting-and-certifying step for identity/name docs. | **new-from-standard** | REG-EXP-054 is `inferred` (edge-case design implication); benchmark is primary. Decide which document classes need which evidence tier (Composer/architect). |
| REG-08 | Full Unicode/UTF-8 + longer name fields (remove 20-char surname / 15-char first-name truncation) + a distinct searchable alias/"call name" field | Benchmarker | `{REG-08; REG-EXP-041 + REG-EXP-057; W3C "Personal names around the world"; GOV.UK Names pattern}` | review | new-from-intent | Concretely evidenced, stakeholder-named gap — the Systems Analyst names exact truncation limits and affected nationalities (REG-EXP-041, attested) plus a required searchable call-name field (REG-EXP-057, attested). Data-model + card/voucher-printing change, not a policy call. | **new-from-intent** | Strong attested intent; benchmark corroborates. |
| REG-09 | Introduce a digital NIS card / verifiable digital certificate (QR-PDF or W3C VC) via email/portal, alongside or ahead of the physical card | Benchmarker | `{REG-09; REG-EXP-045; W3C Verifiable Credentials Data Model v2.0}` | review | new-from-intent | REG-EXP-045 is an explicit, raised-but-unanswered stakeholder question ("decide whether the new system should issue only a digital NIS card/PDF"). Answerable independently of the still-open physical-card-layout research gap (G-1). Distinct from biometric BM-03 (this is credential format/delivery). | **new-from-intent** | Needs a policy decision: digital replaces vs supplements the physical card, and the legal weight Guyanese law requires — a Composer/architect + SME scoping question. |

#### 2d-x — Cross-references to already-decided cross-cutting enhancements (acknowledged; NOT new item-by-item dispositions)

Per the standing guardrail against duplicating cross-cutting work, the Benchmarker's
"Cross-references to existing cross-cutting enhancements" section records registration-specific
findings that are **direct instantiations** of an enhancement already dispositioned at the
cross-cutting gate. The Arbiter does **not** re-dispose these here (that would double-count a decision
the human already made cross-cuttingly); they are listed so the human sees they were handled, not
dropped, and so the Composer/Weaver carries the registration-specific evidence onto the existing
cross-cutting row. **Human decision 2026-07-08: acknowledged as correctly handled, no new
disposition needed.**

| registration finding | folds into (already-decided cross-cutting) | acknowledgement (no new disposition) |
|---|---|---|
| REG-DE-12 (empty Registration RBAC matrix) + REG-EXP-043 | cross-cutting **BM-08** (populate/enforce RBAC) | Same empty-access-matrix pattern; carried onto BM-08. Grant-cell data itself is `defer` — see G-2. |
| REG-BR-1 (VC eligibility, manual paper self-declaration) + REG-EXP-031 | cross-cutting **BM-05** (rules-as-code) | Automating this eligibility check = registration instance of BM-05. |
| REG-DE-13..30 (18 more siloed legacy tables) | cross-cutting **BM-07** (MDM / canonical entity model) | Broader "one canonical model" observation is BM-07's scope; REG-05 (validation-at-entry) is the narrower registration-specific row above. |
| Portal signup authentication (REG-FRM-6/8) | cross-cutting **BM-01A** (shared Keycloak whole-of-gov auth) | No bespoke NIS login proposed; REG-01 is a separate pre-auth bot-abuse control. |
| REG-EXP-047 / REG-EXP-048 (per-stage + employer notifications) | cross-cutting **BM-10** (SMS/notification channel) | Registration instance of BM-10. |
| REG-EXP-027 / REG-EXP-056 (hinterland / offshore access) | cross-cutting **BM-12** (assisted-digital / offline parity) | Registration instances of BM-12. |
| REG-EXP-023 (contribution-record dispute/correction) | cross-cutting **BM-15** (dispute/correction workflow) | Word-for-word the same scenario as cross-cutting EXP-046; carried onto BM-15. |
| REG-EXP-052 (GM digital-signature legal standing) | corroborates cross-cutting **EXP-023** | Cross-cutting logged this as an internal legal/scoping decision (not benchmarked); same treatment — routed as intent, see §2f. |

### 2e — Open gaps routed for closure (the `defer` loop back to Librarian/Excavator)

The 8 net-open `02_gap_ledger.md` items. `defer` outcomes re-enter as a scoped Librarian/Excavator
re-run once the source is found or the SME is interviewed. (Items 1, 2, 12, 13 are CLOSED — not
re-routed.)

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| G-1 | `NIS Card Template.PNG` — physical Social Security Card image, not OCR'd; field layout unsourced | image file | `{gap ledger item 3; NIS - External/Discovery/NIS Card/NIS Card Template.PNG}` | review | defer — needs source | Scope a dedicated OCR/visual-inspection pass if the physical card's field layout matters downstream. Still open. | **defer — needs source** | Adjacent to enhancement REG-09 (digital card), which is answerable without this. |
| G-2 | `ROLE_SECURITY_ACCESS_MATRIX - Registration.xlsx` — role/action headers extracted, **grant cells unreadable/unpopulated** (zero access-control facts) | D9-class .xlsx | `{gap ledger item 4; REG-DE-12}` | review | defer — needs source | Open the spreadsheet directly (not the text-flattening reader) to read cell values/fills, or have the SME reconstruct the grant matrix. Feeds BM-08 + intent REG-EXP-043. | **defer — needs source** | The "unpopulated RBAC matrix." Access-control content — must not be assumed either way. |
| G-3 | 11 registration reference/lookup tables — row content never opened/sampled; descriptor `Document Summary.txt` not re-surfaced this pass | flat `.TXT` files | `{gap ledger items B + 14; REG-DE-1..11}` | review | defer — needs source | Scoped re-open of the specific `.TXT` files if the actual code lists are needed downstream. Paired with enhancement REG-06 (governance) + intent REG-EXP-042/050. | **defer — needs source** | Existence attested (at least INCOMING_DOCUMENTS_TO_NIS.TXT physically present); only row content is missing. |
| G-4 | `R400F5` / `R400F5A` / `R400F6` — existence confirmed in the R400F2 letter; **field/layout content unsourced** (no standalone copy in corpus) | R400F2 letter (existence-only) | `{gap ledger item 6; REG-FRM-3/4/5}` | defer — needs source | Human previously logged as a gap, not chased. Field content must be sourced before these become full form definitions. REG-SIG-005 (R400F5 on NIS Downloads page) is a lead. | **defer — needs source** | The R400F5/F5A/F6 existence-only gap. |
| G-5 | `REG-SYS-1` ↔ `esched.nis.org.gy` — domain identification **PROVISIONAL** (the "Electronic Schedule Submission" help-text is in-image, but the domain name is not in-source) | portal images | `{gap ledger item 11; REG-SYS-1}` | review | defer — needs source | No competing source asserts a different identity — simply unconfirmed. Confirm the domain from an authoritative NIS source before the identification is certified. | **defer — needs source** | The provisional esched.nis.org.gy identification. Portal itself is fully verified; only this sub-claim is deferred. |
| G-6 | Portal-screen forms (REG-FRM-6/7/8/9) have no official NIS form code — descriptive placeholders (e.g. `PORTAL-IP-CREATE-ACCOUNT`) | portal images | `{gap ledger item 10; REG-FRM-6/7/8/9}` | review | defer — needs source | Human already **accepted the placeholders as-is for now** — carry them; this defer keeps an optional low-priority path to obtain official codes if issuance is confirmed. | **defer — needs source** | Low priority; no official code conflicts with the placeholders (none exists). |
| G-7 | Cross-capability boundary — `C100F1A CS R0` / `F200F1 CS R0` referenced by the self-employed flow but registry-classified `capability: contributions` (edges E-28/E-29) | R400F self-employed flow | `{gap ledger item 5; REG-E-28/E-29}` | review | defer — needs SME | **Not a source-gap** — human-confirmed correct as a cross-capability boundary. The two edges are carried in the batch so the link survives; final resolution of the shared entity is the **contributions slice + Weaver**, not a registration re-run. | **defer — needs SME (route to contributions slice / Weaver)** | Recorded so neither slice silently drops the boundary. Disposition = route to the contributions slice / Weaver, not close here. |

*Closed gap items (no routing needed):* item 1 (`REG PROCESS - AS IS.docx`), item 2 (`REGISTRATION
Database structure.docx`), item 12 (Auditor tooling gap), item 13 (JSON edge omission — REG-E-28/29/34
restored, re-validated at 68 edges). The 4 intent-leaning sentences (gap §E items 7-9) were routed to
the Listener and now appear as intent REG-EXP-058/059/060 — carried via enhancement REG-02 (058/059)
and §2f (060).

### 2f — Stakeholder intent not otherwise carried by an enhancement (Arbiter-added for completeness)

The Arbiter is the only place as-is, intent, and enhancement meet, so intent must not be lost. Most
intent is carried into the to-be via the `new-from-intent`/`new-from-standard` enhancement proposals
in §2d (and the cross-cutting cross-references in §2d-x). The rows below route the intent items the
Benchmarker explicitly did **not** enhance — internal business-rule / policy / architecture /
process-documentation decisions or unanswered open questions that need a decision or SME before they
can become to-be elements. Grouped by theme. External signals `REG-SIG-*` inform the rows above and
are not independent to-be elements (last row).

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| REG-EXP-029 | Model the self-employed pathway so Compliance-Division bona-fide assessment happens **before** any NIS number is generated (accommodating trades without a registered business + private-individual-as-employer as valid cases) | Listener (intent) | `{03_expectations.md REG-EXP-029; NIS_Edge_Case_Register}` | review | new-from-intent | Firm attested to-be sequencing rule the Composer must model; not a pure question. Interacts with REG-04 case-tracking. | **new-from-intent** | Needs SME confirmation of the exact compliance criteria (see REG-EXP-026). |
| REG-EXP-039 | Preserve one-NIS-number-per-person-for-life — a status change (employed→self-employed) updates the existing record, never issues a new number | Listener (intent) | `{REG-EXP-039; NIS_Edge_Case_Register "Re-registration after status change"}` | review | new-from-intent | Confirmed business rule (Records Officer, Session 1); a firm to-be constraint on the registration data model. | **new-from-intent** | Logic must detect an existing person and branch to "status change." |
| REG-EXP-040 | VC registration option appears **only** for existing NIS-number holders — never on the first-time/new-user flow | Listener (intent) | `{REG-EXP-040}` | review | new-from-intent | Confirmed flow-placement rule (Session 1); a firm to-be UI/flow constraint. | **new-from-intent** | Interacts with REG-02 portal-extension flow design. |
| REG-EXP-060 | Add a "Trade Name" field to the Employer form; landline/cell/email fields to the Self-Employed form (explicit change requests, Daniel Thomas → Ana) | Listener (intent) | `{REG-EXP-060; gap ledger item 9}` | review | new-from-intent | Concrete, attested field-addition asks — a data-model design decision the Composer can action. | **new-from-intent** | Folded from gap §E; the two other §E sentences (058/059) are carried by REG-02. |
| REG-EXP-003, 004, 006, 007, 008, 012, 013, 014 | Employer approval/compliance/enforcement rules — compliance-check sequence & ownership; entity-type document checklist; change-of-ownership procedure; branch registration & data model; rejection/resubmission rule; late-registration enforcement & penalty; non-payment enforcement sequence; digital-vs-physical notice service | Listener (intent) | `{03_expectations.md Cluster A}` | review | defer — needs SME | Business-rule / policy / process-documentation items NIS raised but has not answered; no external benchmark can close them. | **defer — needs SME** | 8 items. Several partially answered on record — need formal SME confirmation. |
| REG-EXP-009, 011 | Portal config — security-question setup (min count, approved list, answer limits); document-storage rules (formats, max size, quota, retention, versioning) | Listener (intent) | `{Cluster A/E}` | review | defer — needs SME | Config/standards decisions unresolved; NIS to supply the approved lists/limits. | **defer — needs SME** | 2 items. |
| REG-EXP-010 | Full R400-series form-reference list with revision dates + exact R400F6 self-employed-certificate content, trigger, and delivery | Listener (intent) | `{Cluster A #9}` | review | defer — needs source | An information deliverable NIS committed to but has not delivered; adjacent to gap G-4 (R400F6). | **defer — needs source** | Route as a source-delivery item back to the Librarian/Excavator once NIS provides it. |
| REG-EXP-016, 017, 025 | Employee legacy-number & migration — legacy number formats & cross-reference searchability; dedicated suspense/invalid-number session; NIMS data-migration approach & duplicate-permanent-number risk | Listener (intent) | `{Cluster B}` | review | defer — needs SME | Explicitly requested dedicated sessions / migration decisions by NIS's own Systems Analyst; data-quality risks flagged. | **defer — needs SME** | 3 items. Feeds the eventual migration workstream. |
| REG-EXP-019, 021, 022, 024 | Employee exceptions & workflows — full exception/rejection scenarios + authority map; beneficiary-capture timing & model; name-change workflow & history retention; multiple-employer refund mechanics | Listener (intent) | `{Cluster B}` | review | defer — needs SME | Workflow/authority decisions partially answered; need SME to complete the authority map and mechanics. | **defer — needs SME** | 4 items. |
| REG-EXP-026, 028, 030 | Self-employed — dedicated compliance-assessment session (criteria, R4A interview data, rejection criteria); expected-income threshold validation; annual-reassessment reject-below-rate **policy** ("NIS doesn't refuse money") | Listener (intent) | `{Cluster C}` | review | defer — needs SME | Compliance criteria + a policy question needing a legal/GM ruling (REG-EXP-030 is `inferred`). Underpins REG-EXP-029's compliance-first model. | **defer — needs SME** | 3 items. |
| REG-EXP-032, 034, 035, 036, 037 | VC rules — number format/length; "most consistent earnings" calculation method; eligibility-window rejection-letter content; cessation-of-status workflow; contribution-increase re-assessment & approval | Listener (intent) | `{Cluster D}` | review | defer — needs SME | Business-rule definitions NIS raised but has not defined; the calculation method directly affects what the portal must display. | **defer — needs SME** | 5 items. VC eligibility itself (REG-BR-1) is certified; these are the surrounding undefined rules. |
| REG-EXP-038 | Full set of acceptable ID types for portal sign-up + mandatory/optional breakdown (TIN mandatory confirmed; Passport/National ID/EID/Driver's Licence valid) | Listener (intent) | `{Cluster E #35}` | review | defer — needs SME | Partially confirmed; the mandatory/optional breakdown still needs an SME answer. | **defer — needs SME** | Interacts with REG-03 (electronic verification) + REG-05 (validation). |
| REG-EXP-046 | Legally reviewed & approved Privacy Policy + Terms of Use — portal cannot go live without it | Listener (intent) | `{Cluster E #43}` | review | defer — needs SME | A legal deliverable, not an ICT-standard gap; not yet received. | **defer — needs SME** | Go-live blocker; flagged for legal/SME. |
| REG-EXP-049 | Multi-office data architecture — centralised single Salesforce org vs partitioned per office/region (all 13 offices need access) | Listener (intent) | `{Cluster E #46}` | review | defer — needs SME | A Composer/architect data-architecture decision, adjacent to BM-07 but not independently benchmarked. | **defer — needs SME** | Architect decision; interacts with REG-EXP-050 office list + REG-EXP-051 file transfer. |
| REG-EXP-053 | Confirm whether registration forms beyond the portal's downloadable section should be online, and share all form references | Listener (intent) | `{Cluster E #50}` | review | defer — needs SME | A scoping/information-sharing decision (R1/R4A/employee forms already published); NIS to confirm the full set. | **defer — needs SME** | Adjacent to REG-EXP-010 and G-4. |
| REG-EXP-055 | Clean registration process for foreign nationals / persons who entered illegally but gained employment — today ad-hoc, flagged verbatim "above our pay grade" | Listener (intent) | `{Cluster F; NIS_Edge_Case_Register}` | review | defer — needs SME | A genuine policy gap requiring a management/legal decision before any design — NIS's own participants flagged it as beyond their authority. | **defer — needs SME** | Highest-sensitivity policy item; must not be designed around silently. Flagged prominently for whoever holds this decision. |
| REG-EXP-052 | GM digital-signature legal standing & technical standard under Guyanese law (or remove the requirement) | Listener (intent) | `{Cluster E #49; corroborates cross-cutting EXP-023}` | review | defer — needs SME | Cross-cutting already logged this as an internal legal/scoping decision, not benchmarkable; same treatment. Blocks the GM digital-signature build. | **defer — needs SME** | Legal question; routed to SME, not re-benchmarked. |
| REG-SIG-001..005 | External signals — NIS-published current-state issues (Downloads page PDF-only; homepage has no self-service registration; NIS-number formatting caveat; FAQ has no registration procedure; R400F5 listed on Downloads) | Listener (external signal) | `{03_expectations.md §2; nis.org.gy, captured 2026-07-08}` | review | (evidence — hand-reviewed) | Per guardrail each signal is `tier: review` and hand-reviewed; they corroborate the enhancement/intent rows above (001/002/004→REG-02; 003→REG-05; 005→a lead for gap G-4) and are **not** independent to-be elements. | **acknowledged — evidentiary only** | No signal is auto-carried. REG-SIG-005 is an Excavator/Auditor gap-ledger lead (R400F5), not an intent corroboration — do not mistake it for one. |

---

## §3 — Corrections (backward flow; post-architect-gate)

Corrections flow backward through this log and a Composer rebuild — never by editing a downstream
file by hand. Each row is a human-decided correction; the Composer re-run applies it, and the
affected gate must be re-approved.

| id | item | source | provenance | tier | PROPOSED | rationale | HUMAN DECISION | note |
|---|---|---|---|---|---|---|---|---|
| REG-COR-1 | **Journey-scope the data edges of shared processes** so per-journey traversal (map highlight, agent-derived BRD/PRD scope) yields journey-accurate data reach. Trigger case: the self-employed journey (J-SE) transitively reached `reg_employer` via the shared `P_REG_ACCOUNT` (and `P_REG_APPROVAL`), though the certified as-is shows SE registration is person-side only — `IP_SELF_EMPLOYED`/`IP_SELF_EMPLOYED2` key on `SSN*` with no `ER_*` foreign key (REG-DE-19/20), REG-PROC-4 is R400F4A → person-side approval → number allotment, and the SE applicant uses the **insured-person** portal account screen (Self-Employed Y/N flag, REG-SYS-1). | Human review of `07_map.html` J-SE highlight, 2026-07-09 | `{02_certified.md REG-DE-19/20, REG-PROC-4, REG-SYS-1; 01_asis.md REG-E-10..16, REG-E-26..29}` | review | Extend the Requirements Structure Map contract with an optional `journeys` qualifier on process data edges (`{e, ops, journeys?:[...]}`); Composer re-run qualifies the shared processes' edges (e.g. `P_REG_ACCOUNT`: `reg_person`→person journeys, `reg_employer`→J-ER; `P_REG_APPROVAL` per emitting journey). Structure change ⇒ architect gate re-approval required before the Projector re-runs. | **APPROVED — option 2 (journey-qualified data edges), 2026-07-09.** Alternative (splitting shared processes per persona) rejected — multiplies nodes and bends shared-spine reuse. | Contract + validator + template updated in `tools/requirements-structure-map/` (data-contract.md, build.py, template.html). No rule content changes; graph structure metadata only. `06_tobe.json`/`06_structure_proposal.md` prior `GATE: APPROVED` is superseded — re-approval needed. Cross-cutting slice unaffected (qualifier is optional); Weaver should honour `journeys` when stitching. |

---

## Queue summary

| Bucket | Count |
|---|---|
| **Batch (auto-carry)** — nodes | 42 |
| **Batch (auto-carry)** — edges | 56 |
| Item-by-item — review nodes (§2a, reconciles to certified 25) | 25 |
| Item-by-item — review edges (§2b, reconciles to certified 12) | 12 |
| Item-by-item — contradictions | **0 (confirmed none — §2c)** |
| Item-by-item — enhancements (`REG-01..REG-09`) | 9 |
| Cross-cutting cross-references acknowledged (§2d-x, no new disposition) | 8 |
| Item-by-item — gaps routed (`G-1..G-7`) | 7 |
| Item-by-item — stakeholder-intent routing rows (§2f, Arbiter-added) | 4 individual + 13 grouped rows over the un-enhanced REG-EXP-* set + 1 REG-SIG-* row |

**Enhancement disposition breakdown (accepted as proposed):** `new-from-intent` = 5 (REG-02, REG-04,
REG-05, REG-08, REG-09); `new-from-standard` = 4 (REG-01, REG-03 [fold into BM-02], REG-06, REG-07).

**Gap disposition breakdown (accepted as proposed):** `defer — needs source` = 5 (G-1, G-3, G-4, G-5,
G-6); `defer — needs SME` = 2 (G-2, G-7 — routed to the contributions slice / Weaver).

---

## Human decisions recorded 2026-07-08

- **Sampling rate: 10%**, batch approved for `carry`, consistent with the cross-cutting precedent.
- **All 9 enhancements accepted as proposed**, including REG-03 explicitly folded into cross-cutting
  `BM-02`'s existing disposition rather than double-counted.
- **All 25 review nodes, 12 review edges, 7 gaps, and 18 intent-routing rows accepted as proposed.**
- **REG-EXP-055** (foreign-national registration policy gap) — accepted as `defer — needs SME`,
  flagged explicitly as the highest-sensitivity item in this slice for whoever picks up the SME
  review; not designed around silently.
- **G-7** (C100F1A/F200F1 cross-capability boundary) — confirmed correct; routed to the
  `contributions` slice and the Weaver for final resolution, not re-opened here.
- Contradictions section (§2c) — confirmed empty, acknowledged, no action needed.
- Cross-cutting cross-references (§2d-x) — confirmed correctly handled, no new disposition needed.

---

## GATE — CLEARED

**Owner: Product lead + SME. Decision gate closed 2026-07-08.**

Both required conditions are now met:
1. The **Batch (auto-carry)** section has `SAMPLING RATE: 10%` and `BATCH DECISION: APPROVED — carry`,
   signed by the human.
2. **Every `HUMAN DECISION` cell in Section 2 is filled** — all 25 review-node rows, all 12
   review-edge rows, all 9 enhancement rows, all 7 gap rows, and all §2f intent-routing rows.

No contradiction was silently resolved (none exist for this slice, confirmed explicitly). No
enhancement was auto-carried — each carries its own explicit disposition regardless of sourcing
strength. No cross-cutting decision was double-counted.

**The Composer may now run** for `registration`: build the to-be graph from this decision log and
propose the journey/touchpoint structure for architect approval.
