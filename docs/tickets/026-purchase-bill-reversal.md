---
id: 26
title: Purchase bill reversal
phase: 5
status: todo
attempts: 0
depends_on: [19, 24]
---
## Goal
Let a manager cancel a wrongly posted purchase bill with a reversing document, using the
reversal framework from 019. The bill itself never changes.

## PRD references
DOC-3, DOC-4, INV-3, INV-4, PUR-5, PAR-5, AUD-1.

## Acceptance criteria
- [ ] Reversing requires `Documents.Reverse` and a non-empty reason. Others get 403 (DOC-3).
- [ ] The reversal posts a `Reversal` document dated on the reversal date. It links to the bill, and the bill's status becomes `Reversed` (DOC-4). A second reversal of the same bill is rejected.
- [ ] Reversal is rejected if any posted `PurchaseReturn` exists against the bill (reverse those first). The message names the returns.
- [ ] Stock for each line leaves at the current average (INV-3). It is rejected if stock on hand < the bill's base quantity for any line (INV-4).
- [ ] The supplier ledger is debited the bill total. The difference between the bill's inbound value and the outbound value at the current average is recorded as `PurchaseReturnVariance`, the same treatment as PUR-5.
- [ ] Example: bill of 24 pcs at 99.0000 (2,376.00), current average 96.3529, so stock value out = round2(24 × 96.3529) = 2,312.47, supplier debit 2,376.00, variance +63.53.
- [ ] Payments allocated to the bill are de-allocated and become an unallocated supplier advance (DOC-3). The payments themselves are unchanged.
- [ ] Everything is written in one transaction with an `AuditEntry` holding the reason.

## Required tests
- Integration (PostgreSQL): the example with exact decimals; reversal blocked by insufficient stock (stock sold in between); blocked by an existing return; double reversal rejected; a partially paid bill (1,000.00 allocated) becomes an advance of 1,000.00; the bill row unchanged except status/link; 403 for a Storekeeper.

## Out of scope
- Reversing purchase returns: 025. Reversing payments: 022.
- Sales reversal: 030.

## Attempt log
