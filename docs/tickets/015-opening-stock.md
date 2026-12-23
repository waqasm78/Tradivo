---
id: 15
title: Opening stock document and opening stock import
phase: 3
status: todo
attempts: 0
depends_on: [13, 14]
---
## Goal
Let a manager load starting stock and costs, typed in or imported from Excel, as a draft opening
stock document that posts through the stock engine. This is the first real document lifecycle.

## PRD references
INV-5, IMP-5, DOC-1, DOC-2, DOC-5, DOC-6; AUD-1.

## Acceptance criteria
- [ ] `OpeningStock` document: status (Draft/Posted/Reversed), date, note, lines (ProductUnit, Quantity in that unit, UnitCost per that unit `numeric(18,4)`), number assigned at posting (`OS-000001`).
- [ ] Draft: create, edit, delete. Posted: read-only (DOC-1), with the edit UI disabled and use cases rejecting changes.
- [ ] INV-5: a line is rejected if the product already has any movement. A product may appear only once per document. Base quantity must be > 0 and convert under CAT-3.
- [ ] Posting (`OpeningStock.Post`) in one transaction (DOC-2): validate date rule (008), assign number, post inbound movements via `IStockLedger` at base cost `Rounding.UnitCost(UnitCost / Factor)`, write `AuditEntry`.
  Example: 2 cartons (factor 120) at 1,200.0000 per carton → in 240 pc at 10.0000; value 2,400.00.
  Example: 1 box (factor 3) at 100.0000 → in 3 pc at 33.3333; value 100.00.
- [ ] If any line fails, nothing posts: no number consumed, no movement, document stays Draft.
- [ ] IMP-5: opening stock import (SKU, Unit, Quantity, UnitCost) via the 013 framework creates **one draft** document. Row errors cover unknown SKU, unit not on product, fraction violations, used products and duplicate SKUs in the file.
- [ ] UI: list (number/draft, date, status, total value with `Costs.View`), editor with product search, post button with a confirmation.

## Required tests
- Integration (Web.Tests/Application.Tests, Testcontainers): post creates movements with exact base quantities and costs from both examples.
- Integration: posting for a product with an existing movement is rejected and the whole document stays draft, with no number used.
- Integration: posted document update/delete rejected at the use case level.
- Integration: import 3 rows → 1 draft with 3 lines; import with an unknown SKU shows a row error and no draft.
- Integration: Storekeeper gets 403 on post (`OpeningStock.Post` is Admin/Manager only).

## Out of scope
Reversal of opening stock (019), adjustments (016).

## Attempt log
