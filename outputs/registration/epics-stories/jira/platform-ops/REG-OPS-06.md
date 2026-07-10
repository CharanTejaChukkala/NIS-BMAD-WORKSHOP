# STORY REG-OPS-06 — Data | ODS & Mayan backup, restore & DR (in-country)

**Summary:** `Data | REG-OPS-06 | ODS & Mayan backup, tested restore & DR — in-country`
**Issue Type:** Story · **Parent (Epic):** Platform & Operations · **Project:** GNP1 · **Labels:** NISPHASE-1 · **Priority:** High

**Description:**
```
*Description:* The ODS is the national registration record and Mayan holds the evidence documents — both need automated backup, TESTED restore, and a DR posture. Sovereignty applies to backups too: they must remain in Guyana.
*Layer / Team:* Data / DevOps.
*Scope:* automated scheduled backups of the ODS (PostgreSQL: full + WAL/point-in-time) and Mayan (documents + metadata); restore procedures exercised on a schedule, not just written; DR posture (standby/replica) per the agreed RPO/RTO; backup encryption + access control; the allocation ledger and counter are part of the backup set (losing them breaks the no-collision guarantee).
*Acceptance Criteria:*
- Given the backup schedule, then ODS and Mayan are backed up automatically and backups are encrypted, access-controlled, and stored IN GUYANA (no foreign region/cloud).
- Given a restore test, then a full restore to a clean environment is exercised periodically and proves the registration data, documents, allocation ledger and counter come back consistent (numbers still unique, ledger states intact).
- Given a DR event, then recovery meets the agreed RPO/RTO (values TBC with NIS).
- Given a restore, then the reconciliation job can verify post-restore parity against the ledger.
*Technical Context:*
- Stack (ARCHITECTURE-SPINE Stack table): PostgreSQL 16/17/18 for the ODS (avoid 14 — EOL Nov 2026); Mayan EDMS 4.11.x — both on-prem per the AD-6 trust-zone model.
- Critical backup set (§4): `reg_counter` (single-row `next_base`, locked `FOR NO KEY UPDATE` — not a SEQUENCE) and `reg_allocation_ledger` (`case_id` UNIQUE idempotency key; `state` PENDING_ACK|ISSUED|REPLICATED|RECONCILED) — losing either breaks the no-collision/no-double-mint invariant (AD-4/AD-14); full+WAL/PITR backups must capture both consistently alongside `reg_person`/`reg_employer`/`reg_identifier`.
- Post-restore verification should re-run the same operational reconciliation path: `sys-ods GET /ledger/{case_id}` + `sys-nims GET /reconcile`, honoring the AD-11 settlement-clock distinction (orphaned vs lagged) so a fresh restore isn't misread as a parity breach.
- Residency (AD-20): backups must stay in Guyana — the same sovereignty rule that keeps PII in ODS/Mayan on-prem; no foreign-region/cloud backup target is permitted.
- RPO/RTO values are not numerically fixed in the architecture docs (SOFT-02 / Deferred-adjacent) — confirm with NIS.
*Coverage (traceability):* NFR-11 (residency incl. backups); protects the sole-minter/no-collision invariant; national-record resilience.
*Blockers:* SOFT-02 (RPO/RTO values TBC with NIS).
```
