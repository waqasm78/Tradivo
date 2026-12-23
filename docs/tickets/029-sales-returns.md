---
id: 29
title: Sales returns, referenced and unreferenced
phase: 6
status: todo
attempts: 0
depends_on: [19, 28]
---
## Goal
Accept goods back from customers. Returns against an original sale restore stock at the
original cost and refund the price actually paid. Returns with no original are a controlled exception.

## PRD references
SAL-4, SAL-5, INV-2, PAR-5, PAR-7, DOC-2, DOC-6, AUD-1.

## Acceptance criteria
- [ ] A `SalesReturn` (`SR-000001`) referencing a posted `SalesInvoice` or `PosSale` needs `Returns.Post`. Lines reference original lines (SAL-4).
- [ ] Per original line, returned base quantity ≤ sold − already returned. Exceeding it is rejected with both quantities shown.
- [ ] Stock comes back at the original line's unit cost, which updates the average by the INV-2 formula. Return COGS example: original cost 96.3529, return 3 pcs → round2(3 × 96.3529) = 289.06.
- [ ] The refund equals the net price actually paid per base unit. Example: original line of 10 pcs at 50.00 with a bill discount share of 20.00 → net 480.00 → 48.00 per pc. Returning 3 pcs refunds 144.00.
- [ ] Refund by one or more payment methods (non-cash need a reference), or credited to the customer account. Account credit reduces the original document's open item first, and the remainder becomes an advance (PAR-5). `WalkInCustomer` can't receive account credit (PAR-7).
- [ ] An unreferenced return needs `Returns.Unreferenced` (SAL-5). Stock comes back at the current average, or at an entered cost > 0 when stock is 0. The refund uses the current retail price of the chosen unit.
- [ ] Movements, ledger, open-item changes, refund payments and audit are written in one transaction (DOC-2).
- [ ] Reversing a posted sales return (019 framework) issues the stock again at the current average (019 rule for inbound, INV-3) and needs the stock to be available (INV-4). It mirrors the account credit, or records a refund that was paid out as money received back. The returned quantity becomes available to return again. P&L (042) counts the reversal's COGS at that movement's actual cost (DOC-3).

## Required tests
- Unit: net-paid-per-unit calculation with pro-rata discount; return quantity limit.
- Integration (PostgreSQL): both worked examples with exact decimals; two partial returns totalling more than sold (the second is rejected); account credit on a fully paid invoice → advance; walk-in account credit rejected; unreferenced return by a Cashier → 403; unreferenced at zero stock requires a cost; average recalculated as expected; reversing a return restores the customer balance and the quantity available to return; reversing a return rejected when stock is insufficient.

## Out of scope
- Till refunds UI: 036. Sales invoice reversal: 030.

## Attempt log
