---
id: 21
title: Party ledger, balances, opening balances and party import
phase: 4
status: todo
attempts: 0
depends_on: [8, 13, 20]
---
## Goal
Give every party an append-only ledger whose sum is the balance, plus open items that later
documents and payments settle. Add opening balances and the customers/suppliers Excel import.

## PRD references
PAR-2, PAR-5 (open items), IMP-1, IMP-3, IMP-6, IMP-7, DOC-2, AUD-1.

## Acceptance criteria
- [ ] Each `LedgerEntry` has party, location, business date, non-negative `Debit` and `Credit` (`numeric(18,2)`, exactly one > 0), source document type/id and a description. Entries are never updated or deleted (PAR-2).
- [ ] Customer balance = Σ Debit − Σ Credit (positive = owes us). Supplier balance = Σ Credit − Σ Debit (positive = we owe). No balance column exists. Balances are computed from entries (PAR-2).
- [ ] An `OpenItem` (party, source document, original amount, outstanding amount, document date) is created for every receivable or payable. Documents in 024/028 reuse this API.
- [ ] An opening balance can be entered once per party at creation. It posts an `OpeningBalance` document (number `OB-000001`, via 008) with one ledger entry and one open item. Example: a customer with opening balance 12,500.00 gets Debit 12,500.00 and balance 12,500.00; a supplier with 8,000.00 gets Credit 8,000.00 and balance 8,000.00.
- [ ] A party statement page shows entries in date order with a running balance, filtered by date range. The closing balance equals the computed balance.
- [ ] Customers and Suppliers `.xlsx` templates are downloadable (IMP-1), with columns Name, Phone, Address, CreditLimit (customers only) and OpeningBalance.
- [ ] Import is create-only. A row matching an existing party of the same kind by name + phone is an error. Every row is validated and previewed (IMP-3). Any error blocks the import.
- [ ] A successful import creates all parties and their opening balances in one transaction, plus one `AuditEntry` with counts (IMP-6, IMP-7).

## Required tests
- Unit: ledger entry invariants (both sides zero, negative, both sides set); balance sign per party kind.
- Integration (PostgreSQL): opening balance posts entry + open item + number atomically; second opening balance rejected; statement running balance; import of 3 valid rows commits all; import with 1 bad row (row 3, CreditLimit "-5") reports row 3 and commits nothing.
- Integration: attempt to update/delete a `LedgerEntry` through the DbContext is rejected (append-only guard).

## Out of scope
- Payments and allocations: 022. Credit limit checks: 023. Aging report: 045.

## Attempt log
