---
id: 20
title: Customers, suppliers and the walk-in customer
phase: 4
status: todo
attempts: 0
depends_on: [7]
---
## Goal
Introduce the `Party` model (`Customer`, `Supplier`) with back-office screens to create, edit,
search and deactivate parties, plus the built-in `WalkInCustomer` every cash sale uses.

## PRD references
PAR-1, PAR-7, §3 glossary (`Party`, `Customer`, `Supplier`, `WalkInCustomer`), §4, AUD-1.

## Acceptance criteria
- [ ] `Customer` and `Supplier` share a `Party` base with name (required, ≤ 200 chars), phone, address, active flag and `LocationId` (PAR-1).
- [ ] `Customer` has a credit limit (`numeric(18,2)`, ≥ 0.00, default 0.00 = cash only). Negative limits are rejected (PAR-1).
- [ ] Creating or editing a party requires `Parties.Edit` (PRD §4). Changing a customer's credit limit also requires `Credit.Override`. Without the permission the page or endpoint returns 403.
- [ ] Saving a party whose phone matches an existing party of the same kind shows a duplicate warning but doesn't block.
- [ ] Parties can be deactivated, never deleted. Inactive parties are hidden from pickers but stay visible in lists with a filter (mirrors CAT-8).
- [ ] A migration seeds exactly one `WalkInCustomer` per location. It can't be renamed, deactivated or deleted, and its credit limit is always 0.00. Any attempt is rejected (PAR-7).
- [ ] List pages search by name or phone and are paged (25 per page).
- [ ] Every create, edit, deactivate and credit-limit change writes an `AuditEntry` with before/after values (AUD-1).

## Required tests
- Unit: party invariants (empty name, negative credit limit, walk-in immutability).
- Integration (PostgreSQL via Testcontainers): create/edit/deactivate round-trip; walk-in seeded once and survives a re-run of migrations; audit entry written in the same transaction; duplicate-phone warning.
- Integration (Web): 403 for a Cashier on create; 403 when changing a credit limit without `Credit.Override`.

## Out of scope
- Ledger, balances and opening balances: 021. Payments: 022. Credit limit enforcement at posting: 023.
- Customer/supplier Excel import: 021.

## Attempt log
