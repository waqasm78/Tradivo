---
id: 42
title: Profit and loss report with reconciliation tests
phase: 9
status: todo
attempts: 0
depends_on: [16, 25, 29, 41]
---
## Goal
A P&L for any date range that is exact to the paisa and provably reconciles with stock movements.

## PRD references
§7 Profit & loss, RPT-1, RPT-2 (permission part), PUR-5, SAL-3–SAL-5, INV-6, DOC-3

## Acceptance criteria
- [ ] Shows each term: NetSales, COGS, GrossProfit, gross margin %, Expenses, StockWriteOffs,
      PurchaseReturnVariance, NetProfit, using the §7 formulas. Period `[from, to]` is inclusive, by `Asia/Karachi` business date.
- [ ] Reversals count on their own date, subtracting the original's amounts from each term (DOC-3).
- [ ] Gross margin % is rounded to 2 dp and shown as "—" when NetSales = 0.
- [ ] Requires `Reports.Financial`. Cashier and Storekeeper get 403.
- [ ] **Worked example** (product A, base piece). These exact totals must be produced for period `2026-12-01..2026-12-31`:
  - 11-30 opening stock 100 @ 50.0000 · 12-01 purchase 100 @ 60.0000 → avg 55.0000
  - 12-05 PosSale 40 @ 80.00 = 3,200.00, COGS 2,200.00
  - 12-06 SalesInvoice 50 @ 70.00 less 100.00 bill discount = 3,400.00, COGS 2,750.00
  - 12-10 SalesReturn 5 from the 12-05 sale = 400.00, cost back 275.00
  - 12-12 SalesInvoice SI-2 10 @ 70.00 = 700.00, COGS 550.00; 12-15 SI-2 reversed
  - 12-20 adjustment −3 Damage (165.00) and +1 CountCorrection (55.00)
  - 12-22 PurchaseReturn 10 of the 12-01 bill: stock out 550.00, supplier credited 600.00
  - Expenses: rent 1,000.00, electricity 250.00
  - **Expected:** NetSales 6,200.00 · COGS 4,675.00 · GrossProfit 1,525.00 · margin 24.60 % ·
    Expenses 1,250.00 · StockWriteOffs 110.00 · PurchaseReturnVariance +50.00 · **NetProfit 215.00**
- [ ] For period `2026-12-13..2026-12-31` of the same data, the SI-2 reversal alone gives NetSales −700.00 and COGS −550.00 for SI-2's contribution.
- [ ] **RPT-1:** P&L COGS (4,675.00) equals sale outbound movement cost (5,500.00) minus return/reversal inbound
      cost (825.00). Stock value at `11-30` (5,000.00) + inbound cost (6,880.00) − outbound cost (6,215.00) =
      value at `12-31` (5,665.00 = 103 × 55.0000).

## Required tests
- Integration (PostgreSQL, Testcontainers): build the worked example **through the real posting use cases**
  and assert every term with exact decimals; assert both RPT-1 identities.
- Integration: Asia/Karachi boundary — an expense at `2026-12-31T19:30:00Z` is excluded from December and included in January.
- Integration: a reversed expense nets to 0 inside the period; a reversal in the next period shows as negative there.
- Integration: authorization by role.

## Out of scope
Other reports (043–046), Excel export (047).

## Attempt log
