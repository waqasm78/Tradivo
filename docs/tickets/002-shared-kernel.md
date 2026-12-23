---
id: 2
title: "Shared kernel: Result, money rounding, quantities, business clock"
phase: 0
status: todo
attempts: 0
depends_on: [1]
---
## Goal
Build the small, heavily tested primitives every module uses for expected failures, money and
quantity rounding, pro-rata allocation and business dates, so no module invents its own.

## PRD references
§2 Installation settings (PKR, 2 dp, Asia/Karachi); `CLAUDE.md` Money and costing, Data and time, Coding standards (`Result`).

## Acceptance criteria
- [ ] `Result` and `Result<T>` in Domain (`SharedKernel` folder) carry an `Error(Code, Message)`. They support success, failure and multiple validation errors. Expected failures never throw.
- [ ] `Rounding` is the single rounding helper, all `MidpointRounding.AwayFromZero`:
  `Money(decimal)` to 2 dp, `UnitCost(decimal)` to 4 dp, `Quantity(decimal)` to 3 dp.
  `Money(2.345m) == 2.35m`; `Money(-2.345m) == -2.35m`; `UnitCost(10.57142857m) == 10.5714m`; `Quantity(0.0005m) == 0.001m`.
- [ ] Validators `IsValidMoney` (≤ 2 dp), `IsValidQuantity` (≤ 3 dp) reject excess precision instead of silently rounding user input: `99.999` is not valid money.
- [ ] `Allocation.ProRata(total, weights)` splits a money amount across lines in proportion to their weights. The parts sum **exactly** to `total`, and the rounding remainder goes to the largest weight (the last one on ties).
  `ProRata(10.00, [100,100,100]) == [3.33, 3.33, 3.34]`; `ProRata(5.00, [300,100,100]) == [3.00, 1.00, 1.00]`; total 0 → all zeros; zero weights or empty list → failure `Result`.
- [ ] `IClock.UtcNow` (abstraction, `SystemClock` implementation) and `IBusinessCalendar.ToBusinessDate(DateTimeOffset)` convert UTC to a `DateOnly` in the configured time zone (default `Asia/Karachi`, UTC+5, no DST).
  `2026-12-23T18:59:59Z → 2026-12-23`; `2026-12-23T19:00:00Z → 2026-12-24`.
- [ ] `BusinessCalendar.Today` uses `IClock`. No code calls `DateTime.Now` directly; a test scans the Domain and Application assemblies' IL or source for `DateTime.Now`/`DateTime.UtcNow` usage outside `SystemClock`.
- [ ] No `float`/`double` in any public API of these types.

## Required tests
- Unit (Domain.Tests): rounding table tests including negatives, midpoint, already-rounded values.
- Unit: `ProRata` property-style test over 1,000 random weight sets: the sum always equals the total, no part is negative, every part has ≤ 2 dp.
- Unit: business date at the midnight boundary, with a fake clock.
- Unit: `Result` composition (combining validation errors).

## Out of scope
Reading the time zone from settings (007), document numbering (008), unit conversion (009).

## Attempt log
