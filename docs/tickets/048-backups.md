---
id: 48
title: Backups: scheduled, on demand, retention
phase: 10
status: todo
attempts: 0
depends_on: [6, 7]
---
## Goal
The database is backed up automatically every day and on demand, without exposing credentials, keeping the last 30 backups.

## PRD references
ADM-1, ADM-2, ADM-4, AUD-1

## Acceptance criteria
- [ ] Settings: `pg_dump` path, backup folder, daily time (`Asia/Karachi`) and retention (default 30). The path and folder are validated as existing and writable. (ADM-4)
- [ ] A hosted service runs `pg_dump -Fc` daily at the set time into `tradivo-YYYYMMDD-HHmmss.dump`. (ADM-1)
- [ ] If the server was off at the scheduled time and the last success is older than 24 h, a backup runs at startup.
- [ ] After a success, only files matching the backup name pattern in the folder are pruned, keeping the newest 30. Other files are never touched.
- [ ] "Back up now" needs `Backup.Run`. Only one backup runs at a time; a second request gets "backup already running". (ADM-2)
- [ ] The backup list shows date, size, duration, result, trigger (schedule/user). A failure stores the
      exit code and sanitized stderr and sets a flag for the dashboard (050). (ADM-2)
- [ ] The DB password reaches `pg_dump` only through the `PGPASSWORD` environment variable of the child
      process. It never appears in arguments, logs, the backup record or exceptions. (ADM-4)
- [ ] Every backup (success or failure) writes an `AuditEntry`. (AUD-1)

## Required tests
- Unit: scheduling with a fake clock (runs at the time; catch-up after 24 h); retention pruning keeps 30 and ignores foreign files; argument builder never contains the password.
- Integration (PostgreSQL, Testcontainers): a real `pg_dump` (PostgreSQL 17 client tools required on
  PATH; if missing, the test **fails** with a clear message, never skips) produces a restorable file > 0 bytes.
- Integration: concurrent "back up now" requests → one runs; authorization (Manager can run, Cashier 403).
- Integration: a forced failure (bad path) records failure and audit; logs contain no password.

## Out of scope
Restore (049), dashboard tile (050), backup encryption (PRD open question 2).

## Attempt log
