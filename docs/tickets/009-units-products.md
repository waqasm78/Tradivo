---
id: 9
title: Units and products with pack-unit conversions
phase: 2
status: todo
attempts: 0
depends_on: [7]
---
## Goal
Manage units and products where each product has a base unit and any number of pack units with exact
conversion to base quantities. This is the conversion every stock and sales line relies on.

## PRD references
CAT-1, CAT-2, CAT-3, CAT-4, CAT-8; glossary `Unit`, `BaseUnit`, `ProductUnit`.

## Acceptance criteria
- [ ] `Unit` (Code, Name, `AllowsFraction`), seeded: `pc`, `box`, `carton`, `dozen`, `bundle`, `sack` (no fraction); `kg`, `L` (fraction); `g`, `mL` (no fraction). Users with `Catalog.Edit` can add units, and codes are unique.
- [ ] `Category` (Name, unique, case-insensitive).
- [ ] CAT-1: `Product` with SKU (unique, case-insensitive, ≤ 40 chars), Name (≤ 200), optional Category, BaseUnit, ReorderLevel (base quantity ≥ 0), IsActive. Editing uses xmin concurrency.
- [ ] CAT-2/4: `ProductUnit` (Product, Unit, `Factor` numeric(18,6) > 0). The base unit is always present with Factor 1. Any number of other units, each unit once per product.
- [ ] `ProductUnit.ToBase(qty)` returns `Result<decimal>`:
  - 3 cartons (factor 120) → 360 pc
  - 250 g (factor 0.001 on a kg product) → 0.250 kg
  - 2 sacks (factor 50) → 100 kg
  - CAT-3: 1.5 boxes → rejected (box doesn't allow fractions)
  - a factor 0.0005 unit × 1 → 0.0005 kg → rejected (more than 3 dp)
  - base unit `pc` with factor 0.5 → configuration rejected (base unit doesn't allow fractions, so every factor must convert whole quantities to whole base quantities)
- [ ] Once a product has stock movements, its base unit and existing unit factors are locked; adding new units is still allowed. The check uses an `IProductUsage` interface defined here and returns "unused" until 014 implements it.
- [ ] CAT-8: products with movements can't be deleted, only deactivated. Unused products can be deleted.
- [ ] UI (`Catalog.View` to list, `Catalog.Edit` to change): product list with search (SKU/name), category and active filters, paging at 50; create/edit with a unit grid.
- [ ] Create/edit/deactivate writes `AuditEntry` (AUD-1).

## Required tests
- Unit (Domain.Tests): every `ToBase` example above, plus base-unit-factor-must-be-1 and duplicate unit rejection.
- Integration (Data.Tests): SKU uniqueness is case-insensitive at the DB (unique index on lower(sku)); factor stored as numeric(18,6) round-trips 0.001 exactly.
- Integration (Web.Tests): Storekeeper can view but gets 403 on save; edit conflict detected.
- Unit: lock on factor change when `IProductUsage` reports used (substitute).

## Out of scope
Prices (010), barcodes (011), import (013), the real movement-based usage check (014).

## Attempt log
