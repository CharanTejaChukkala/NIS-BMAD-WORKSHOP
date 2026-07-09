# 02 — Gap Ledger: Registration (Excavator)

Uncited/unreadable items and intent-leaning sentences routed out of `01_asis.md`. Per the
Excavator's mode discipline, forward-looking sentences found inside as-is documents are **not**
recorded as as-is fact — they are logged here for the Listener.

## A. Unreadable / partial-extraction documents (as-is, high-value)

1. ~~**`REG PROCESS - AS IS.docx`**~~ — **CLOSED 2026-07-08.** Re-supplied locally by a human and
   re-extracted this pass: the `.docx` was unzipped as a zip archive and all 9 embedded PNG images
   under `word/media/` were viewed directly (no OCR/conversion needed — plain PNG, readable text).
   **Resolution:** the document's actual content is 9 screenshots of an online self-service web
   portal ("Create new account" / "Log in" / "Request new password"), not a diagram of the paper
   registration process. Full transcription is now in `01_asis.md` as `REG-SYS-1` (System),
   `REG-PROC-9`/`REG-PROC-10` (Processes), and `REG-FRM-6/7/8/9` (Forms, every field captured).
   **Important finding carried to the gate:** this document, despite being titled and registry-
   flagged as THE as-is registration process, does not depict how a person obtains an NIS Number or
   Employer Registration Number in the first place (that remains `REG-PROC-3/6/7/8`) — it depicts
   the downstream self-service portal account creation for someone who already holds one.
   **>> Auditor note (pass 2, 2026-07-08b): RE-VERIFIED. All 9 PNGs Read directly from
   `docs/_extracted/reg_process_as_is/word/media/` — content matches the transcription EXACTLY,
   including the portal re-labelling. See item 12 (now RESOLVED).**
2. ~~**`REGISTRATION Database structure.docx`**~~ — **CLOSED 2026-07-08.** Re-supplied locally by a
   human and re-extracted this pass: the `.docx` was unzipped and all 20 embedded PNG images were
   viewed directly. **Resolution:** the document is 18 legacy-table field-layout screen-prints (12
   under "INSURED PERSON (IP)", 6 under "EMPLOYER (ER)"), each showing `TYPE`/`SCALE`/`DEC`/
   `PICTURE` for every field. Full transcription is now in `01_asis.md` as `REG-DE-13`..`REG-DE-30`.
   Every field count cross-checked exactly against cross-cutting `DE-1`..`DE-18`.
   **>> Auditor note (pass 2, 2026-07-08b): RE-VERIFIED. All 20 PNGs Read directly from
   `docs/_extracted/reg_db_structure/word/media/` — every field name / TYPE / SCALE / PICTURE and the
   asterisk index markers match EXACTLY. See item 12 (now RESOLVED).**
3. **`NIS Card Template.PNG`** (`NIS - External/Discovery/NIS Card/`, registry: as-is / reference /
   registration, med). An image of the physical Social Security Card. Not OCR'd this pass. **Still
   open.** If the physical card's field layout matters to the to-be design, a dedicated
   OCR/visual-inspection pass should be scoped.
4. **`ROLE_SECURITY_ACCESS_MATRIX - Registration.xlsx`** (registry: as-is / reference / registration,
   med). The role and action headers extracted cleanly, but the actual grant cells (which role has
   which permission) did not extract — likely checkbox/X marks or cell-fill the text reader drops.
   **Still open. Action needed:** open the spreadsheet directly (not via the text-flattening reader)
   to read cell values/fills, or ask the SME to reconstruct the grant matrix. Access-control content;
   should not be assumed either way.

## B. Reference tables described but not individually opened/sampled

`Document Summary.txt` (R8) describes 11 registration reference lookup TXT files by name and purpose
(Countries, Documents_used_for_verification, Incoming_documents_to_nis, Internal_nis_departments,
Marital_status, NIS_local_offices, Occupation_classifications, Regions_of_Guyana, Sector_codes,
Wards_districts_in_Guyana, ILO_industrial_classes). Existence/purpose attested (REG-DE-1..REG-DE-11).
**None of the 11 files' actual row content was opened/sampled.** If a downstream stage needs the
actual code lists, that is a scoped re-open of these specific `.TXT` files. **Still open.**
**>> Auditor note: see item 14 — descriptor `Document Summary.txt` itself could not be re-surfaced.**

## C. Cross-capability deferrals (correctly out of scope for `registration`)

5. **`FORM_C100F1A_CS_R0` (Statement of Income – Self-Employed)** and **`F200F1 CS R0`
   (Self-Employed Contribution Schedule)** — referenced by the self-employed flow but registry-
   classified `capability: contributions`. Cross-referenced only (`REG-E-28`, `REG-E-29`).
   **Still open** (human-confirmed correct; see item 13 — REG-E-28/E-29 are also missing from the
   JSON block and must be re-emitted so the boundary link is not silently lost).

## D. Forms referenced but not found as standalone documents

6. **`R400F5 R0`**, **`R400F5A R0`**, **`R400F6 R0`** — all three described inside the
   `FORM R400F2 R0- Notification of Registration of Employer.pdf` letter, but no standalone copy
   found in the corpus. Logged as `attested (existence-only)` (`REG-FRM-3/4/5`). **Still open**
   (human decision: logged as a gap, not chased further). **>> Auditor note: existence of all three
   re-confirmed in the R400F2 letter body; fields remain unsourced.**

## E. Intent-leaning sentences routed out of the as-is graph (for the Listener)

**>> Auditor note (2026-07-08): all four sentences re-read at source and confirmed correctly
classified as intent, not as-is — mode discipline verified clean.**

7. *"These forms can be placed as links on the insured person's portal as these are activities that
   may be done over time."* — both `Document flow for the insured person.docx` and the self-employed
   equivalent, re R400F13/R400F23/R400F23A (and C100F1A/F200F1). Portal/self-service design intent —
   route to Listener. **Note:** now interesting in light of `REG-SYS-1` — a self-service portal
   already exists as-is, so this may be a request to extend the *existing* portal.
8. *"The options must also exist for the forms (in fillable pdf formats) to be printed or submitted
   to NIS as a digital submission."* — self-employed flow. Digital-submission capability is intent —
   route to Listener.
9. *"We request that an additional field be included that captures the 'Trade Name'..."* (Employer
   form) and *"We request that the following additional fields be included: telephone number
   (landline), cell phone number and email address."* (Self-Employed form) — from
   `Document Summary - Mandatory.txt` (Daniel Thomas → Ana). Explicit change requests — route to
   Listener/enhancement backlog. Third form "(c) EMPLOYED PERSON'S APPLICATION FOR REGISTRATION"
   carried no request sentence — incomplete-source gap. **>> Auditor note: confirmed verbatim at
   source — item (c) genuinely has no request sentence in the email body.**

## F. Minor gaps from the 2026-07-08 scoped re-run

10. **Portal-screen Forms have no official NIS form code.** `REG-FRM-6/7/8/9` use descriptive
    placeholders (e.g. `PORTAL-IP-CREATE-ACCOUNT`). **Human decision: accepted as-is for now.**
11. **`REG-SYS-1` identification with `esched.nis.org.gy` is not certain.** The employer login help
    text ("...Electronic Schedule Submission username") corroborates the domain, but no domain/system
    name appears inside the document itself. **Human decision: stays provisional.** **>> Auditor note
    (pass 2): the "Electronic Schedule Submission username" wording is now positively confirmed
    in-image (image8), but the domain `esched.nis.org.gy` still does not appear in-source — the
    identification remains provisional. REG-SYS-1 kept `review` for this reason.**

## G. Items opened by the Auditor pass (2026-07-08 / 2026-07-08b)

12. ~~**AUDITOR TOOLING GAP — the two embedded-image `.docx` files cannot be re-verified.**~~
    **RESOLVED 2026-07-08b.** The coordinator (who has Bash) extracted both `.docx` files to plain
    PNGs under `docs/_extracted/reg_process_as_is/word/media/image1..9.png` and
    `docs/_extracted/reg_db_structure/word/media/image1..20.png`. The Auditor **Read all 29 images
    directly** and verified their content against `01_asis.md`: **0 fabrications, 0 mismatches.** The
    15 previously `unverifiable-tooling` items are upgraded in `02_certified.md` — REG-PROC-1/2/9/10,
    REG-BR-5 and REG-DE-13..30 → `auto`; REG-FRM-6/7/8/9 → `verified` (`review` retained per the
    form-field guardrail); REG-SYS-1 → `verified` (`review` retained only for the provisional esched
    identification, item 11). **Closed.**

13. **JSON edge block is missing 3 edges present in the prose.** `01_asis.md`'s machine-readable
    ```json``` block contains 65 edges; it omits **REG-E-28, REG-E-29** (PROC-4 cross-references to
    C100F1A / F200F1 — contributions) and **REG-E-34** (reference lookups populate cross-cutting
    DE-97), all present in the prose Edge tables (68 edges). The Composer consumes the JSON as the map
    contract, so these would silently drop. Not a source contradiction — a deliverable
    self-consistency defect. **Exact patch (edges already exist in the prose, verbatim):**
    - insert after the `REG-E-27` object:
      `{"id":"REG-E-28","from":"REG-PROC-4","relation":"cross-references-out-of-scope","to":"C100F1A CS R0"},`
      `{"id":"REG-E-29","from":"REG-PROC-4","relation":"cross-references-out-of-scope","to":"F200F1 CS R0"},`
    - insert after the `REG-E-33` object:
      `{"id":"REG-E-34","from":["REG-DE-5","REG-DE-6","REG-DE-7","REG-DE-8","REG-DE-9","REG-DE-10"],"relation":"populate-fields-of","to":"DE-97"},`
    **Status: CLOSED (2026-07-08).** Patch applied verbatim to `01_asis.md`'s JSON block by the
    orchestrator (a targeted 3-line insert, not a rewrite of the approved file); re-validated via
    `python3 -c "json.loads(...)"` — 68 edges present, including REG-E-28/29/34. The Auditor did
    **not** apply it itself: per the golden rule corrections flow backward via a scoped re-emit (not
    a cross-stage hand-edit of the Excavator's approved `01_asis.md`), and the Auditor has only a
    whole-file `Write` tool (rewriting the 505-line approved artifact risked corruption). Applied
    directly by the orchestrator instead, as a minimal targeted patch, before the Composer runs.

14. **`Document Summary.txt` (descriptor for REG-DE-1..11) not re-surfaced.** SharePoint search did
    not return the descriptor file this pass (only `Document Summary - Mandatory.txt`, a different
    document). Existence of the underlying tables is **partially** corroborated — at least
    `INCOMING_DOCUMENTS_TO_NIS.TXT` is physically present under `NIS - External/Discovery/Registration/`.
    REG-DE-1..11 tiered `review` (`verified-indirect`). Overlaps with item B. **Open.**

## Summary

- 2 previously unreadable image `.docx` documents — Excavator-closed and now **Auditor-RE-VERIFIED**
  against the coordinator-extracted PNGs (item 12 RESOLVED; 0 fabrications/mismatches).
- 2 unreadable/partial as-is items **still open**: `NIS Card Template.PNG` (not OCR'd) and
  `ROLE_SECURITY_ACCESS_MATRIX - Registration.xlsx` (grant cells unreadable).
- 11 reference tables attested by description only, not individually sampled — still open (+ item 14:
  descriptor file itself not re-surfaced).
- 2 cross-capability deferrals — still open (human-confirmed correct; tied to item 13 JSON fix).
- 3 forms attested by reference only — still open (existence re-confirmed).
- 4 intent-leaning sentences routed to the Listener — Auditor-confirmed correctly classified.
- 2 minor scoped-re-run gaps (portal codes; esched identification) — human-dispositioned.
- Auditor items: 12 (tooling gap) RESOLVED; 13 (JSON edge omission) fix specified, awaiting backward
  application; 14 (descriptor not re-surfaced) open.

**Net open items after the Auditor pass (2026-07-08b): 8** — `NIS Card Template.PNG`,
`ROLE_SECURITY_ACCESS_MATRIX` grants, reference-table row content (incl. item 14 descriptor),
cross-capability deferral confirmation, R400F5/R400F5A/R400F6 field content, intent-sentence group
(→ Listener), the two minor scoped-re-run items, and item 13 (JSON re-emit). Item 12 is closed.
