---
id: 34
title: POS sale posting through the idempotent sync API
phase: 7
status: todo
attempts: 0
depends_on: [28, 33]
---
## Goal
Complete a till sale and post it through the single sync endpoint that offline sales will also
use. Each bill carries a client GUID and a per-till number, so sending it twice never posts it twice.

## PRD references
POS-5, POS-6, POS-7, POS-9 (offline flag), PAR-3, PAR-4, PAR-7, SAL-2, SAL-3, INV-4, DOC-6, CLAUDE.md Offline POS.

## Acceptance criteria
- [ ] The till assigns each sale a client GUID and the next per-till number (`T01-000123`). The sequence is persisted in IndexedDB before the sale is shown as complete, so numbers never repeat after a crash (POS-7).
- [ ] `POST /api/pos/v1/sales` accepts:
  - GUID, till number, shift, sale time, price level and customer
  - lines, discounts and payments, with approval tokens
  - `capturedOffline: bool`

  It posts a `PosSale` through 028's posting use case, with the same COGS, stock, ledger and audit, and no duplicated logic.
- [ ] Idempotency (POS-7): the GUID is unique in the DB.
  - Replaying the same GUID and payload returns 200 with the original document id and number, and no second posting.
  - The same GUID with a different payload returns 409.
  - The till number is unique per till.
- [ ] Price level is Retail by default. Wholesale requires choosing a customer (POS-5).
- [ ] Payment (POS-6, PAR-4):
  - Split across methods, and non-cash needs a reference.
  - Change shown for cash. Example: due 1,234.50, cash tendered 1,500.00 → change 265.50, and the sale records cash 1,234.50.
- [ ] Credit (an unpaid part) is only possible when `capturedOffline = false`, through 023's check. A credit sale with `capturedOffline = true` is rejected, and so is any unpaid amount for `WalkInCustomer` (POS-9, PAR-7).
- [ ] Discounts use 027's `IPricingPolicy`. Above the cashier's limit, a manager approves on the till with username + password through 023 (online only).
- [ ] An online sale (`capturedOffline = false`) with insufficient stock is rejected back to the cashier with the product and available quantity (INV-4), and the cart stays editable. Offline handling is 039.
- [ ] Business date = the sale time in `Asia/Karachi`. A sale time more than 5 minutes in the future is rejected.
- [ ] Cash taken increases the shift's expected cash (032).
- [ ] If the till gets no response, it retries with the same GUID. It shows the bill as complete only after a 200.

## Required tests
- Unit: change calculation; till number sequencing; payload hash used for the 409 check.
- Integration (PostgreSQL + WebApplicationFactory): post then replay (one document, same number); same GUID with a different payload → 409; offline-flagged credit sale rejected; online credit sale over the limit rejected, passes with override; insufficient stock rejected online; two tills selling the last unit concurrently (one posts, one rejected); shift expected cash updated; 401 without session.

## Out of scope
- Receipt printing: 035. Refunds: 036. Offline queue and upload: 038. SyncException: 039.

## Attempt log
