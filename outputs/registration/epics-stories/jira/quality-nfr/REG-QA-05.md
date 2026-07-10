# STORY REG-QA-05 — Programme | Go-live readiness gate (GATE-GOLIVE)

**Summary:** `Programme | REG-QA-05 | Go-live readiness gate (GATE-GOLIVE) — legal & compliance sign-off`
**Issue Type:** Story · **Parent (Epic):** Quality & NFR Verification · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Highest

**Description:**
```
*Description:* A tracked programme milestone that owns the go-live blockers. Feature stories may be built and demoed, but NO production launch until this gate clears.
*Layer / Team:* Programme / Legal / NIS.
*Owns:*
- BLK-01 / NFR-03 — a legally reviewed Privacy Policy & Terms of Use is in force.
- BLK-02 / NFR-04 — the GM digital-signature legal standing (standard / CA / platform) is resolved.
- Data-residency (NFR-11) verification passed (see REG-QA-01) and accessibility (NFR-01, REG-QA-02) passed.
*Acceptance Criteria:*
- Given readiness review, then production go-live is blocked until: Privacy Policy & Terms in force; GM digital-signature legal standing resolved; the data-residency negative test (REG-QA-01) and accessibility conformance (REG-QA-02) pass.
- Given any item outstanding, then the gate is RED and launch is withheld.
*Coverage (traceability):* NFR-03, NFR-04, NFR-11, NFR-01; GATE-GOLIVE; owns BLK-01, BLK-02.
*Blockers:* BLK-01, BLK-02 (external — NIS legal / GM office).
```
