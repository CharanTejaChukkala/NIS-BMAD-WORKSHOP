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
*Technical Context:*
- Every channel (online, offline-queued, officer-assisted) must converge on the SAME Experience API operations — `POST /registrations` (create case + ODS draft ref) and `POST /registrations/{id}/submit` (Interface_Data_Design.md §2.1) — never a parallel/ungoverned entry point.
- Officer-assisted capture runs through the officer PII panel (Keycloak `officer-pii-panel` client, §5), calling the same role-scoped Experience API PII endpoints (`GET/PUT /persons/{ref}`, `GET/PUT /employers/{ref}`, §2.1) client-side (AD-20) as any other officer session.
- Because `sys-ods POST /allocate` mints a number only once per `case_id` (idempotent, AD-4/AD-14), an offline-then-synced or officer-captured registration cannot double-mint even if resubmitted — the shared ODS minter is what makes "same governed pipeline" true, not the channel.
- No new endpoints are introduced by this story — it governs which existing Experience API path serves as the front door per channel.
*Coverage (traceability):* NFR-01 (inclusion / assisted-digital), BM-12; converge-on-governed-pipeline invariant.
*Blockers:* none (design applies across every online-only journey).
```
