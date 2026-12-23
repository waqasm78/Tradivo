---
id: 46
title: Best sellers and product margin
phase: 9
status: todo
attempts: 0
depends_on: [29]
---
## Goal
Show which products sell most and earn most, for any period.

## PRD references
§7 Best sellers & margin, SAL-3–SAL-5, DOC-3

## Acceptance criteria
- [ ] Per product for `[from, to]` (`Asia/Karachi`): quantity in base units (sold − returned), net sales,
      COGS, gross profit and margin % (2 dp; "—" when net sales = 0). Returns and reversals subtract on their own dates.
- [ ] Net sales use line net amounts, including the pro-rata share of bill discounts, matching P&L (042).
- [ ] Sortable by any column. Top N with default 20. Filter by category and price level.
- [ ] **Worked example:** the 042 dataset gives product A: quantity 85, net sales 6,200.00, COGS 4,675.00,
      gross profit 1,525.00, margin 24.60 %.
- [ ] For any period, Σ net sales and Σ COGS over all products equal the P&L NetSales and COGS.
- [ ] Needs `Reports.Financial`. Cashier and Storekeeper get 403.

## Required tests
- Integration (PostgreSQL, Testcontainers): the 042 worked dataset gives the exact product A row.
- Integration: a two-product dataset, where the totals equal the P&L terms (cross-check with 042's query).
- Integration: a product with sales fully returned shows margin "—" without a division error; time-zone boundary.
- Integration: authorization by role.

## Out of scope
P&L (042), Excel export (047).

## Attempt log
