---
id: 10
title: Retail and wholesale prices per product unit
phase: 2
status: todo
attempts: 0
depends_on: [9]
---
## Goal
Each sellable product unit has a retail price and an optional wholesale price, looked up one way
everywhere, with every change audited.

## PRD references
CAT-5, CAT-7; glossary `PriceLevel`, `ProductPrice`; SAL-2 and POS-5 use the lookup later.

## Acceptance criteria
- [ ] `PriceLevel` enum: `Retail`, `Wholesale`. `ProductPrice` (ProductUnit, PriceLevel, Amount `numeric(18,2)`), unique per (ProductUnit, PriceLevel).
- [ ] `ProductUnit.IsSellable` (default true). CAT-5: an active product can't be saved if any sellable unit lacks a retail price.
- [ ] Amounts are ≥ 0 with at most 2 dp. `99.999` is rejected; it isn't rounded (002 validator).
- [ ] `IPriceLookup.GetPrice(productUnitId, level)` returns the wholesale price if set, otherwise the retail price (CAT-5 fallback). A missing retail price fails, and inactive products fail.
- [ ] Example: carton retail 1,150.00, wholesale 1,080.00; box retail 100.00, no wholesale. Wholesale lookup gives carton → 1,080.00 and box → 100.00.
- [ ] CAT-7: each price create/change/remove writes an `AuditEntry` with old and new amounts, product SKU, unit and level.
- [ ] Price editing requires `Prices.Edit`, shown as a price grid on the product edit page (unit × level).
- [ ] A bulk price-update screen lists products filtered by category, edits prices inline and saves in one transaction, with one audit entry per changed price.

## Required tests
- Unit (Domain.Tests): fallback logic; validation of negative and 3-dp amounts; active product without retail price rejected.
- Integration (Data.Tests): unique (unit, level) constraint; amount precision round trip.
- Integration (Web.Tests): Storekeeper gets 403 on price save; Manager save writes an audit entry with old/new values.
- Integration: a bulk update with one invalid row saves nothing.

## Out of scope
Discounts (027/034), customer-specific prices (post-v1), import (013).

## Attempt log
