---
id: 7
title: "Settings, the single location, back-office shell"
phase: 1
status: todo
attempts: 0
depends_on: [6]
---
## Goal
Store installation settings, seed the one location that every stock and document row will reference,
and give the back office a navigable shell that only shows what the user is allowed to use.

## PRD references
§2 Installation settings, §4 discount limits; `CLAUDE.md` Architecture (`LocationId` everywhere).

## Acceptance criteria
- [ ] `InstallationSettings` is a single row with: shop name, address, phone, receipt footer, currency code `PKR`, symbol `Rs`, money decimals `2`, time zone `Asia/Karachi`, and a discount limit % per role (Cashier `5`, Manager/Admin `null` = unlimited, others `0`). It has xmin concurrency.
- [ ] Currency, decimals and time zone are shown read-only in v1. Shop details and discount limits are editable with `Settings.Manage`. Limits are 0–100 with at most 2 dp.
- [ ] Every settings change writes an `AuditEntry` with before/after.
- [ ] `IBusinessCalendar` (002) reads the time zone from settings, cached and refreshed on change.
- [ ] `IDiscountPolicy.MaxDiscountPercent(user)` returns the most generous limit across the user's roles (`null` = unlimited).
- [ ] `Location` entity (Id, Code, Name, IsActive). A migration seeds exactly one `MAIN` location. `ICurrentLocation` returns it, and the UI has no location picker in v1.
- [ ] Shell layout: top bar (shop name, user, sign-out) and side navigation grouped by module. Each nav item is shown only if the user has its permission. A home page shows "Welcome, {DisplayName}".
- [ ] Layout is usable at 1366×768 with no horizontal scroll (§8 Usability).

## Required tests
- Unit (Application.Tests): `IDiscountPolicy` with Cashier only → 5; Cashier + Manager → unlimited; Storekeeper → 0.
- Integration (Web.Tests): Accountant can't save settings (403); Admin save writes an audit entry; a concurrent edit gets a conflict message.
- Integration (Data.Tests): exactly one location after migrating twice (idempotent seed).
- Integration: business date changes when the time zone setting changes, with a fake clock.

## Out of scope
Backup settings (048), receipt layout (035), multiple locations (post-v1).

## Attempt log
