---
id: 13
title: Excel import framework and products import
phase: 2
status: todo
attempts: 0
depends_on: [10, 11]
---
## Goal
Build a reusable, safe Excel import pipeline (template → upload → validate → preview → confirm →
all-or-nothing apply) and use it first for products with units, barcodes and prices.

## PRD references
IMP-1, IMP-2, IMP-3, IMP-4, IMP-7; CAT-1–7 validation; `CLAUDE.md` Security (uploads).

## Acceptance criteria
- [ ] The framework (Application, ClosedXML in Data or Web) has an `IImportDefinition<TRow>` per entity, with columns, parsing, row validation and apply. Later imports (015, 021) only add a definition.
- [ ] IMP-1: downloadable `.xlsx` template with a header row, one sample row and an "Instructions" sheet listing every column, whether it's required, and allowed values.
- [ ] IMP-2: rejects files that aren't `.xlsx` by extension **and** by content (ZIP/OOXML signature), files > 10 MB and files with > 50,000 data rows, before parsing rows. Macros and external links are ignored. Formula cells use their cached value; error cells are row errors.
- [ ] IMP-3: preview shows counts (create / update / error) and a list of errors with row number, column name and message. If there are any errors, the Confirm button is disabled.
- [ ] Confirm applies exactly the previewed file. The preview is stored server-side under an import id with the file's SHA-256 and expires after 30 minutes; a mismatch or expiry needs a new upload.
- [ ] Products sheet has one row per (SKU, Unit): SKU, Name, Category, BaseUnit, ReorderLevel, Unit, Factor, Barcode, RetailPrice, WholesalePrice. Product-level columns must agree across rows of the same SKU.
- [ ] IMP-4: upsert by SKU. Rows reuse all catalog rules from 009–011: fraction rules, base factor 1, barcode check digits and uniqueness (also within the file), 2-dp prices, locked factors on used products. Unknown categories are created.
- [ ] IMP-7: apply runs in one transaction. Price changes are audited per price (CAT-7), plus one import `AuditEntry` (file name, hash, created/updated counts). Any failure leaves the DB unchanged.
- [ ] Requires `Import.Run`. Validating and previewing 50,000 rows takes ≤ 60 s.

## Required tests
- Integration (Web.Tests, Testcontainers): happy path creates 3 products with 2 units each; re-import with a changed price updates 1 price and audits it.
- Integration: one bad row among 1,000 → preview shows it with row/column; nothing applied.
- Integration: `.xlsx`-named text file rejected; 10 MB + 1 byte rejected; 50,001 rows rejected.
- Integration: duplicate barcode within the file reported on both rows; hash mismatch on confirm rejected.
- Integration: Storekeeper gets 403.

## Out of scope
Opening stock import (015), customers/suppliers import (021), report export (047).

## Attempt log
