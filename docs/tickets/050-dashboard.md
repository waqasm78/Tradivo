---
id: 50
title: Dashboard
phase: 10
status: todo
attempts: 0
depends_on: [39, 43, 44, 48]
---
## Goal
After sign-in, each user sees the numbers and alerts that matter for their role at a glance.

## PRD references
ADM-2, §7, POS-10, §4

## Acceptance criteria
- [ ] Tiles shown by permission only:
  - today's net sales and bill count (`Reports.Sales`)
  - low-stock count linking to 043 (`Reports.Stock`)
  - unresolved SyncException count linking to 039 (`Sales.Post`)
  - last backup status (`Backup.Run`)
  - open shifts per till and each till's last sync time (`Reports.Sales`)
- [ ] The backup tile is red when the last backup failed or no successful backup exists in the last 26 h. (ADM-2)
- [ ] A till tile is amber when its last sync is older than 15 minutes during an open shift.
- [ ] "Today" is the `Asia/Karachi` business date.
- [ ] Tile numbers come from the same application queries as the reports (043, 044) and never diverge.
- [ ] A Cashier sees no cost or financial figures. The dashboard loads in ≤ 2 s at §2 scale (checked in 052).

## Required tests
- Integration (PostgreSQL, Testcontainers): tile values equal the 043/044 report results for the same data.
- Integration: a sale at `2026-12-31T19:30:00Z` counts on the 2027-01-01 dashboard, not 2026-12-31.
- Integration: backup tile red after a failure and after 26 h without success; green after a success.
- bUnit: per-role tile visibility (Admin, Manager, Cashier, Storekeeper, Accountant).

## Out of scope
The reports themselves (042–046), backup logic (048), performance tuning (052).

## Attempt log
