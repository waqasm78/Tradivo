---
id: 39
title: SyncException queue and manager resolution
phase: 8
status: todo
attempts: 0
depends_on: [38]
---
## Goal
Offline bills that break a rule on sync are held, unposted, in a `SyncException` queue that a
manager resolves, so the never-negative-stock rule holds with no exceptions.

## PRD references
POS-10, INV-4, DOC-2, DOC-5, AUD-1

## Acceptance criteria
- [ ] A failed offline posting stores a `SyncException`: full bill payload, device, till, cashier,
      GUID, reason code (`InsufficientStock`, `InactiveProduct`, `RevokedDevice`, `CreditNotAllowed`,
      `Other`) and detail (product, available qty, requested qty). It has no stock, ledger or revenue effect. (POS-10)
- [ ] Replaying the same GUID returns the existing exception and creates no duplicate.
- [ ] Users with `Sales.Post` see unresolved exceptions with filters (till, cashier, reason, date). An open count shows in the navigation.
- [ ] **Post:** re-runs full posting validation. It succeeds only if the cause is fixed (e.g. after a
      stock adjustment), keeps the till sale time as business date without needing `Documents.Backdate`,
      links the exception to the new `PosSale`, and is audited. (DOC-2, AUD-1)
- [ ] **Write off:** needs a reason and closes the exception with no stock, ledger or revenue entries.
      It is audited, and its cash amount is exposed for the day-end report (044) as "written-off offline sales".
- [ ] Resolved exceptions are read-only. Two managers resolving the same exception: one wins, the other sees a
      "already resolved" message (optimistic concurrency).
- [ ] On its next sync the till shows the bill's new status (`Posted` or `Written off`).

## Required tests
- Integration (PostgreSQL, Testcontainers): an offline sale of 5 when 3 are available becomes an exception
  and the balance stays 3; a stock adjustment of +2 then Post → balance 0, exactly one posting, business date = sale date.
- Integration: Write off → zero movements and ledger entries; reason required.
- Integration: concurrent resolution, where exactly one succeeds.
- Integration: authorization — Cashier and Storekeeper get 403 on list and resolve.
- bUnit: the list shows the reason detail "available 3, requested 5".

## Out of scope
Dashboard tile (050), day-end report presentation (044), stock adjustment UI (016).

## Attempt log
