# EPIC — Quality & NFR Verification

**Summary:** `Epic | Quality & NFR Verification — make the invariants executable`
**Issue Type:** Epic · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

> Cross-cutting; gates Phase-1 acceptance. A feature story is "done" only when the relevant check passes.

**Description:**
```
*Goal:* Executable verification of the NFR invariants feature ACs assert but don't test — data-residency negative test, WCAG 2.1 AA, low-bandwidth performance, and the end-to-end issuance-saga/idempotency harness.
*Coverage:* NFR-01 | NFR-02 | NFR-11 | AD (officer-gated mint / sole-minter / idempotent saga / PII residency).
```

## Attachments (upload to the Jira epic before/at push)

> Reference documents the child stories cite but do not embed. Staged in `jira/_attachments/`. Attach these to the Jira epic so devs/testers need nothing outside Jira.

- [SPEC.md](../_attachments/SPEC.md) — specification kernel
- [glossary.md](../_attachments/glossary.md) — canonical terms
- [prd.md](../_attachments/prd.md) — product requirements (FRs/NFRs)
- [ARCHITECTURE-SPINE.md](../_attachments/ARCHITECTURE-SPINE.md) — architecture invariants (AD-*)
- [Interface_Data_Design.md](../_attachments/Interface_Data_Design.md) — API/interface & data design
- [EXPERIENCE.md](../_attachments/EXPERIENCE.md) — UX screen inventory & state matrix
