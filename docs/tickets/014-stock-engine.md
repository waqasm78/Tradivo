---
id: 14
title: "Stock engine: movements, balances, weighted average, row locks"
phase: 3
status: todo
attempts: 0
depends_on: [8, 9]
---
## Goal
Build the single component that changes stock: it appends `StockMovement`s, keeps `StockBalance`
and weighted average cost correct, and makes negative stock impossible even under concurrent
posting. Every later document posts through it.

## PRD references
INV-1, INV-2, INV-3, INV-4; `CLAUDE.md` Stock, Money and costing; §8 Concurrency.

## Acceptance criteria
- [ ] `StockMovement` (append-only): Id, ProductId, LocationId, signed `Quantity` (base, numeric(18,3), ≠ 0), `UnitCost` (numeric(18,4)), `Value` (= `Rounding.Money(|Quantity| × UnitCost)`, signed like `Quantity`), `QuantityAfter`, `AverageCostAfter`, source (DocumentType, DocumentId, LineNo), BusinessDate, UtcTime.
- [ ] A DB trigger rejects `UPDATE`/`DELETE` on `stock_movements`. Indexes on (product, location, utc_time) and (document type, document id).
- [ ] `StockBalance` per (ProductId, LocationId): `Quantity` numeric(18,3), `AverageCost` numeric(18,4). DB check constraint `quantity >= 0`, the backstop.
- [ ] `IStockLedger.PostAsync(IReadOnlyList<StockMovementRequest>, ct)` is the only writer of movements and balances. It requires an active transaction (throws if none). A test fails if any other code references the `StockBalance` setters or `DbSet<StockMovement>.Add`.
- [ ] Locking: balance rows for the involved products are created if missing (`INSERT … ON CONFLICT DO NOTHING`). They are then locked with `SELECT … FOR UPDATE` in ascending ProductId order (deadlock-free), using parameterized SQL only.
- [ ] Availability (INV-4) is checked against the locked balance, per product, summing all outbound lines of the request. Any shortfall rejects the whole request with `Result` error `stock.insufficient`, listing product SKU, available and requested quantities. Nothing is written.
- [ ] INV-2 inbound (Quantity > 0, UnitCost ≥ 0 required): when the balance quantity before is 0, the new average is the inbound cost. Otherwise `newAvg = Rounding.UnitCost((oldQty*oldAvg + inQty*inCost) / (oldQty + inQty))`. No division by zero is possible, because the 0 case is handled first.
- [ ] INV-3 outbound: `UnitCost` = current average; the average is unchanged. Outbound to exactly 0 keeps the last average on the balance (valuation 0 × avg = 0).
- [ ] Lines are applied in request order; `QuantityAfter`/`AverageCostAfter` reflect the state after each line.
- [ ] Worked example (one product, all costs 4 dp):
  | Step | Movement | Qty after | Avg after | Value |
  |---|---|---|---|---|
  | 1 | in 10 @ 100.0000 | 10 | 100.0000 | 1,000.00 |
  | 2 | in 5 @ 130.0000 | 15 | 110.0000 | 650.00 |
  | 3 | out 3 | 12 | 110.0000 | −330.00 |
  | 4 | in 8 @ 125.5000 | 20 | 116.2000 | 1,004.00 |
  | 5 | out 20 | 0 | 116.2000 | −2,324.00 |
  | 6 | in 4 @ 90.0000 | 4 | 90.0000 | 360.00 |
- [ ] Fractional example (kg): in 2.500 @ 200.0000 then in 0.750 @ 240.0000 → qty 3.250, avg `209.2308` (680/3.25 = 209.230769…). Repeating decimal: in 3 @ 10 then 4 @ 11 → avg `10.5714`.
- [ ] Implements `IProductUsage` from 009 (a product is used if any movement exists).
- [ ] Application exposes `IStockQuery.GetBalanceAsync(product, location)`. Read-only, `AsNoTracking`.

## Required tests
- Unit (Domain.Tests): the average calculator over the worked, fractional and repeating examples; zero-quantity and negative-cost inbound rejected.
- Integration (Data.Tests, Testcontainers): the full worked-example sequence asserting every row's `QuantityAfter`, `AverageCostAfter` and `Value` exactly.
- Integration: outbound beyond stock → rejected, no rows written; two outbound lines of the same product that together exceed stock → rejected.
- Integration, **concurrency**: balance 1; two parallel transactions each post out 1. Exactly one succeeds, the other gets `stock.insufficient`, and the final quantity is 0.
- Integration, concurrency: 10 parallel inbounds at different costs give the same final average as the serial order they actually committed in (recompute from the movements).
- Integration: raw SQL setting a balance to −1 fails the check constraint; raw `UPDATE stock_movements` fails the trigger.
- Integration: calling `PostAsync` without a transaction throws.

## Out of scope
Documents that create movements (015–016, 024+), stock card UI (018), reversals (019), valuation report (043).

## Attempt log
