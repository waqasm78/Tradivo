---
id: 44
title: Day-end/shift and sales summary reports
phase: 9
status: todo
attempts: 0
depends_on: [22, 36, 41]
---
## Goal
Show each shift's expected vs counted cash, and summarize sales by day, cashier, payment method and price level.

## PRD references
§7 Day-end / shift, §7 Sales summary, POS-3, FIN-2, POS-10, §4

## Acceptance criteria
- [ ] Per shift: `ExpectedCash = OpeningFloat + cash sales − cash refunds + cash receipts − cash expenses`,
      the counted amount and variance = counted − expected. Cash sales are net of change given.
- [ ] **Worked example:** float 5,000.00 · cash sales 12,350.00 (one bill paid 1,000.00 for 850.00 counts 850.00;
      a split bill 600.00 cash + 400.00 card counts 600.00) · cash refunds 400.00 · cash receipts 1,500.00 ·
      cash expenses 250.00 → **expected 18,200.00**; counted 18,150.00 → **variance −50.00**.
- [ ] Card, bank and wallet amounts are shown per method and never enter expected cash. A card refund doesn't change expected cash.
- [ ] Written-off offline sales (039) of the shift are listed separately with their cash amounts, outside expected cash.
- [ ] Totals by till, cashier and payment method for a chosen date range.
- [ ] Sales summary: net sales, bill count, average bill = net sales / bill count (2 dp), by day, cashier,
      payment method and price level. SalesInvoices appear with cashier "Back office". Returns reduce
      net sales but not bill count. Example: bills 1,000.00, 850.00, 2,150.00 → net 4,000.00, 3 bills, average 1,333.33.
- [ ] Needs `Reports.Sales`. Storekeeper and Cashier get 403. Uses `Asia/Karachi` business dates.

## Required tests
- Integration (PostgreSQL, Testcontainers): the worked shift example through the real POS, receipt and expense use cases; exact decimals.
- Integration: a sale at `2026-12-31T19:30:00Z` is in the 2027-01-01 summary.
- Integration: a card refund leaves expected cash unchanged; a written-off exception is listed but not counted.
- Integration: authorization by role.

## Out of scope
P&L (042), Excel export (047), shift open/close UI (032).

## Attempt log
