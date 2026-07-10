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
*Coverage (traceability):* NFR-11 (residency incl. backups); protects the sole-minter/no-collision invariant; national-record resilience.
*Blockers:* SOFT-02 (RPO/RTO values TBC with NIS).
```
