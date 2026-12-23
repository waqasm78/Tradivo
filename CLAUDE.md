# Tradivo

Production-grade inventory, billing and profit/loss system for retail and wholesale businesses.
Not a prototype: every feature ships with tests, migrations, authorization and audit.

Scope: products with unit conversion (carton/box/piece), Excel import, purchases, sales, POS with
barcode and thermal printing, retail and wholesale prices, customers and suppliers with credit,
returns, stock adjustments, expenses, profit/loss for any period, user roles, audit log, backup/restore.

Product decisions live in `docs/prd.md`; the build plan and tickets in `docs/plan.md` and `docs/tickets/`.
Run `/build-pos` to create or continue them.

## Stack (free tools only)

- .NET 10 SDK (pinned in `global.json`), C# latest, ASP.NET Core, EF Core + Npgsql, PostgreSQL 19
- Back office: Blazor Server (interactive server render mode)
- POS till: Blazor WebAssembly PWA (works offline), talks to the server over a versioned HTTP API
- Auth: ASP.NET Core Identity, role + policy based authorization
- Excel: ClosedXML. Logging: Serilog. Tests: xUnit, Shouldly, NSubstitute, local PostgreSQL 19
- PostgreSQL runs natively on Windows (no Docker/WSL on this machine), as a Windows service on port 5432
- Licence trap: MediatR 13+, AutoMapper 15+, FluentAssertions 8+, EPPlus and MassTransit 9+ are
  commercial. Use plain handlers, manual mapping, Shouldly and ClosedXML instead. Check the licence
  before adding any package.

## Architecture: modular monolith

```
src/Tradivo.Domain          entities, value objects, domain rules. No EF, no ASP.NET references.
src/Tradivo.Application     use cases (commands/queries + handlers), interfaces, validation, DTOs
src/Tradivo.Data            EF Core DbContext, configurations, migrations, repositories, backup
src/Tradivo.Web             Blazor Server back office, HTTP API for the POS, composition root
src/Tradivo.Pos             Blazor WASM PWA till: IndexedDB catalog cache + offline bill queue
src/Tradivo.Contracts       API request/response types shared by Web and Pos
tests/Tradivo.*.Tests       one test project per src project; Data/Web use real PostgreSQL
```

- Dependencies point inward: Web -> Application -> Domain; Data -> Application + Domain.
- Modules are folders inside each layer, with the same name in every layer:
  `Catalog`, `Inventory`, `Purchasing`, `Sales`, `Pos`, `Parties` (customers/suppliers/credit),
  `Finance` (expenses, ledgers, P&L), `Identity`, `Audit`, `Admin` (settings, backup/restore).
- A module touches another module only through that module's Application interfaces; one module
  never reads another module's tables directly.
- Business rules live in Domain and Application. Blazor components and API endpoints only parse
  input, call one use case and render the result.
- Every stock row, document and bill carries a `LocationId`. v1 ships with one location;
  branches and transfers are added later without schema rewrites.

## Domain rules (non-negotiable)

**Stock**
- Stock changes only through an append-only `StockMovement` (product, location, signed base-unit
  quantity, unit cost, source document). No code writes a stock quantity directly.
- Stock never goes negative. Posting checks availability inside the same transaction under a row
  lock (`SELECT ... FOR UPDATE`) on the stock balance; a DB check constraint `quantity >= 0` is the backstop.
- Quantities are stored in the product's base unit. Pack units (carton, box) have a conversion
  factor to the base unit; lines also keep the entered unit and quantity for display.

**Money and costing**
- Money is `decimal` everywhere, never `float`/`double`. DB types: money `numeric(18,2)`,
  unit cost `numeric(18,4)`, quantity `numeric(18,3)`,
  unit conversion factor `numeric(18,6)`. Single currency per installation.
- Rounding happens in one shared helper (`MidpointRounding.AwayFromZero`), at line level, then totals.
- Weighted average costing per product per location:
  `newAvg = (oldQty*oldAvg + inQty*inCost) / (oldQty + inQty)`, recalculated on every inbound movement.
  Outbound movements use the current average and record it on the sale line as COGS.
- Sales returns come back at the cost recorded on the original sale line.
- Profit/loss for a period = net sales − COGS − expenses − stock write-offs, by business date.
- No tax in v1. Keep line/total structures able to gain a tax component later.

**Documents**
- Posted bills (sales, purchases, returns, adjustments, expenses, payments) are never edited or
  deleted. Corrections are a reversing document that references the original. Drafts may change.
- Customer and supplier balances are derived from their ledger entries, never stored as editable fields.
- Customer credit limits are enforced at posting.

**Offline POS**
- Each till caches products/prices and queues bills in IndexedDB while offline.
- Each offline bill has a client-generated GUID (idempotency key) and a per-till number (`T01-000123`).
  Sync is idempotent: replaying a bill never posts it twice.
- Offline bills post at sync time. If stock is insufficient the bill goes to the `SyncException`
  queue, unposted, until a manager fixes stock and posts it. The stock rule has no exceptions.
- Offline bills keep the till's sale time as business date; COGS uses the average at posting.
- Offline sales take any immediate payment method but never credit (credit needs a live balance).
- A printed receipt is final on the till too; corrections happen after sync via return/reversal.

**Data and time**
- Every schema change has an EF Core migration in the same change, and the migration is reviewed.
  Never edit an applied migration; add a new one.
- Timestamps are UTC `timestamptz`; business dates use the installation's configured time zone.
- The audit log is append-only: who, when, what, before/after for every create/post/reverse,
  price change, permission change, login, backup and restore.

## Coding standards

- Nullable reference types on, `TreatWarningsAsErrors` on, file-scoped namespaces, central package
  versions in `Directory.Packages.props`.
- Async all the way with `CancellationToken`; no `.Result` / `.Wait()`.
- Entities protect their invariants: private setters, factory methods, behaviour methods (`Post()`, `Reverse()`).
- Expected failures (validation, insufficient stock, credit limit) return a `Result`; exceptions are for bugs and infrastructure faults.
- Posting a document is one use case in one DB transaction, covering document, movements, ledger and audit.
- EF: configurations via `IEntityTypeConfiguration<T>`, no lazy loading, `AsNoTracking()` for reads,
  optimistic concurrency (`xmin`) on editable aggregates.
- Tests: Domain rules get unit tests; posting, costing, stock and ledger flows get integration
  tests against real PostgreSQL. Money/stock tests assert exact decimals.
- Integration test databases: the shared fixture in `tests/Tradivo.Testing` migrates a template
  database `tradivo_test_tpl_<runId>` once per run. Each test class gets its own copy
  (`CREATE DATABASE … TEMPLATE …`) and drops it afterwards. Tests never touch the dev database and never share data.
  The connection comes from the `TRADIVO_TEST_DB` environment variable. If it's missing, integration tests fail
  with a clear message; they never silently skip.
- Names in code match the PRD glossary. Small focused classes; no speculative abstractions.

## Security standards

- No secrets in code or committed config. Development uses `dotnet user-secrets`; production
  uses environment variables. `appsettings*.json` hold only non-secret defaults.
- Fallback authorization policy requires an authenticated user; every page and endpoint declares
  a permission policy. Roles map to permissions (e.g. `Sales.Post`, `Prices.Override`, `Backup.Restore`).
- Price overrides, discounts above limit, reversals and stock adjustments need explicit permissions.
- POS tills authenticate as registered devices plus a signed-in cashier; sync endpoints reject unknown devices.
- EF/parameterized queries only; never build SQL from strings. Validate all input at the Application layer.
- Excel uploads: size limit, `.xlsx` only, validate every row, report errors per row, import all-or-nothing.
- Identity lockout and login rate limiting on; HTTPS only; antiforgery on forms.
- Logs never contain passwords, tokens or connection strings. Backups contain all data: admin only, audited.

## Commands

```bash
dotnet tool restore                          # installs dotnet-ef from the local tool manifest
dotnet build Tradivo.slnx
dotnet test Tradivo.slnx                     # needs PostgreSQL running and TRADIVO_TEST_DB set
dotnet format Tradivo.slnx --verify-no-changes
dotnet run --project src/Tradivo.Web
dotnet ef migrations add <Name> -p src/Tradivo.Data -s src/Tradivo.Web
```

Local database: role `tradivo_dev` (`LOGIN CREATEDB`, not a superuser) owns the dev database `tradivo`
and creates the test databases. Its password lives only in user-secrets (`ConnectionStrings:Tradivo`)
and the user-level `TRADIVO_TEST_DB` environment variable. `pg_dump`/`pg_restore` come from the
PostgreSQL 19 install's `bin` folder.

The solution doesn't exist until the scaffold ticket runs. Until then these commands describe the target layout.

## Working agreement

- Work one ticket at a time from `docs/tickets/`. A task is done only when build and tests pass
  and you have seen them pass; report only verified results.
- The user is learning .NET. After each finished ticket, explain in 3–5 plain lines what changed and why.
- Ask before changing a domain rule above; update this file and `docs/prd.md` together when one changes.
