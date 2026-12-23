---
id: 17
title: Stock count to draft adjustment
phase: 3
status: todo
attempts: 0
depends_on: [16]
---
## Goal
Support physical stock counts: staff enter counted quantities, and the system turns the differences
into a draft stock adjustment for a manager to review and post. The count itself never moves stock.

## PRD references
INV-8, INV-6 (`CountCorrection`), INV-7.

## Acceptance criteria
- [ ] `StockCount` (status `Open|Finished|Cancelled`, scope: all active products / a category / selected products, created by, started time) with lines (Product, counted quantity entered in any of the product's units, converted to base under CAT-3).
- [ ] Requires `Stock.AdjustDraft`. Several users can enter lines on an open count, which uses xmin concurrency per line.
- [ ] A product can be entered as several unit lines that are summed. Example: 1 box (factor 10) + 5 pc → counted 15 pc.
- [ ] "Finish count" reads each counted product's current balance and creates **one draft `StockAdjustment`** with reason `CountCorrection`: an increase for counted > system, a decrease for counted < system, no line for equal. Example: system 18, counted 15 → Decrease 3.
- [ ] Products in the scope that were never entered are listed for confirmation before finishing. The user chooses "treat as 0" or "skip".
- [ ] The adjustment shows system quantity at count time, counted quantity and difference. It links back to the count.
- [ ] A counted product with system balance 0 and counted > 0 creates an increase line that needs an entered cost before posting (016 rule).
- [ ] Finished/cancelled counts are read-only. Finishing writes an `AuditEntry`.

## Required tests
- Integration (Testcontainers): count with increase, decrease and equal products → draft with exactly 2 lines and the right directions/quantities.
- Integration: multi-unit entry sums correctly; fractional kg counts (2.350 kg) accepted; 1.5 box rejected.
- Integration: never-entered products, "treat as 0" option → decrease to 0 line.
- Integration: finishing doesn't change any balance (no movements written).
- Integration: Cashier gets 403.

## Out of scope
Blind counts or freezing stock during counts, mobile scanning app (post-v1).

## Attempt log
