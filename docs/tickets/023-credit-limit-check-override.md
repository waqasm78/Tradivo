---
id: 23
title: Credit limit check and manager override
phase: 4
status: todo
attempts: 0
depends_on: [21]
---
## Goal
Provide the one credit-check service every credit sale uses, and a reusable approval mechanism
that lets a user with the right permission approve an exception (credit now, discounts later).

## PRD references
PAR-3, PAR-7, §4 (`Credit.Override`, `Discount.Approve`), AUD-1.

## Acceptance criteria
- [ ] `ICreditCheck.Check(customerId, unpaidAmount)` returns OK or a failed `Result`. It fails when `currentBalance + unpaidAmount > creditLimit`. Reaching the limit exactly is allowed (PAR-3).
- [ ] Boundary examples, with limit 50,000.00 and balance 45,000.00: unpaid 5,000.00 passes (total exactly 50,000.00); unpaid 5,000.01 fails with a message showing limit, balance and shortfall 0.01.
- [ ] A customer with limit 0.00 and balance 0.00 fails for any unpaid amount > 0.00. `WalkInCustomer` always fails for unpaid > 0.00, even with an override (PAR-7).
- [ ] Advances count: with balance −300.00 and limit 0.00, unpaid 300.00 passes and 300.01 fails.
- [ ] The balance is read inside the caller's transaction, under a lock on the customer row, so two concurrent credit sales can't both pass against the same headroom.
- [ ] `IApprovalService.Approve(permission, approver credentials or current user, reason)` succeeds when the current user holds the permission, or when the approver's username + password are valid and that user holds it. The reason is required. Wrong credentials count toward lockout (IDN-1).
- [ ] Every approval or denial writes an `AuditEntry` with approver, requester, permission, reason and amounts (AUD-1).

## Required tests
- Unit: the boundary table above (exact decimals), zero limit, advance, walk-in with override.
- Integration (PostgreSQL): two parallel transactions each checking 5,000.00 against 5,000.00 headroom: exactly one passes; approval by a second user with `Credit.Override` succeeds and is audited; approval by a Cashier fails; wrong password increments the failed-attempt count.

## Out of scope
- Calling the check from sales invoice posting: 028. From the POS (online only): 034.
- Discount approvals UI: 027 (back office) and 034 (till).

## Attempt log
