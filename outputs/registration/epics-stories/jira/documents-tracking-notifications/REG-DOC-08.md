# STORY REG-DOC-08 — Programme/UX | Assisted-digital & offline-parity channel

**Summary:** `Programme | REG-DOC-08 | Assisted-digital & offline-parity channel (no user excluded)`
**Issue Type:** Story · **Parent (Epic):** Documents/Tracking/Notifications · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** Medium

**Description:**
```
*Description:* Ensure every online-only registration journey has an assisted or offline-parity path so users without reliable access (hinterland, offshore/oil-rig, rural, in-office walk-ins) are not excluded. Cross-cutting design + operational provision (reuses the shared assisted-digital pattern, BM-12).
*Layer / Team:* Programme / UX / Ops (spans React portal offline states + officer-assisted capture in the console).
*Acceptance Criteria:*
- Given a user without reliable connectivity, then an assisted (officer-captured) or offline path exists for each Phase-1 journey and lands on the SAME governed pipeline (same case, same officer gate, same ODS minter) — never a second ungoverned front door.
- Given the React portal offline state, then submissions are queued (accept-and-acknowledge) and complete when connectivity returns.
- Given in-office assistance, then an officer can capture a registration on the applicant's behalf via the console + on-prem PII panel.
*Coverage (traceability):* NFR-01 (inclusion / assisted-digital), BM-12; converge-on-governed-pipeline invariant.
*Blockers:* none (design applies across every online-only journey).
```
