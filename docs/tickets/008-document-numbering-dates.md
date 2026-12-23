---
id: 8
title: Document numbering and document dates
phase: 1
status: todo
attempts: 0
depends_on: [7]
---
## Goal
Give every posted document a gapless number per type and location, and enforce the shared document
date rules, as reusable services that all posting use cases call.

## PRD references
DOC-5, DOC-6; DOC-2 (one transaction).

## Acceptance criteria
- [ ] `DocumentType` enum with prefixes: `OpeningStock OS`, `StockAdjustment SA`, `PurchaseBill PB`, `PurchaseReturn PR`, `SalesInvoice SI`, `SalesReturn SR`, `Expense EX`, `CustomerReceipt CR`, `SupplierPayment SP`, `Reversal RV`. Till series are separate (034).
- [ ] `IDocumentNumberer.NextAsync(type, locationId, ct)` must run inside the posting transaction. It increments a counter row with `UPDATE … RETURNING` and returns e.g. `PB-000001`. The number grows past 6 digits (`PB-1000000`).
- [ ] Gapless: a posting transaction that rolls back doesn't consume a number. Numbers are assigned only at posting; drafts have no number (UI shows "Draft").
- [ ] Missing counter rows are created on demand without races (`INSERT … ON CONFLICT DO NOTHING`).
- [ ] DOC-5: `IDocumentDateRule.Validate(date, user)`. Default is the business date today; a future date is rejected; a past date needs `Documents.Backdate`, otherwise it fails with "You can't back-date documents".
- [ ] A unique DB index on (type, location, number) backs the counter.

## Required tests
- Integration (Data.Tests, Testcontainers): 20 parallel transactions each take a number and commit. Result: numbers 1..20, no duplicates, no gaps.
- Integration: take a number then roll back; the next committed number is the same one.
- Integration: 10 parallel, 3 of which roll back → committed numbers are exactly 1..7.
- Unit: date rule matrix (today / yesterday with and without permission / tomorrow) with a fake clock at the midnight boundary.
- Unit: formatting (`PB-000001`, `PB-999999`, `PB-1000000`).

## Out of scope
Document lifecycle and reversal (019), per-till numbering (034).

## Attempt log
