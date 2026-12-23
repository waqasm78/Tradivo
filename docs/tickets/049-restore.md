---
id: 49
title: Restore with safety backup and maintenance mode
phase: 10
status: todo
attempts: 0
depends_on: [48]
---
## Goal
An admin can safely restore a backup. A safety backup is taken first, all users and tills are held
off, and a failure leaves the database unchanged.

## PRD references
ADM-3, ADM-4, §8 Backup, POS-8, AUD-1

## Acceptance criteria
- [ ] Restore needs `Backup.Restore` (Admin only), the admin's password re-entered, and the backup file name typed exactly. (ADM-3)
- [ ] The confirmation warns: "Everything posted after <backup time> will be lost."
- [ ] Order: safety backup (abort if it fails) → maintenance mode → terminate other DB connections →
      `pg_restore --clean --if-exists --single-transaction` → apply pending EF migrations → leave maintenance mode.
- [ ] In maintenance mode, other back-office users see a maintenance page, and the POS sync API returns 503,
      so tills keep selling offline and queue. (POS-8)
- [ ] A backup whose schema is newer than the app (unknown migrations) is refused before anything changes.
- [ ] If `pg_restore` fails, the single transaction rolls back, the database is unchanged, the error is shown, and maintenance mode ends.
- [ ] After a restore, the catalog version is bumped so every till does a full catalog resync.
- [ ] An `AuditEntry` for the restore is written in the restored database, plus a log line with the backup name and result. (AUD-1)

## Required tests
- Integration (PostgreSQL, Testcontainers) **restore into a throwaway DB**: data A → backup → add data B → restore → only A exists; the safety backup file exists.
- Integration: wrong password → rejected; mismatched file name → rejected; Manager → 403.
- Integration: a corrupted backup file → DB unchanged (row counts equal before and after), maintenance off.
- Integration: during maintenance, the sync API returns 503 and a back-office page returns the maintenance page.
- Integration: a backup taken at an older migration restores and is migrated to current.

## Out of scope
Scheduled backups (048), backup encryption, restoring to another server.

## Attempt log
