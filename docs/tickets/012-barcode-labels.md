---
id: 12
title: Barcode label printing
phase: 2
status: todo
attempts: 0
depends_on: [10, 11]
---
## Goal
Print scannable barcode labels with name and price for chosen product units, through the browser
and any OS-installed label or sheet printer.

## PRD references
CAT-9; §2 Barcodes; `CLAUDE.md` free tools only.

## Acceptance criteria
- [ ] Label print page (`Catalog.Edit`): pick products/units (search or category), set copies per unit (1–500), choose a label size preset (38×25 mm default, 50×30 mm, A4 sheet of 3×8) and preview.
- [ ] Each label shows the product name (truncated to fit, no overflow), unit, retail price as `Rs 1,150.00`, the barcode and its human-readable text.
- [ ] Barcodes are rendered server-side as SVG with ZXing.Net (Apache-2.0): EAN-13/EAN-8 for numeric codes of those types, Code128 otherwise.
- [ ] Units without a barcode are listed with a "Generate barcode" action (011) before printing.
- [ ] Print CSS: `@page` size matches the preset, and each label is page-break safe. No browser headers/footers are needed; the page tells the user to disable them, and to use kiosk printing for repeat runs.
- [ ] Printing is read-only and writes one `AuditEntry` (products, copies).

## Required tests
- Unit (Web.Tests or Application.Tests): generated SVG for `4006381333931` decodes back to the same code with the ZXing reader; same for a Code128 value `SKU-ABC-12`.
- Unit: price formatting `1150m → "Rs 1,150.00"`, using the settings symbol and decimals.
- Integration (Web.Tests): Cashier gets 403; label page for 3 units × 2 copies renders 6 labels.

## Out of scope
Printer-native languages (ZPL/TSPL), receipt printing (035).

## Attempt log
