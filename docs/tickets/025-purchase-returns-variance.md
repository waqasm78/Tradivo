---
id: 25
title: Purchase returns with return variance
phase: 5
status: todo
attempts: 0
depends_on: [19, 24]
---
## Goal
Return goods to a supplier against a posted bill. Stock leaves at the current average, so the
average stays correct. The supplier is credited what we paid, and the difference becomes a
`PurchaseReturnVariance` that the P&L reports.

## PRD references
PUR-4, PUR-5, INV-3, INV-4, PAR-5, DOC-2, DOC-6, AUD-1.

## Acceptance criteria
- [ ] A `PurchaseReturn` (`PR-000001`) references one posted `PurchaseBill`. Its lines reference bill lines, and posting requires `PurchaseReturns.Post`.
- [ ] Per bill line, returned base quantity ≤ received − already returned (PUR-4). Exceeding it is rejected with both quantities shown.
- [ ] Return quantity is also limited by stock on hand (INV-4). It is rejected when stock is insufficient.
- [ ] Stock leaves at the current average, which doesn't change (INV-3). The supplier ledger is debited at the original net unit cost (PUR-5).
- [ ] Gain example: bill line at 99.0000 per pc, current average 96.3529, return 4 pcs. Stock value out = round2(4 × 96.3529) = 385.41, supplier debit = 396.00, variance = +10.59 (gain).
- [ ] Loss example: original 99.0000, average 105.0000, return 4 pcs. Stock value out 420.00, supplier debit 396.00, variance −24.00 (loss).
- [ ] The variance is stored per return line as a `PurchaseReturnVariance` record (amount, business date, source) for 042.
- [ ] The supplier debit first reduces the original bill's open item outstanding amount. Any remainder becomes a supplier advance (PAR-5).
- [ ] Movements, ledger, open item change, variance records and audit are written in one transaction (DOC-2).
- [ ] Reversing a posted purchase return (019 framework) brings stock back in at the return movement's unit cost (019 rule for outbound). It mirrors the supplier debit and the open-item change, and records an opposite `PurchaseReturnVariance`, so the return's net P&L effect becomes 0.00 (DOC-3).

## Required tests
- Unit: variance calculation for gain, loss and zero.
- Integration (PostgreSQL): both worked examples with exact decimals; two returns that together exceed the received quantity (the second is rejected); return blocked by insufficient stock; return against a fully paid bill creates a supplier advance of 396.00; average unchanged after the return; reversing the gain-example return restores stock and the supplier balance, with net variance 0.00; 403 for a Cashier.

## Out of scope
- Reversing the bill: 026. P&L use of variance: 042.

## Attempt log
