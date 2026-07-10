# STORY REG-QA-03 — QA | Performance — client-side PII fetch & portal (low-bandwidth)

**Summary:** `QA | REG-QA-03 | Performance — client-side PII fetch & portal under low bandwidth`
**Issue Type:** Story · **Parent (Epic):** Quality & NFR Verification · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Verify acceptable performance of the officer PII fetch and the portal under representative Guyana connectivity.
*Layer / Team:* QA.
*Acceptance Criteria:*
- Given representative bandwidth/latency, then load/interaction times meet targets (TBD) and the panel fetch degrades gracefully (loading/timeout states); low-bandwidth/assisted mode is exercised.
*Technical Context:*
- Officer PII panel fetch under test: `GET /persons/{ref}` / `GET /employers/{ref}` (§2.1, D-01/D-02) — the client-side ODS → MuleSoft → browser path mandated by AD-20; must degrade gracefully (loading/timeout) since it cannot be cached or proxied server-side.
- Portal paths under low bandwidth: `POST /registrations`, `PATCH /registrations/{id}` (autosave), `POST /registrations/{id}/employees:bulk` (async bulk job) plus polling `GET /registrations/{id}/employees:bulk/{jobId}` for per-row results — exercise the assisted/offline convergence path (AD-15) under representative Guyana connectivity.
- Ties to NFR-01 (assisted-digital/offline parity) — low-bandwidth/assisted mode must reach the same governed pipeline and gate, not a degraded shortcut.
*Coverage (traceability):* NFR-01; client-side PII fetch performance.
*Blockers:* targets TBD.
```
