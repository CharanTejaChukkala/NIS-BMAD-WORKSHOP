GATE: APPROVED

# 02 — Certified As-Is Set: Registration (Auditor)

Input: `outputs/registration/01_asis.md` (GATE: APPROVED — 67 nodes, 68 edges, plus ~20
cross-cutting ids reused by citation) and `outputs/registration/02_gap_ledger.md`.

For every cited item the Auditor re-opened its `{file, locator}` and confirmed the source supports
the claim, recording a verification status (`verified` = directly re-opened this pass and matches;
`verified-indirect` = corroborated via already-certified cross-cutting content or physical presence
of the underlying file, exact cited source not re-read; `verified-existence-only` = existence
confirmed in a third-party source, fields not sourced). Each item carries a disposition **`tier`**
(`auto` = verified + low-stakes + uncontradicted; `review` = inferred, contradicted, high-stakes, or
source-unverifiable). High-stakes operative rules (eligibility, benefit calculation, contribution
thresholds, deadlines) also carry **`NEEDS SME CERTIFICATION`**. Contradictions are in
`02_contradictions.md`; gaps in `02_gap_ledger.md`. **Read-only on sources — no source was modified.**

> **Pass history.** Pass 1 (this file's original) tiered 15 image-dependent nodes `review +
> unverifiable-tooling` because the Auditor could not open the two embedded-image `.docx` files.
> **Pass 2 (2026-07-08b, THIS pass): the coordinator extracted both `.docx` files with Bash to plain
> PNGs under `docs/_extracted/`. The Auditor Read all 29 images directly and verified their content
> against the Excavator's claims.** All 15 items are now upgraded per the results below; the tooling
> gap (gap-ledger item 12) is **RESOLVED**.

Carried-forward human gate decisions from `01_asis.md` are honoured, not re-decided:
`REG PROCESS - AS IS.docx` re-labelled as the online-portal flow (**now image-confirmed**); portal
placeholder form codes accepted; R400F5/R400F5A/R400F6 R0 logged as an accepted gap; C100F1A/F200F1
CS R0 deferred to `contributions` (confirmed); `REG-SYS-1`↔`esched.nis.org.gy` stays provisional.

---

## Verification method and source-access reality (READ THIS FIRST)

| Source | Re-open result | Consequence |
|---|---|---|
| `REGISTRATION FORMS NIS.docx` | **READ** (`read_resource`). | REG-BR-1, REG-BR-2, REG-ACT-10 **verified exact**. |
| `NIS number generation logic.txt` | **READ** — full `CHK_FOR_UPDATE`. | REG-BR-4 **verified byte-for-byte**; exact match to certified cross-cutting BR-17. |
| `Document flow for the insured person.docx` | **READ**. | REG-PROC-3, REG-ACT-2, E-23/24/25 **verified**; intent sentence confirmed routed to gap ledger. |
| `Document flow for the self employed insured person.docx` | **READ**. | REG-PROC-4, REG-ACT-3, E-26/27/28/29 **verified**; C100F1A/F200F1 deferral + 15th-of-month + intent sentences confirmed. |
| `Document flow for the Voluntary Contributor.docx` | **READ**. | REG-PROC-5, REG-ACT-4/9, E-30/31/32/33 **verified**. |
| `Document Summary - Mandatory.txt` | **READ**. | REG-BR-3 **verified exact**; the 3 change-request sentences confirmed intent (gap item 9). |
| `FORM_R400F1_R1...pdf` | **READ**. | REG-PROC-6, REG-ACT-1, REG-E-22 (required-docs box) **verified exact**. |
| `FORM_R400F4A_R0...pdf` | **READ**. | REG-PROC-7, REG-ACT-5/6/7/8, s.31 Cap.36:01 basis **verified exact**. |
| `FORM R400F2 R0...pdf` | **READ**. | REG-PROC-8; **existence** of R400F5/R400F5A/R400F6 (REG-FRM-3/4/5) **verified** in the letter body. |
| `FORM_R400F13_R0...pdf` / `FORM_R400F23A_R0...pdf` | **READ**. | REG-FRM-1, REG-FRM-2, REG-ACT-11, REG-ACT-12 **verified exact**. |
| cross-cutting `01_asis.md` (DE-1..DE-18) | **READ**. | REG-DE-13..30 field **counts** cross-checked — all 18 match exactly. |
| **`REG PROCESS - AS IS.docx` → `docs/_extracted/reg_process_as_is/word/media/image1..9.png`** | **READ all 9 PNGs directly** (coordinator-extracted). | REG-SYS-1, REG-PROC-1/2/9/10, REG-FRM-6/7/8/9 **verified exact vs images** — every field, help-text and button confirmed (incl. the employer login's distinct "Electronic Schedule Submission username" help). |
| **`REGISTRATION Database structure.docx` → `docs/_extracted/reg_db_structure/word/media/image1..20.png`** | **READ all 20 PNGs directly**. | REG-DE-13..30 **granular field name / TYPE / SCALE / PICTURE verified exact vs images**; REG-BR-5 asterisk-index convention confirmed (incl. composite indexes IP_TRANSFER SSN*+OLDSSN*, ER_MASTER REGNO*/NAME*/TRADE_NAME*). |
| `Document Summary.txt` (descriptor for the 11 lookup tables) | **NOT RE-SURFACED** via search. | REG-DE-1..11 → `verified-indirect` (at least `INCOMING_DOCUMENTS_TO_NIS.TXT` physically confirmed present). |
| `ROLE_SECURITY_ACCESS_MATRIX - Registration.xlsx` | not re-opened (known grant-cell gap). | REG-DE-12 structure-only → `review`. |

**No citation was found to be fabricated or mismatched — in either pass.** Across ~90 individual
field/type/picture cells re-read off the 20 schema images and every field/help-text on the 9 portal
screens, the extraction in `01_asis.md` matched the source **exactly**. The VC eligibility counts +
1-year deadline, the full `CHK_FOR_UPDATE` check-digit algorithm, all six PDF form/process sources,
and the 18-table schema all verified clean. **0 fabrications, 0 mismatches, 0 contradictions.**

### Image verification detail (pass 2)

**Portal (`reg_process_as_is`, image1-9):**
- image1-3 → REG-FRM-6 (IP "Create new account"): Username/E-mail/Password/Confirm + Full Name/DOB
  (YYYY/MM/DD)/Mother's Maiden Name/Place of Birth/Current Location (country dropdown, "Afghanistan")
  + NIS Number (format A1234567)/Self-Employed (Yes/No, default No) + CAPTCHA + "Create new account"
  button — **all present, help-text verbatim.**
- image4-5 → REG-FRM-7 (IP Log in / Request new password) — Username/Password/reset.
- image6-7 → REG-FRM-8 (ER "Create new account"): intro text + Employer Registration Number/E-mail/
  Password/Confirm + Business Name/Address/Contact Person/Telephone/Position + "Create new account"
  (no CAPTCHA — button immediately after Position, confirming the Excavator's "genuinely end of form").
- image8-9 → REG-FRM-9 (ER Log in / Request new password) — login help reads "...Electronic Schedule
  Submission username", distinct from the IP login help, exactly as the Excavator flagged.
- REG-SYS-1 (Drupal-style "User account" module, orange/cream NIS branding, two account types) and
  REG-PROC-9/10 (self-registration flows) **confirmed**. The **re-labelling** (portal, not the paper
  registration process) is now positively image-confirmed.

**Schemas (`reg_db_structure`, image1-20):** every one of REG-DE-13..30 matched field-for-field —
IP_MASTER (17), IP_BASIC (46, images 2-3), IP_BASIC2 (11), IP_TIN (2), IP_EMPLOYER (6), IP_NOTES (4),
IP_SELF_EMPLOYED (8), IP_SELF_EMPLOYED2 (3), IP_TEMP_TO_PERM (2), IP_CHANGE_NAME (14), IP_DEPEND (6),
IP_TRANSFER (4), ER_MASTER (6), ER_BASIC (38, images 15-16), ER_BASIC2 (10), ER_OWNER (4), ER_TIN (2),
ER_NOTES (4). Types/pictures spot-verified on every table (e.g. `SSN CHAR X(9)`, `DATE_OF_BIRTH DATE
DD-MMM-YYYY`, `FIRST_3_YEARS_CONTRIB NUM 2,0,2 ^,^^^,^^^.^^`, `REGNO NUM ^^^^^^`, `EXP_MTHLY_INCOME
NUM 2,0,2 ^^,^^^,^^^.^^`). Counts still match certified cross-cutting DE-1..DE-18 exactly (see below).

### Cross-check: REG-DE-13..30 field counts vs certified cross-cutting DE-1..DE-18 (task item 2)

Confirmed against `outputs/cross-cutting/01_asis.md` (D3-sourced, certified `auto`): all 18 counts
identical — IP 17,46,11,2,6,4,8,3,2,14,6,4 / ER 6,38,10,4,2,4. **Zero contradiction.** In pass 2 the
per-field TYPE/PICTURE detail was **additionally** verified against the source images (previously
`verified-indirect` on counts only) — so REG-DE-13..30 are now `verified` in full.

---

## Node tiers

| id | type | tier | verification | note |
|---|---|---|---|---|
| REG-PROC-1 | Process | auto | verified (image) | "Employee Registration Process Flow" title; body = IP portal screens (image1-5). Re-labelling image-confirmed. |
| REG-PROC-2 | Process | auto | verified (image) | "Employer Registration Process" title; body = ER portal screens (image6-9). |
| REG-PROC-3 | Process | auto | verified | Insured-person flow; R400F4 → R400F13/R400F23/R400F23A. |
| REG-PROC-4 | Process | auto | verified | Self-employed flow; R400F4A → R400F2A/R400F2A-1; C100F1A/F200F1 correctly deferred. |
| REG-PROC-5 | Process | auto | verified | VC flow; R400F1 VC → R400F5 VC / R400F6 VC / R400F7 VC, GM-signed. |
| REG-PROC-6 | Process | auto | verified | R400F1 back "FOR OFFICIAL USE ONLY" checklist exact. |
| REG-PROC-7 | Process | auto | verified | R400F4A back: Inspector (s.31) → Senior Inspector (Georgetown only) → Chief Inspector/Office Mgr/Supervisor → Records Officer. Procedural/organizational, not benefit/eligibility stakes. |
| REG-PROC-8 | Process | auto | verified | R400F2 letter: encloses R400F5/R400F5A (triplicate) + R400F4 per employee; issues R400F6 cards. |
| REG-PROC-9 | Process | auto | verified (image) | IP portal account self-registration (image1-5). |
| REG-PROC-10 | Process | auto | verified (image) | ER portal account self-registration (image6-9). |
| REG-FRM-1 | Form | review | verified | R400F13 R0 field set exact vs PDF. `review` per form-field-certification guardrail. |
| REG-FRM-2 | Form | review | verified | R400F23A R0 field set exact vs PDF. `review` per form-field guardrail. |
| REG-FRM-3 | Form | review | verified-existence-only | R400F5 R0 existence confirmed in R400F2 letter; fields not sourced (accepted gap). |
| REG-FRM-4 | Form | review | verified-existence-only | R400F5A R0 existence confirmed; fields not sourced (accepted gap). |
| REG-FRM-5 | Form | review | verified-existence-only | R400F6 R0 (card) existence confirmed; layout not sourced (accepted gap). |
| REG-FRM-6 | Form | review | verified (image) | IP create-account screen exact vs image1-3. `review` per form-field guardrail; placeholder code `PORTAL-IP-CREATE-ACCOUNT` human-accepted. |
| REG-FRM-7 | Form | review | verified (image) | IP login/reset exact vs image4-5. `review` per form-field guardrail. |
| REG-FRM-8 | Form | review | verified (image) | ER create-account screen exact vs image6-7. `review` per form-field guardrail. |
| REG-FRM-9 | Form | review | verified (image) | ER login/reset exact vs image8-9 (esched help-text confirmed). `review` per form-field guardrail. |
| REG-BR-1 | BusinessRule | review · **NEEDS SME CERTIFICATION** | verified | VC eligibility: ≥100 paid contributions + apply within 1 year (eligibility+deadline). Exact vs source; corroborates certified BR-27/BR-28 → SME sign-off quick. |
| REG-BR-2 | BusinessRule | review | verified | Required documents per registration type. Triple-corroborated (REGISTRATION FORMS NIS + R400F1 box + FRM-46). Administrative gate — `review`, no SME. |
| REG-BR-3 | BusinessRule | auto | verified | Printed forms carry ISO numbers + revision date. Exact vs `Document Summary - Mandatory.txt`. Low-stakes convention. |
| REG-BR-4 | BusinessRule | review · **NEEDS SME CERTIFICATION** | verified | `CHK_FOR_UPDATE` Luhn algorithm — byte-for-byte; exact match to certified BR-17. Number-generation integrity load-bearing → SME (quick confirm). |
| REG-BR-5 | BusinessRule | auto | verified (image) | Asterisk index convention — confirmed by the `*` markers throughout the 20 schema images (single + composite indexes). Low-stakes documentation convention. |
| REG-DE-1 | DataEntity | review | verified-indirect | COUNTRIES-TXT; descriptor source not re-surfaced. |
| REG-DE-2 | DataEntity | review | verified-indirect | DOCUMENTS_USED_FOR_VERIFICATION-TXT. |
| REG-DE-3 | DataEntity | review | verified-indirect | INCOMING_DOCUMENTS_TO_NIS-TXT — underlying file physically confirmed present. |
| REG-DE-4 | DataEntity | review | verified-indirect | INTERNAL_NIS_DEPARTMENTS-TXT. |
| REG-DE-5 | DataEntity | review | verified-indirect | MARITAL_STATUS-TXT. |
| REG-DE-6 | DataEntity | review | verified-indirect | NIS_LOCAL_OFFICES-TXT. |
| REG-DE-7 | DataEntity | review | verified-indirect | OCCUPATION_CLASSIFICATIONS-TXT. |
| REG-DE-8 | DataEntity | review | verified-indirect | REGIONS_OF_GUYANA-TXT. |
| REG-DE-9 | DataEntity | review | verified-indirect | SECTOR_CODES-TXT. |
| REG-DE-10 | DataEntity | review | verified-indirect | WARDS_DISTRICTS_IN_GUYANA-TXT. |
| REG-DE-11 | DataEntity | review | verified-indirect | ILO_INDUSTRIAL_CLASSES-TXT. |
| REG-DE-12 | DataEntity | review | verified-structure-only | Role/security matrix structure only; grant cells unreadable (known gap). |
| REG-DE-13 | DataEntity | auto | verified (image) | IP_MASTER, 17 fields — image1 exact; count matches certified DE-1. |
| REG-DE-14 | DataEntity | auto | verified (image) | IP_BASIC, 46 fields — images 2-3 exact; matches DE-2. |
| REG-DE-15 | DataEntity | auto | verified (image) | IP_BASIC2, 11 — image4; matches DE-3. |
| REG-DE-16 | DataEntity | auto | verified (image) | IP_TIN, 2 — image5; matches DE-4. |
| REG-DE-17 | DataEntity | auto | verified (image) | IP_EMPLOYER, 6 — image6; matches DE-5. |
| REG-DE-18 | DataEntity | auto | verified (image) | IP_NOTES, 4 — image7; matches DE-6. |
| REG-DE-19 | DataEntity | auto | verified (image) | IP_SELF_EMPLOYED, 8 — image8; matches DE-7. |
| REG-DE-20 | DataEntity | auto | verified (image) | IP_SELF_EMPLOYED2, 3 — image9; matches DE-8. |
| REG-DE-21 | DataEntity | auto | verified (image) | IP_TEMP_TO_PERM, 2 — image10; matches DE-9. |
| REG-DE-22 | DataEntity | auto | verified (image) | IP_CHANGE_NAME, 14 — image11; matches DE-10. |
| REG-DE-23 | DataEntity | auto | verified (image) | IP_DEPEND, 6 — image12; matches DE-11. |
| REG-DE-24 | DataEntity | auto | verified (image) | IP_TRANSFER, 4 (SSN*+OLDSSN* composite) — image13; matches DE-12. |
| REG-DE-25 | DataEntity | auto | verified (image) | ER_MASTER, 6 (REGNO*/NAME*/TRADE_NAME*) — image14; matches DE-13. |
| REG-DE-26 | DataEntity | auto | verified (image) | ER_BASIC, 38 — images 15-16; matches DE-14. |
| REG-DE-27 | DataEntity | auto | verified (image) | ER_BASIC2, 10 — image17; matches DE-15. |
| REG-DE-28 | DataEntity | auto | verified (image) | ER_OWNER, 4 — image18; matches DE-16. |
| REG-DE-29 | DataEntity | auto | verified (image) | ER_TIN, 2 — image19; matches DE-17. |
| REG-DE-30 | DataEntity | auto | verified (image) | ER_NOTES, 4 — image20; matches DE-18. |
| REG-SYS-1 | System | review | verified (image) | Portal + all 6 screens verified in-image. **Kept `review` because the node text bundles the `esched.nis.org.gy` domain identification, which stays PROVISIONAL per human decision** (the "Electronic Schedule Submission" wording is now in-image, but the domain name is not) — that sub-claim is not certified. |
| REG-ACT-1 | Actor | auto | verified | Employer (R400F1). |
| REG-ACT-2 | Actor | auto | verified | Employed Person (insured-person flow). |
| REG-ACT-3 | Actor | auto | verified | Self-Employed Person (self-employed flow). |
| REG-ACT-4 | Actor | auto | verified | Voluntary Contributor (VC flow). |
| REG-ACT-5 | Actor | auto | verified | Inspector, s.31 (R400F4A back). |
| REG-ACT-6 | Actor | auto | verified | Senior Inspector, Georgetown only (R400F4A back). |
| REG-ACT-7 | Actor | auto | verified | Chief Inspector/Office Manager/Supervisor (R400F4A back). |
| REG-ACT-8 | Actor | auto | verified | Records Officer (R400F4A back). |
| REG-ACT-9 | Actor | auto | verified | General Manager (R400F2 letter + VC flow). |
| REG-ACT-10 | Actor | auto | verified | Records Section (REGISTRATION FORMS NIS header). |
| REG-ACT-11 | Actor | auto | verified | Supervisor - Registration (R400F13 + R400F23A For Official Use). |
| REG-ACT-12 | Actor | auto | verified | Dispatch Clerk (R400F13 For Official Use). |

### Node tier counts (pass 2)
- **AUTO = 42** — REG-PROC-1..10 (10), REG-BR-3/5 (2), REG-DE-13..30 (18), REG-ACT-1..12 (12).
- **REVIEW = 25** — REG-FRM-1..9 (9), REG-BR-1/2/4 (3), REG-DE-1..12 (12), REG-SYS-1 (1).
- **Total = 67.** Fabricated/mismatch (dropped) = **0**.
- **NEEDS SME CERTIFICATION = 2** — REG-BR-1, REG-BR-4 (both corroborate already-certified cross-cutting rules).

Change vs pass 1: AUTO 19 → 42 (+23: the 4 portal processes, REG-BR-5, and REG-DE-13..30 all moved
up once the images were verified). REVIEW 48 → 25. SME unchanged (2). The forms (REG-FRM-1..9) stay
`review` on the standing form-field-certification guardrail despite being verified — the human may
choose to batch the six verified simple screens (FRM-6/7/8/9 + FRM-1/2) at the gate.

---

## Edge tiers

- **AUTO = 56** — E-1..E-16 (employer/self-employed/notification workflow), E-21..E-33 (document
  flows, VC steps, cross-references), **E-38/39/40/41/43/44/45/46 (portal structural — now
  image-verified)**, **E-50..E-67 (18 schema-enrichment edges — now image-verified exact against
  certified cross-cutting DE-1..DE-18)**, E-68 (REG-BR-5 applies-to schemas — image-verified).
- **REVIEW = 12** — E-17, E-18 (touch SME node REG-BR-4), E-19, E-20 (touch SME node REG-BR-1),
  E-34 (reference lookups → DE-97, cross-source; endpoints DE-5..10 still `review`), E-35 (D7 not
  re-opened; verified-indirect), E-36 (REG-39 governance deferred), E-37 (role matrix unreadable),
  **E-42, E-47 (portal "presupposes-completion-of" — an inference, not stated in-image), E-48, E-49
  (portal-key ↔ legacy-key cross-reference bridges — inferred identity)**.
- **Total = 68.**

Change vs pass 1: AUTO 29 → 56 (+27: portal structural + schema-enrichment edges upgraded on image
verification). REVIEW 39 → 12.

> **Deliverable-integrity fix (task item 3):** the machine-readable ```json``` block in `01_asis.md`
> contains only **65** edges — it omits **REG-E-28, REG-E-29** (PROC-4 → C100F1A / F200F1) and
> **REG-E-34** (reference lookups → DE-97), all present in the prose Edge tables. The exact patch is
> specified in `02_gap_ledger.md` (item 13) and at the gate below. **The Auditor is scoped read-only
> on `01_asis.md` (it is the Excavator's artifact; the golden rule requires corrections to flow
> backward via a scoped re-emit, not a downstream/cross-stage hand-edit) and has only a whole-file
> `Write` tool — so it has NOT rewritten the 505-line approved artifact. The 3-edge patch is handed
> back for application at the Excavator stage / by the coordinator before the Composer runs.**

---

## Quarantined (fabricated / mismatch)

**None.** Every cited item — including all 29 now-readable images — matched its source exactly.

---

## GATE — AWAITING HUMAN REVIEW

**Fabricated / mismatch citations:** **NONE**, in either pass. Pass 2 directly Read all 29
coordinator-extracted PNGs and confirmed every portal field/help-text and every schema
field/type/picture matches `01_asis.md` exactly (0 fabrications, 0 mismatches).

**Tooling gap (RESOLVED):** the two embedded-image `.docx` files are now verified via
`docs/_extracted/`. The 15 previously `unverifiable-tooling` items are upgraded — the 4 portal
processes, REG-BR-5, and REG-DE-13..30 to `auto`; the 4 portal forms to `verified` (`review` retained
per the form-field guardrail); REG-SYS-1 to `verified` (`review` retained for the provisional esched
identification only).

**Contradictions:** **NONE** (see `02_contradictions.md`). All cross-source checks agree.

**NEEDS SME CERTIFICATION (2 nodes) — an uncertified high-stakes rule may not pass to the Composer:**
- **REG-BR-1** — VC eligibility: ≥100 paid contributions + apply within 1 year (eligibility+deadline);
  corroborates certified cross-cutting BR-27/BR-28.
- **REG-BR-4** — NIS-number `CHK_FOR_UPDATE` algorithm; corroborates certified cross-cutting BR-17.

**Deliverable-integrity item for backward fix (task item 3):** JSON edge block missing REG-E-28,
REG-E-29, REG-E-34 — exact patch in `02_gap_ledger.md` item 13; apply at the Excavator stage before
the Composer consumes the JSON. Not done by the Auditor (read-only on `01_asis.md`; whole-file-Write
corruption risk on the approved artifact).

**Tier counts:** AUTO = **42 nodes + 56 edges** (awaiting sampling-rate sign-off) · REVIEW =
**25 nodes + 12 edges**, of which **2 nodes carry NEEDS SME CERTIFICATION** · Total = 67 nodes + 68 edges ·
Fabricated/mismatch = 0.

**Context for the decision gate (not filled by the Auditor, per guardrail):** the coordinator relayed
that the human is comfortable with a **10% auto-carry sampling rate** and **quick sign-off on
verified-exact SME items** (consistent with the cross-cutting precedent). Per the standing rule, the
Auditor does **not** set the SAMPLING RATE / BATCH DECISION or perform the SME certification — those
fields are left blank for the human to formally set at the decision gate.

### Human gate decisions (recorded 2026-07-08)

1. **REG-BR-1 and REG-BR-4 — CERTIFIED.** Both verified exact against source, both corroborate
   already-certified cross-cutting rules (BR-27/BR-28 and BR-17 respectively). Human accepts the
   Auditor's verification as sufficient; no further SME review needed.
2. **Auto-carry sampling rate: 10%**, consistent with the cross-cutting precedent.
3. **JSON edge patch — applied** (see `02_gap_ledger.md` item 13, now CLOSED). `01_asis.md`'s JSON
   block is validated at 68 edges, matching the prose.

**GATE: APPROVED.** All blocking items resolved: 0 fabricated/mismatch citations, 0 contradictions,
both SME-flagged items certified, and the JSON deliverable-integrity fix applied. Ready for the
Arbiter.
