---
id: 28
title: "Sales invoice posting: COGS, ledger, credit, payments"
phase: 6
status: todo
attempts: 0
depends_on: [14, 22, 23, 27]
---
## Goal
Post a sales invoice in one transaction: stock leaves at the average, each line records its COGS,
the customer is charged, payments are recorded and credit limits are enforced. POS sales (034)
will reuse this posting use case.

## PRD references
SAL-3, SAL-6, PAR-3, PAR-4, PAR-7, INV-3, INV-4, DOC-1, DOC-2, DOC-5, DOC-6, AUD-1.

## Acceptance criteria
- [ ] Posting requires `Sales.Post` and writes, in one transaction (DOC-2):
  - number `SI-000001`
  - outbound movements at the current average
  - per-line COGS (SAL-3)
  - customer ledger Debit for the net total, and an open item for the unpaid part
  - for any payment at posting, a `CustomerReceipt` allocated to this invoice (PAR-4)
  - audit
- [ ] COGS example (SAL-3): average 96.3529 per pc, selling 1 box (factor 10): base quantity 10, line COGS = round2(10 × 96.3529) = 963.53. Unit cost 96.3529 is stored on the line, and the average doesn't change (INV-3).
- [ ] Insufficient stock on any line rejects the whole invoice, naming product, available and requested quantities (INV-4). Nothing is written.
- [ ] Credit (PAR-3) is checked through 023 for the unpaid amount. Example: limit 50,000.00, balance 45,000.00, invoice 8,000.00 with 3,000.00 paid → unpaid 5,000.00 posts; with 2,999.99 paid it is rejected unless approved with `Credit.Override`.
- [ ] `WalkInCustomer` invoices must be fully paid (PAR-7). Payments above the net total are rejected; change is a POS concern.
- [ ] Below-cost warning (SAL-6): users with `Costs.View` see a non-blocking warning per line whose net unit price per base unit is below the average. Users without it never see cost figures.
- [ ] Two concurrent invoices for the last 5 pcs (each selling 5): exactly one posts, and the stock balance ends at 0.000.
- [ ] The posting use case takes a document-type parameter (`SalesInvoice` | `PosSale`) so 034 reuses it without duplicating logic.
- [ ] Posted invoices are read-only (DOC-1). A future date is rejected and back-dating needs `Documents.Backdate` (DOC-5).

## Required tests
- Unit: COGS rounding; net unit price after pro-rata discount vs. cost for the warning.
- Integration (PostgreSQL): COGS example with exact decimals in movement and line; credit boundary pass/fail/override; walk-in unpaid rejected; insufficient stock leaves no rows; concurrency on the last 5 pcs; partial payment leaves open item 5,000.00; 403 for a Storekeeper.

## Out of scope
- Returns: 029. Reversal: 030. POS endpoint: 034. Receipts printing: 035.

## Attempt log
