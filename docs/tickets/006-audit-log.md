---
id: 6
title: "Audit log: append-only entries and admin viewer"
phase: 1
status: todo
attempts: 0
depends_on: [5]
---
## Goal
Provide one audit service that every later use case calls inside its transaction, make audit rows
impossible to change, and let an Admin search them.

## PRD references
AUD-1, AUD-2; `CLAUDE.md` Data and time (append-only audit), Security standards (no secrets in logs).

## Acceptance criteria
- [ ] `AuditEntry`: Id, UtcTime, UserId, UserName, Action, EntityType, EntityId, BeforeJson, AfterJson, IpAddress, DeviceId (nullable). Table `audit_entries` added by a migration.
- [ ] `IAuditLog.Record(action, entityType, entityId, before, after)` (Application) adds the entry to the current `DbContext`, so it commits or rolls back with the use case transaction. There is no separate SaveChanges.
- [ ] Current user, IP and device come from an `ICurrentActor` abstraction. Background jobs record actor `system`.
- [ ] AUD-2: no code path updates or deletes audit rows. A PostgreSQL trigger raises an error on `UPDATE` or `DELETE` of `audit_entries`, and a test proves that raw SQL updates fail.
- [ ] Sensitive members are never serialized into Before/After: password hash, security stamp, POS PIN hash, tokens. Redaction uses an attribute (`[AuditIgnore]`) plus a deny-list of names.
- [ ] Audit hooks added now: sign-in success, sign-in failure (attempted username, no password), sign-out, user created, roles changed, user deactivated/reactivated, password reset forced.
- [ ] Admin viewer (`Audit.View`): filter by user, action, entity type, entity id and UTC date range, shown in business time. Newest first, paged at 50 rows; before/after shown as a readable diff.
- [ ] Viewing a page of 50 from 1,000,000 rows takes ≤ 500 ms, with indexes on (UtcTime), (EntityType, EntityId) and (UserId, UtcTime).

## Required tests
- Integration (Data.Tests): an entry written in a rolled-back transaction is absent; in a committed one, present.
- Integration: raw `UPDATE audit_entries` and `DELETE` both fail via the trigger.
- Unit: redaction removes `PasswordHash`, `SecurityStamp`, `PosPinHash` from serialized objects.
- Integration (Web.Tests): failed sign-in writes an entry without the password; a Manager gets 403 on the viewer.

## Out of scope
Audit hooks for later features (each later ticket adds its own); log shipping; audit export.

## Attempt log
