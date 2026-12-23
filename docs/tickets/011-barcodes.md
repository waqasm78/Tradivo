---
id: 11
title: "Barcodes: unique codes, in-store EAN-13, lookup"
phase: 2
status: todo
attempts: 0
depends_on: [9]
---
## Goal
Link barcodes to product units, validate them, generate in-store codes for unlabelled goods, and
provide the one lookup that sales and the POS use to turn a scan into a product unit.

## PRD references
CAT-6; §2 Barcodes (EAN-13, EAN-8, UPC-A, Code128); POS-4 uses the lookup later.

## Acceptance criteria
- [ ] `Barcode` (Code, ProductUnit). Codes are unique across all products and units, backed by a unique DB index.
- [ ] Validation: 13-digit numeric codes need a valid EAN-13 check digit, and 8-digit ones a valid EAN-8 check digit. 12-digit numeric codes are treated as UPC-A (check digit validated). Any other code is accepted as Code128 if it is 1–48 printable ASCII chars.
  `4006381333931` valid; `4006381333932` rejected; `96385074` valid EAN-8.
- [ ] UPC-A normalization: a 12-digit UPC-A is stored and looked up as EAN-13 with a leading `0`. Scanning `036000291452` or `0036000291452` finds the same unit.
- [ ] Generate in-store EAN-13 (`Catalog.Edit`): `2` + `0` + 10-digit sequence + check digit, drawn from a DB sequence. First generated code is `2000000000015`. Generated codes never collide with an existing code (skipped if present).
- [ ] `IBarcodeLookup.FindAsync(code)` returns product unit, product, unit and factor. It is not found when the product is inactive. Lookup by exact code is indexed, ≤ 5 ms at 100,000 barcodes.
- [ ] Barcode add/remove from the product edit page; changes audited.

## Required tests
- Unit (Domain.Tests): check digit table tests (EAN-13, EAN-8, UPC-A) including invalid digits; Code128 length and character limits.
- Unit: generator produces `2000000000015` for sequence 1 and a valid check digit for 1,000 random sequences.
- Integration (Data.Tests): duplicate code rejected at the DB even across products; UPC/EAN-13 normalization lookup.
- Integration: inactive product's barcode not found.

## Out of scope
Label printing (012), POS scanning (033), scale barcodes (post-v1).

## Attempt log
