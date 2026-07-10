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
*Technical Context:*
- Gate enforces AD-16 (phase-order invariant): no production go-live before the Phase 0 legal gate clears — Privacy Policy (NFR-03) and GM digital-signature legal standing (NFR-04) — regardless of what feature stories are demo-ready.
- BLK-01/BLK-02 (epics.md) are the tracked blocker IDs this gate owns; both are external (NIS legal / GM office), design-around-not-resolved per ARCHITECTURE-SPINE.md "Deferred".
- Also confirm at gate review: exact platform patch versions are pinned (ARCHITECTURE-SPINE.md "Deferred" / Stack) — PostgreSQL 16/17/18 (avoid 14 — EOL Nov 2026), Mule 4.x LTS/Edge channel, Mayan EDMS 4.11.x, React current LTS — an EOL PostgreSQL 14 in production is itself a go-live risk.
- Depends on REG-QA-01 (AD-20 data-residency negative test) and REG-QA-02 (WCAG 2.1 AA) both passing green before the gate can turn from RED.
*Coverage (traceability):* NFR-03, NFR-04, NFR-11, NFR-01; GATE-GOLIVE; owns BLK-01, BLK-02.
*Blockers:* BLK-01, BLK-02 (external — NIS legal / GM office).
```
