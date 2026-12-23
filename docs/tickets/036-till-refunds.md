---
id: 36
title: Refunds at the till
phase: 7
status: todo
attempts: 0
depends_on: [29, 34]
---
## Goal
Let a cashier refund items from an earlier sale by scanning its receipt. The till posts a
`SalesReturn` through 029's use case, and cash refunds reduce the shift's expected cash.

## PRD references
SAL-4, SAL-5, POS-9 (refunds), POS-7, POS-3, PAR-7, §4 (`Returns.Post`, `Returns.Unreferenced`).

## Acceptance criteria
- [ ] The cashier scans the receipt's Code128 bill number (035) or types it. The till looks the sale up first in its local cache of this till's sales, then on the server (POS-9). Unknown numbers show a clear message.
- [ ] The refund screen shows each original line with quantity sold, already returned and returnable. Entering more than returnable is blocked (SAL-4).
- [ ] The refund amount uses 029's net-paid-per-unit rule. Example: 10 pcs at 50.00 with a 20.00 bill discount share, returning 3 → 144.00.
- [ ] The refund is paid by cash or the original non-cash method with a reference. Walk-in sales can't be credited to an account (PAR-7). A named customer's account credit is allowed only online.
- [ ] Each refund carries a client GUID. `POST /api/pos/v1/returns` is idempotent: a replay returns the original return, and a different payload with the same GUID returns 409. It posts through 029's use case without duplicating logic.
- [ ] A cash refund reduces the shift's expected cash. Example: float 5,000.00 + cash sales 1,234.50 − cash refund 144.00 = expected 6,090.50.
- [ ] Requires `Returns.Post`. Unreferenced refunds at the till require a manager with `Returns.Unreferenced` to approve via 023 (online only).
- [ ] A refund receipt prints with the 035 layout, titled "REFUND" and referencing the original bill number.

## Required tests
- Integration (PostgreSQL + WebApplicationFactory): refund 3 of 10 (exact 144.00, stock +3 at the original cost); a second refund exceeding the remainder is rejected; replay of the same GUID posts once; same GUID with a different payload → 409; shift expected cash 6,090.50; unreferenced refund without approval → rejected.
- bUnit: refund screen limits and the lookup-local-then-server flow (server mocked).

## Out of scope
- Queuing refunds while offline: 038. SyncException for refunds: 039. Day-end report: 044.

## Attempt log
