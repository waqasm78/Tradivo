---
id: 27
title: Sales invoice draft with pricing and discount rules
phase: 6
status: todo
attempts: 0
depends_on: [8, 10, 20]
---
## Goal
Build the back-office sales invoice screen as a draft: customer, price level, lines with default
prices, and discounts governed by one pricing policy that the POS will reuse.

## PRD references
SAL-1, SAL-2, CAT-3, CAT-5, §4 (discount limits, `Prices.Edit`, `Discount.Approve`), DOC-1.

## Acceptance criteria
- [ ] A `SalesInvoice` draft has customer, date, price level, lines (product unit, quantity, unit price, line discount), bill discount and planned payments (SAL-1). Drafts can be edited and deleted (DOC-1).
- [ ] The price level defaults to Wholesale for a named customer and Retail for `WalkInCustomer`, and can be changed (SAL-1).
- [ ] Unit price defaults from `ProductPrice` for (product unit, level). A missing wholesale price falls back to retail (CAT-5). A product unit with no retail price can't be added.
- [ ] One `IPricingPolicy` used by sales and POS decides every price and discount (SAL-2):
  - The line discount % is line discount / gross line amount.
  - The bill discount % is bill discount / gross total.
  - Each must be ≤ the user's role limit (setting, Cashier 5 %).
  - Changing the unit price needs `Prices.Edit`.
  - Anything above the limit needs an approval through 023's `IApprovalService` with `Discount.Approve`.
- [ ] Limit example (Cashier, limit 5 %): a 1,000.00 line with a 50.00 discount is allowed; 50.01 needs approval.
- [ ] Bill discount pro-rata uses the same allocator as 024 (round2, remainder to the last line). Example: lines 1,000.00 and 500.00 with a bill discount of 100.00 give 66.67 / 33.33.
- [ ] Quantities are validated per CAT-3: whole numbers for whole units, at most 3 decimals in base units.
- [ ] Inactive products and customers can't be added. Draft totals are shown live (gross, discounts, net).

## Required tests
- Unit: `IPricingPolicy`: default price, wholesale fallback, limit boundary (50.00 OK, 50.01 needs approval), price change without `Prices.Edit` rejected; pro-rata example.
- Integration (PostgreSQL): draft save/edit/delete round-trip; defaults per customer type.
- Integration (Web): 403 without `Sales.Post`.

## Out of scope
- Posting, COGS, stock, ledger, credit: 028. POS use of the policy: 034.

## Attempt log
