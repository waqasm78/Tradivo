---
id: 1
title: Scaffold solution, build and test infrastructure
phase: 0
status: todo
attempts: 0
depends_on: []
---
## Goal
Create the empty, buildable, testable solution skeleton every later ticket builds on, matching the
architecture and commands in `CLAUDE.md`. No business features.

## PRD references
§8 Deployment; `CLAUDE.md` Stack, Architecture, Commands, Security (no secrets).

## Acceptance criteria
- [ ] `dotnet --list-sdks` shows a 10.0.x SDK. If not, stop and report `BLOCKED: .NET 10 SDK not installed (found 9.0.321)`. Do not target net9.0.
- [ ] `global.json` pins SDK `10.0.100` with `rollForward: latestFeature`.
- [ ] `Tradivo.slnx` contains `src/Tradivo.Domain`, `Tradivo.Application`, `Tradivo.Data`, `Tradivo.Web` (Blazor Web App, interactive server), `Tradivo.Pos` (standalone Blazor WebAssembly PWA), `Tradivo.Contracts`; and a test project per src project under `tests/` plus `tests/Tradivo.Testing` (shared test helpers).
- [ ] Project references follow `CLAUDE.md`: Web → Application, Data, Contracts, Pos; Data → Application, Domain; Application → Domain; Pos → Contracts. Domain references no other Tradivo project and no EF Core/ASP.NET package.
- [ ] Web serves the Pos app under `/pos` (same origin, so no CORS needed); `/pos` loads in a browser.
- [ ] `Directory.Build.props`: `net10.0`, `Nullable` enable, `ImplicitUsings` enable, `TreatWarningsAsErrors` true, `EnforceCodeStyleInBuild` true, `LangVersion` latest.
- [ ] `Directory.Packages.props` with central versions. Only free, permissively licensed packages: Npgsql.EntityFrameworkCore.PostgreSQL, Microsoft.EntityFrameworkCore.Design, Serilog.AspNetCore, xunit.v3, Shouldly, NSubstitute, Testcontainers.PostgreSql, Microsoft.AspNetCore.Mvc.Testing.
- [ ] `.editorconfig` (file-scoped namespaces, 4-space indent, `var` preferences) and `.gitignore` (bin, obj, `.env`, `*.user`, backups folder, `.vs`).
- [ ] `docker-compose.yml` with service `db`: `postgres:17`, port 5432, a named volume, `POSTGRES_PASSWORD` read from `.env`. `.env` is gitignored; a committed `.env.example` contains placeholders only.
- [ ] `.config/dotnet-tools.json` with `dotnet-ef` (10.x); `dotnet tool restore` succeeds.
- [ ] The Web connection string key is `ConnectionStrings:Tradivo`, read from user-secrets in Development and environment variables otherwise. No connection string with a password in any committed file.
- [ ] `GET /health` returns 200 `Healthy` when PostgreSQL is reachable and 503 when it isn't.
- [ ] Serilog writes to console and a rolling file in `logs/` (gitignored).
- [ ] `dotnet build Tradivo.slnx` gives 0 warnings; `dotnet test Tradivo.slnx` passes; `dotnet format Tradivo.slnx --verify-no-changes` passes.

## Required tests
- Integration (Web.Tests): `WebApplicationFactory` + a Testcontainers `postgres:17` container. `GET /health` returns 200.
- Integration (Web.Tests): with an unreachable connection string, `/health` returns 503.
- Unit (Domain.Tests): architecture test via reflection. `Tradivo.Domain` references no `Tradivo.*`, `Microsoft.EntityFrameworkCore*` or `Microsoft.AspNetCore*` assembly. Application references no Data or Web.
- `tests/Tradivo.Testing` provides a reusable PostgreSQL container fixture (one container per test run).

## Out of scope
Shared kernel types (002), DbContext/migrations (003), authentication (004), any UI beyond the
default layout and the `/pos` placeholder.

## Attempt log
