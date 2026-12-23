---
id: 47
title: Excel export for all reports
phase: 9
status: todo
attempts: 0
depends_on: [42, 43, 44, 45, 46]
---
## Goal
Every report can be exported to `.xlsx` with exactly the numbers shown on screen.

## PRD references
RPT-2, §7

## Acceptance criteria
- [ ] Every §7 report page has "Export to Excel", using the same filters and the same application query as the screen. (RPT-2)
- [ ] Built with ClosedXML. Money cells are numeric with format `#,##0.00`, quantities `0.000`, percentages `0.00%`. Never text.
- [ ] Sheet header: report name, period/as-of date, filters, generated at (`Asia/Karachi` time) and user.
- [ ] File name: `tradivo-<report>-<from>-<to>.xlsx`.
- [ ] Export applies the same permission as viewing the report. Cashiers can't export cost or financial reports.
- [ ] A 50,000-row stock valuation exports in ≤ 10 s and is streamed to the response, not buffered as a string.

## Required tests
- Integration (PostgreSQL, Testcontainers): for each report, the exported file read back with ClosedXML
  matches the report query result cell by cell with exact decimals (use the 042–046 worked datasets).
- Integration: cells are numeric type, not strings.
- Integration: authorization by role on each export endpoint.

## Out of scope
The report logic itself (042–046), performance tuning (052).

## Attempt log
