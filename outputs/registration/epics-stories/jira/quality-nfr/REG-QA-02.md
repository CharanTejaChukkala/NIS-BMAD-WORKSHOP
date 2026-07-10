# STORY REG-QA-02 — QA | Accessibility conformance (WCAG 2.1 AA)

**Summary:** `QA | REG-QA-02 | Accessibility conformance (WCAG 2.1 AA) across screens & states`
**Issue Type:** Story · **Parent (Epic):** Quality & NFR Verification · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* Automated + manual accessibility verification across all screens and their state variants (not only happy paths).
*Layer / Team:* QA / UX.
*Acceptance Criteria:*
- Given the screens and their states, then keyboard operability, screen-reader labelling, focus management, aria-live/aria-invalid, and non-colour error identification pass.
- Given names, then accented/Unicode rendering is correct.
- Error/empty/loading states are covered, not only happy paths.
*Technical Context:*
- Scope = every screen referenced against an Experience API op in §2.1: forms P-07..P-16, dashboards/status P-05/P-18, documents P-11/P-14, bulk upload P-10 (incl. per-row pass/fail states from `GET /registrations/{id}/employees:bulk/{jobId}`), notifications P-19, self-service P-20/P-21, and officer panel D-01/D-02/D-04/D-05 — plus each screen's error/empty/loading state, not just the happy path.
- Unicode/accented-name rendering targets the `reg_person` name columns (§4): `surname`, `first_name`, `middle_name`, `previous_name`, `alias_name` — full UTF-8, extended length, alias distinct from legal name (FR-33/34, Consistency Conventions "Names & text").
- Non-colour error identification and `aria-invalid`/`aria-live` apply to form validation surfaced from `GET /metadata/forms/{type}` field defs (§2.1) and to the bulk-upload per-row validation results.
*Coverage (traceability):* NFR-01; accessibility floor.
*Blockers:* NIS brand (final contrast).
```
