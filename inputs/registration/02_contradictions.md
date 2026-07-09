# 02 — Contradictions: Registration (Auditor)

Every conflict across sources, recorded with **both** sides — never merged, never resolved by the
Auditor. Input: `outputs/registration/01_asis.md` and the cited sources, cross-checked against the
certified cross-cutting set (`outputs/cross-cutting/02_certified.md` / `01_asis.md`).

## Result: NO CONTRADICTIONS FOUND

Every cross-source check in the registration slice **agrees** — confirmed across both Auditor passes
(pass 1: readable text/PDF/docx sources; pass 2, 2026-07-08b: the 29 coordinator-extracted PNGs from
the two embedded-image `.docx` files). The registration slice is heavily corroborative (multiple
independent sources describe the same rules), and in each case the values line up:

| Claim | Source A | Source B (and C) | Outcome |
|---|---|---|---|
| VC eligibility — ≥100 paid contributions + apply within 1 year | REG-BR-1 `{REGISTRATION FORMS NIS.docx, "VOLUNTARY CONTRIBUTION"}` — "AT LEAST 100 PAID CONTRIBUTIONS", "WITHIN ONE {1} YEAR" | certified cross-cutting BR-27 (≥100 contributions) + BR-28 (before the 52nd contribution week after ceasing = 1 year) `{Persons Abroad & VC Regs reg 6}`; also FRM-46 rows 13-16 | **Agree.** 1 year ≡ 52nd contribution week. No conflict. |
| NIS-number generation algorithm | REG-BR-4 `{NIS number generation logic.txt}` — verified `CHK_FOR_UPDATE` procedure | certified cross-cutting BR-17 `{D9 DOC4_NIS_Number_Logic}` | **Agree, byte-for-byte** (Luhn doubling at positions 1/3/5/7, −9 on ≥10, check = 10−(sum mod 10) or 0, A=odd/B=even, TB_NEXT_NEWNO lock+increment). |
| Legacy-table field counts + types (18 tables) | REG-DE-13..30 `{REGISTRATION Database structure.docx, image1-20}` — **now image-verified** | certified cross-cutting DE-1..DE-18 `{D3}` | **Agree** — all 18 counts identical (17,46,11,2,6,4,8,3,2,14,6,4 / 6,38,10,4,2,4); per-field types/pictures verified in-image. |
| Required documents at registration | REG-BR-2 `{REGISTRATION FORMS NIS.docx}` | R400F1 required-docs box (FRM-2) + FRM-46 | **Agree** (TIN certificate, business registration/incorporation, ID, birth certificate). |
| Employer bulk-registration form set | REG-PROC-8 `{FORM R400F2 R0 letter}` | R400F1 back-page checklist (REG-PROC-6) "R400F2 R0, R400F4 R0 AND R400F5 R0. ISSUED" | **Agree.** |
| Portal screens = online self-service (not paper registration) | REG-SYS-1 / REG-PROC-1/2/9/10 / REG-FRM-6/7/8/9 `{REG PROCESS - AS IS.docx, image1-9}` — **now image-verified** | node titles ("Employee/Employer Registration Process") | **Agree with the human-confirmed re-labelling** — the images show portal account screens, not the paper flow; the title-vs-content distinction is a flagged re-labelling, not a source contradiction. |

### Not contradictions — uncertainties carried forward (for visibility)

These are **open uncertainties / provisional identifications**, not conflicts between two asserted
facts. They live in `02_gap_ledger.md`, recorded here only so the decision gate sees them alongside
the (empty) contradiction set:

- **REG-SYS-1 ↔ `esched.nis.org.gy`** — corroborating-but-not-certain (human decision: stays
  provisional). Pass 2 confirmed the "Electronic Schedule Submission username" help text in-image,
  but the domain name itself is not in-source. No competing source asserts a *different* identity; it
  is simply unconfirmed.
- **Portal-screen form codes** (REG-FRM-6/7/8/9) — human-accepted placeholders; no official code
  conflicts with them, none exists.

### Cross-capability boundary (confirmed, not a conflict)

- `C100F1A CS R0` / `F200F1 CS R0` referenced by the self-employed flow but deferred to
  `contributions` — human-confirmed correct. Recorded so both slices see the boundary and neither
  silently drops it. (See gap-ledger item 13 — the JSON re-emit must restore REG-E-28/E-29 so this
  boundary link survives into the Composer's contract.)
