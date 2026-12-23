---
id: 52
title: Performance pass at target scale
phase: 10
status: todo
attempts: 0
depends_on: [51]
---
## Goal
Prove every §8 performance target at §2 scale with a repeatable benchmark, and fix what misses.

## PRD references
§2 Scale target, §8 Performance, ticket 050 (dashboard ≤ 2 s), 047 (export ≤ 10 s)

## Acceptance criteria
- [ ] **Dataset generator** `tools/Tradivo.SeedData` (console app, fixed random seed, deterministic). It creates
      50,000 products (1–3 units each, barcodes, retail/wholesale prices), 500 customers, 100 suppliers,
      5 tills and about 1,000,000 stock movements over 365 days. For example: 2,000 purchase bills × 50 lines
      = 100,000 inbound, plus 300,000 PosSales × 3 lines = 900,000 outbound, with some returns, adjustments
      and expenses. All of it goes **through the real posting use cases** (batched), so every invariant holds.
      The result is saved as a `pg_dump` for reuse. Generation time is reported, not targeted.
- [ ] After generation, the balances equal the movement sums, and no balance is negative (assertion in the tool).
- [ ] **Measurements**, each run 5 times warm, recorded in `docs/performance.md` with machine spec:
  - POS scan-to-line ≤ 200 ms p95: Playwright on a till with the full 50k catalog cached, 100 scans,
    measured from scanner Enter keydown to line rendered.
  - Posting a 50-line document ≤ 1 s p95: 100 purchase bills and 100 sales invoices posted through the HTTP API on the seeded DB.
  - Every §7 report over a 365-day range ≤ 5 s (HTTP response time).
  - Dashboard ≤ 2 s; 50,000-row stock valuation export ≤ 10 s.
  - Full catalog first sync to a till: time and payload size reported (no target).
- [ ] Every miss is fixed with an index or query change, with `EXPLAIN ANALYZE` before and after recorded in `docs/performance.md`.
      Fixes never change domain rules or weaken transactions or locks.
- [ ] Performance tests are tagged `Category=Performance`, left out of the default `dotnet test` run, and run with
      `dotnet test --filter Category=Performance` (documented).

## Required tests
- The performance suite itself, against the seeded PostgreSQL (a throwaway database restored from the saved dump with `pg_restore`).
- The full regular suite (`dotnet test Tradivo.slnx`) still passes after every fix.
- The seed tool's invariant assertions (balances = movement sums, no negatives, ledger balances = entry sums).

## Out of scope
New features; horizontal scaling; hardware sizing beyond recording the test machine.

## Attempt log
