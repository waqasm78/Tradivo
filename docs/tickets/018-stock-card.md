---
id: 18
title: Stock card
phase: 3
status: todo
attempts: 0
depends_on: [14]
---
## Goal
Show stock on hand for all products and a per-product stock card listing every movement, with
running quantity and average cost, so anyone can trace how a balance and cost came about.

## PRD references
INV-9, INV-1; §4 `Costs.View`, `Catalog.View`.

## Acceptance criteria
- [ ] Stock on hand page (`Catalog.View`) lists active products with SKU, name, category, quantity in the base unit, plus a display in the largest pack unit (e.g. `365 pc = 3 carton 0 box 5 pc` for factors 120/10/1). It has search, category filter and paging at 50, plus average cost and stock value columns shown only with `Costs.View`.
- [ ] Stock card per product with a date range filter:
  - an **opening row** with `QuantityAfter`/`AverageCostAfter` of the last movement before `from` (0 if none)
  - one row per movement in time order: business date, document type + number (linked), in qty, out qty, unit cost, value, QuantityAfter, AverageCostAfter
  - a closing row equal to the last row's values
- [ ] Cost, value and average columns are hidden, and not sent to the browser, for users without `Costs.View`. A test inspects the rendered markup.
- [ ] The card's closing quantity equals `StockBalance.Quantity` (reconciliation check shown as ✓/✗).
- [ ] A product with 10,000 movements renders the first page (100 rows) in ≤ 1 s.
- [ ] Read-only queries use `AsNoTracking`; no writes.

## Required tests
- Integration (Testcontainers): post the 014 worked-example sequence via test documents; the stock card rows match the table exactly, including opening row values for a `from` after step 2 (15 @ 110.0000).
- Integration: Cashier sees quantities but the markup contains no cost values; Storekeeper sees costs.
- Unit: pack-unit breakdown formatting (365 → 3 carton 0 box 5 pc; fractional kg shows `2.350 kg`).

## Out of scope
Stock valuation and low-stock reports (043), Excel export (047).

## Attempt log
