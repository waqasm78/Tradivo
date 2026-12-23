---
id: 43
title: Stock valuation and low stock reports
phase: 9
status: todo
attempts: 0
depends_on: [14]
---
## Goal
Show what stock is worth on any date, and which products need reordering.

## PRD references
§7 Stock valuation, §7 Low stock, INV-1, RPT-1, §4

## Acceptance criteria
- [ ] Stock valuation as of a date: per product, `QuantityAfter × AverageCostAfter` of its last
      movement on or before that business date (`Asia/Karachi`), rounded to 2 dp per product, then summed. Products with no movement by then are not listed.
- [ ] Inactive products with stock are included and marked inactive. Filter by category; sort by value or name.
- [ ] Valuation needs `Reports.Stock` **and** `Costs.View`. Cashier gets 403.
- [ ] Low stock: active products with current quantity ≤ reorder level, showing quantity in base unit and
      in the largest pack unit (e.g. "2 cartons + 5 pieces"), plus the reorder level.
- [ ] **Worked example:** 12-01 +100 @ 50.0000 → (Q 100, avg 50) · 12-05 −30 → (70, 50) · 12-10 +30 @ 60.0000 →
      avg (70×50 + 30×60)/100 = 53.0000. Valuation as of 12-09 = 3,500.00; as of 12-10 = 5,300.00.
- [ ] A movement at `2026-12-10 00:15` PKT (`2026-12-09T19:15:00Z`) counts for 12-10, not 12-09.
- [ ] The query uses an index on (product, location, business date) so it can meet the §8 target, which is checked in 052.

## Required tests
- Integration (PostgreSQL, Testcontainers): the worked example through the real posting use cases, with exact decimals for both dates.
- Integration: the time-zone boundary case above.
- Integration: RPT-1 — valuation(to) = valuation(from − 1 day) + inbound cost − outbound cost for a mixed dataset.
- Integration: low stock includes qty = reorder level and excludes inactive products; the pack-unit display is correct for factor 120/10/1.
- Integration: authorization (Cashier 403, Storekeeper allowed).

## Out of scope
P&L (042), Excel export (047), dashboard tile (050).

## Attempt log
