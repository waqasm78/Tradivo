---
id: 19
title: Reversal framework; reversing opening stock and adjustments
phase: 3
status: todo
attempts: 0
depends_on: [15, 16]
---
## Goal
Build the one generic way to cancel a posted document (a linked, posted reversal that mirrors every
effect) and apply it to opening stock and stock adjustments. Later document types plug in handlers.

## PRD references
DOC-1, DOC-2, DOC-3, DOC-4, DOC-5, DOC-6; INV-3, INV-4; `CLAUDE.md` Documents.

## Acceptance criteria
- [ ] `ReverseDocument(documentType, documentId, reason)` use case requires `Documents.Reverse` and a reason of ≥ 5 chars. It runs in one transaction (DOC-2).
- [ ] An `IReversalHandler` per document type provides the effects to mirror. 019 implements handlers for `OpeningStock` and `StockAdjustment`; 026, 030, 041 and others add their own without changing the framework.
- [ ] Creates a posted `Reversal` document (`RV-000001`) with reason, date (DOC-5 rules; never before the original's date), and a link to the original. The original becomes `Reversed` and links to the reversal (DOC-4). Both show the link in the UI.
- [ ] Stock mirroring, one opposite movement per original movement:
  - reversing an **inbound** posts an outbound at the **current average** (INV-3)
  - reversing an **outbound** posts an inbound at the **original movement's unit cost**, consistent with SAL-4
  - movement values feed `StockWriteOffs` for adjustment reversals
- [ ] Rejections, with nothing written: reversing a draft, an already-reversed document, or a `Reversal` itself; a reversal that would make stock negative (INV-4); no permission.
- [ ] Examples:
  - opening 10 @ 100.0000, then adjustment decrease 4 (out at 100.0000). Reversing the adjustment → in 4 @ 100.0000, balance 10 @ 100.0000.
  - with balance 6 after that decrease, reversing the opening stock (out 10) → rejected `stock.insufficient` (available 6, requested 10).
- [ ] Writes `AuditEntry` for the reversal and for the original's status change. Reversal numbers are gapless per DOC-6.

## Required tests
- Integration (Testcontainers): both examples with exact balances; reversal and original linked both ways.
- Integration: double reversal rejected; reversing a reversal rejected; reversing a draft rejected.
- Integration: Storekeeper gets 403; a reason of < 5 chars rejected; date before the original rejected.
- Integration: a reversal rejected for stock leaves the original `Posted` and consumes no `RV` number.
- Unit: a handler registry test, where each reversible document type registers exactly one handler.

## Out of scope
Ledger-effect mirroring (handlers added with 021+), purchase/sales reversal (026, 030).

## Attempt log
