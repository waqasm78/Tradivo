---
id: 45
title: Receivables and payables aging
phase: 9
status: todo
attempts: 0
depends_on: [22]
---
## Goal
Show who owes us and whom we owe, split by how old the unpaid documents are, as of any date.

## PRD references
PAR-2, PAR-5, PAR-6, IMP-6, §7 Aging

## Acceptance criteria
- [ ] Per customer (receivables) and per supplier (payables): balance (PAR-2) and buckets 0–30, 31–60,
      61–90, 90+ days, where age = as-of date − document business date. (PAR-6)
- [ ] A bucket amount = document amount − allocations made on or before the as-of date. Allocations after the as-of date are ignored.
- [ ] Unallocated payments, credit-to-account returns and reversal credits appear as "Unallocated credit".
      `Balance = Σ buckets − unallocated credit`.
- [ ] Opening balances (IMP-6) age from their own date.
- [ ] Day 30 → 0–30, day 31 → 31–60, day 90 → 61–90, day 91 → 90+.
- [ ] **Worked example** (as of 2026-12-31): invoice 12-01 10,000.00 with 4,000.00 allocated · invoice 11-10
      5,000.00 unpaid · invoice 09-01 2,000.00 unpaid · 500.00 unallocated payment →
      0–30: 6,000.00 · 31–60: 5,000.00 · 90+: 2,000.00 · unallocated 500.00 · **balance 12,500.00**,
      equal to the ledger sum.
- [ ] Parties with a zero balance are hidden by default (toggle to show). Needs `Reports.Financial`.

## Required tests
- Integration (PostgreSQL, Testcontainers): the worked example through the real posting and payment use
  cases; the balance equals the ledger sum; exact decimals.
- Integration: bucket boundaries at 30/31/90/91 days.
- Integration: an as-of date before a payment's allocation shows the full invoice amount unpaid.
- Integration: supplier side mirrors the customer side; authorization by role.

## Out of scope
Payments and allocation logic (022), Excel export (047).

## Attempt log
