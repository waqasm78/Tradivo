---
id: 22
title: Customer receipts and supplier payments with allocation
phase: 4
status: todo
attempts: 0
depends_on: [19, 21]
---
## Goal
Record money received from customers and paid to suppliers, split across payment methods and
allocated to open items, oldest first by default. Leftover money stays as an advance.

## PRD references
PAR-4, PAR-5, FIN-3, §3 (`Payment`, `PaymentMethod`), DOC-2, DOC-6, AUD-1.

## Acceptance criteria
- [ ] `CustomerReceipt` (`CR-000001`) and `SupplierPayment` (`SP-000001`) have party, date, one or more method lines (`Cash`, `Card`, `BankTransfer`, `MobileWallet`) and allocations. Non-cash lines without a reference are rejected (PAR-4).
- [ ] Posting requires `Payments.Post`; others get 403. Amount must be > 0.00.
- [ ] Posting writes the payment, a ledger entry (customer: Credit, supplier: Debit), allocations that reduce open-item outstanding amounts, and audit, all in one transaction (DOC-2).
- [ ] Default allocation is FIFO by open-item document date, then number (PAR-5). Worked example: customer open items OB-1 (Jan 5) 1,000.00 and OB-2 (Jan 10) 2,500.00. A receipt of 3,000.00 allocates 1,000.00 to OB-1 (outstanding 0.00) and 2,000.00 to OB-2 (outstanding 500.00), leaving 0.00 unallocated. A second receipt of 800.00 allocates 500.00 to OB-2, leaving an advance of 300.00. The balance is then −300.00.
- [ ] Manual allocation lets the user pick items and amounts. It is rejected if any amount exceeds that item's outstanding amount, or if the total exceeds the payment amount.
- [ ] Unallocated amounts appear as the party's advance. Allocating an advance to a newer open item later creates a new allocation record and never edits the posted payment (PAR-5).
- [ ] Reversing a posted payment (019 framework, `Documents.Reverse` + reason) removes all of its allocations, including any made later from its advance, so those open items get their outstanding amounts back. It also mirrors the ledger entry, and the payment becomes `Reversed` (DOC-3, DOC-4).
- [ ] Two concurrent receipts allocating the same open item cannot over-allocate it (row lock or concurrency token).

## Required tests
- Unit: FIFO allocation algorithm including ties on date, an exact payoff, and an over-payment leaving an advance.
- Integration (PostgreSQL): the worked example above with exact decimals; after both receipts, reversing the 3,000.00 receipt gives OB-1 outstanding 1,000.00, OB-2 outstanding 2,000.00 (the second receipt's 500.00 stays allocated), and an advance still at 300.00. The balance is 2,700.00; reversing a reversed payment rejected; manual over-allocation rejected; missing reference on `Card` rejected; concurrent allocation to one open item (two parallel transactions) leaves outstanding ≥ 0.00; 403 for a Storekeeper.

## Out of scope
- Payments taken at the moment of posting a bill or invoice: 024, 028. Till cash receipts and day-end: 044.
- Reversing the bills and invoices a payment is allocated to: 026, 030.

## Attempt log
