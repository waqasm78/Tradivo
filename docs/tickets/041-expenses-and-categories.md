---
id: 41
title: Expenses and categories, including till cash expenses
phase: 9
status: todo
attempts: 0
depends_on: [19, 22, 32]
---
## Goal
Record business expenses as posted, reversible documents, including cash paid out of a till during a shift.

## PRD references
FIN-1, FIN-2, PAR-4, DOC-1–DOC-6, AUD-1, §4

## Acceptance criteria
- [ ] Users with `Settings.Manage` manage `ExpenseCategory` (unique name, active flag). A category with expenses can only be deactivated. (FIN-1)
- [ ] `Expense`: date, category, amount > 0 with 2 decimals, payment method (reference required for non-cash), payee, note. (FIN-1, PAR-4)
- [ ] Expenses are drafted, then posted with `Expenses.Post`. Posted numbers are gapless `EX-000001…` (DOC-6). Date rules follow DOC-5.
- [ ] A posted expense is read-only and can only be reversed through the 019 framework, dated on the reversal date with a reason. (DOC-1, DOC-3)
- [ ] A cash expense may be linked to an **open** `Shift`. A closed or other-location shift is rejected. The link is stored for the shift's expected cash. (FIN-2)
- [ ] Non-cash expenses cannot be linked to a shift.
- [ ] Post and reverse write `AuditEntry`s. (AUD-1)
- [ ] Cashier and Storekeeper cannot view or post expenses (§4).

## Required tests
- Unit: validation (amount 0 rejected, 1,234.567 rejected, 1,234.56 accepted; missing reference on Card rejected).
- Integration (PostgreSQL, Testcontainers): post → number `EX-000001`, then a second → `EX-000002`; a reversal
  produces a linked reversal, and a second reversal attempt is rejected (DOC-4).
- Integration: linking to an open shift succeeds; linking to a closed shift is rejected; linking a Card expense is rejected.
- Integration: authorization — Cashier/Storekeeper get 403; Accountant succeeds.

## Out of scope
P&L (042), day-end report (044), Excel export (047).

## Attempt log
