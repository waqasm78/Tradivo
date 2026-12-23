---
id: 3
title: "Data foundation: DbContext, conventions, transactions, first migration"
phase: 0
status: todo
attempts: 0
depends_on: [2]
---
## Goal
Create the EF Core data layer with conventions that make the `CLAUDE.md` data rules hard to break:
explicit decimal precision, UTC timestamps, one transaction per posting, and a migration workflow
with real-PostgreSQL integration tests.

## PRD references
`CLAUDE.md` Data and time, Money and costing (DB types), Coding standards (EF rules), Commands.

## Acceptance criteria
- [ ] `TradivoDbContext` in `Tradivo.Data` applies all `IEntityTypeConfiguration<T>` from the assembly. Lazy loading is off. Table and column names are snake_case (EFCore.NamingConventions, Apache-2.0).
- [ ] Convention: every `decimal` property must have explicit precision configured. A model-validation test fails if any `decimal` maps without precision. Helpers `.IsMoney()` → `numeric(18,2)`, `.IsUnitCost()` → `numeric(18,4)`, `.IsQuantity()` → `numeric(18,3)`, `.IsFactor()` → `numeric(18,6)`.
- [ ] `DateTimeOffset` maps to `timestamptz` and is always stored as UTC. `DateOnly` maps to `date`. A test persists `+05:00` and reads back an equal UTC instant.
- [ ] `.HasXminConcurrency()` helper for editable aggregates. A concurrent update test gets `DbUpdateConcurrencyException`.
- [ ] `IUnitOfWork.ExecuteInTransactionAsync(Func<CancellationToken, Task<Result>>, ct)` (interface in Application) commits only when the delegate returns success. It rolls back on a failed `Result` or an exception, and nested calls join the outer transaction.
- [ ] `AddTradivoData(IConfiguration)` registers the context with Npgsql, reading `ConnectionStrings:Tradivo`.
- [ ] Migration `Initial` exists in `src/Tradivo.Data/Migrations`, created with the `CLAUDE.md` command.
- [ ] Web applies pending migrations at startup when `Database:MigrateOnStartup` is true (default true). The migration runs under a PostgreSQL advisory lock so two instances don't race.
- [ ] `tests/Tradivo.Testing` gives integration tests a migrated database and resets data between test classes (Respawn, Apache-2.0), keeping `__EFMigrationsHistory`.
- [ ] A test asserts the model has no pending changes: `dotnet ef migrations has-pending-model-changes`, or the equivalent `context.Database.HasPendingModelChanges()`, is false.

## Required tests
- Integration (Data.Tests, Testcontainers): commit on success; rollback on failed `Result`; rollback on exception; nested join.
- Integration: xmin concurrency conflict; UTC round trip.
- Unit: decimal-precision convention test fails on a deliberately unconfigured test entity (in a test-only model).
- Integration: pending-model-changes guard.

## Out of scope
Identity tables (004), audit (006), any business entity.

## Attempt log
