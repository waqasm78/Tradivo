---
id: 30
title: Sales invoice reversal
phase: 6
status: todo
attempts: 0
depends_on: [19, 28]
---
## Goal
Let a manager cancel a wrongly posted sales invoice or POS sale with a reversing document that
mirrors every effect. The original is never changed.

## PRD references
DOC-3, DOC-4, SAL-3, SAL-4, INV-2, PAR-5, AUD-1.

## Acceptance criteria
- [ ] Reversing requires `Documents.Reverse` and a reason. Others get 403 (DOC-3).
- [ ] It posts a `Reversal` document dated on the reversal date. It links to the original, the original's status becomes `Reversed`, and a second reversal is rejected (DOC-4).
- [ ] Reversal is rejected if any posted `SalesReturn` exists against the document. The message names the returns.
- [ ] Stock comes back at each line's recorded unit cost, as a full return would (SAL-4), and the average is recalculated by INV-2.
- [ ] Example: invoice line of 10 pcs, COGS 963.53 at 96.3529. The reversal brings 10 pcs back at 96.3529 and its COGS effect is −963.53.
- [ ] The customer ledger is credited the invoice net total, and the invoice's open item outstanding becomes 0.00.
- [ ] Payments allocated to the invoice are de-allocated and become an unallocated customer advance (DOC-3). For `WalkInCustomer`, the reversal requires recording a cash/other refund for the paid amount instead.
- [ ] Works for both `SalesInvoice` and `PosSale`. Everything is written in one transaction with an audit entry holding the reason.

## Required tests
- Integration (PostgreSQL): the example with exact decimals; invoice partly paid (3,000.00 of 8,000.00) → open item 0.00 and advance 3,000.00; walk-in reversal requires a refund; blocked by an existing return; double reversal rejected; `PosSale` reversal; 403 for a Cashier.

## Out of scope
- Reversing returns: 029. Payments: 022. Expenses: 041. P&L treatment of reversals: 042.

## Attempt log
