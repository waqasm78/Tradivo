---
id: 38
title: Offline sale queue and shifts, background upload, status indicator
phase: 8
status: todo
attempts: 0
depends_on: [34, 37]
---
## Goal
The till keeps selling with no server: completed sales are queued durably in IndexedDB and
uploaded through the idempotent sync API (034) as soon as the server is reachable.

## PRD references
POS-7, POS-8, POS-9, POS-11, CLAUDE.md "Offline POS"

## Acceptance criteria
- [ ] When the sync API is unreachable, completing a sale writes it to the IndexedDB queue (GUID,
      till number, UTC sale time, cashier, shift, lines, payments, status `Queued`) **before** the receipt prints. (POS-7)
- [ ] The till number series (`T01-000123`) continues offline. The counter is updated in the same IndexedDB
      transaction as the bill, so numbers never repeat or skip across browser restarts. (POS-7, DOC-6)
- [ ] Offline, the credit payment option is unavailable and discounts above the cashier's own limit are rejected locally. (POS-9)
- [ ] The delta sync also caches customers (id, name, phone, no balances), so Wholesale level can be used offline with a selected customer. (POS-5)
- [ ] The uploader sends queued bills oldest first, one at a time, with exponential backoff capped at 60 s.
      `Posted` → `Synced`; a server `SyncException` → `Exception` (visible on the till). The server
      also rejects credit on an offline bill, as a `SyncException` with reason `CreditNotAllowed`.
- [ ] The queue survives closing the browser and rebooting the device. A bill leaves `Queued` only after
      the server acknowledges it. `Synced` bills are kept 30 days, then purged.
- [ ] Shifts work offline: opening and closing a shift (float, counted cash) is queued like a bill,
      and uploaded before any bill that belongs to it. The server accepts them idempotently by GUID. (POS-3)
- [ ] The status indicator shows Online/Offline, the queued count and the last successful sync time,
      and warns when the oldest queued bill is older than 24 h. (POS-8)
- [ ] The server posts an offline bill with business date = the till's sale time in `Asia/Karachi`, with COGS at the average at posting.
- [ ] The receipt for an offline sale shows an `OFFLINE` mark. (POS-11)

## Required tests
- Unit: queue state transitions, backoff schedule, number series continuity after a simulated restart.
- Integration (PostgreSQL, Testcontainers): replaying the same GUID 3 times posts once and returns
  the identical result; a sale at `2026-12-31T19:30:00Z` gets business date `2027-01-01`, and one at
  `2026-12-31T18:59:59Z` gets `2026-12-31`; an offline bill with credit becomes a `SyncException`.
- Browser (Playwright): go offline → sell 3 bills → close and reopen the browser → the queue still holds 3 →
  go online → all 3 posted exactly once, numbers consecutive, indicator shows 0 queued.

## Out of scope
SyncException resolution UI (039), concurrency/stress tests (040), receipt layout itself (035).

## Attempt log
