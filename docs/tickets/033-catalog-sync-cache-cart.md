---
id: 33
title: Catalog sync API, IndexedDB cache, scan and search to cart
phase: 7
status: todo
attempts: 0
depends_on: [10, 11, 32]
---
## Goal
Give the till a local copy of the sellable catalog that stays current through delta sync, so
scanning and searching are instant and keep working when the server is unreachable.

## PRD references
POS-4, POS-8 (catalog part), CAT-3, CAT-5, CAT-6, §8 Performance.

## Acceptance criteria
- [ ] `GET /api/pos/v1/catalog?since={cursor}` returns products, product units, barcodes, retail/wholesale prices and active flags changed after the cursor, plus a new cursor. Deactivated items come back as tombstones. Without `since` it returns a full snapshot, paged.
- [ ] The payload never contains costs or margins, since Cashiers don't see them (§4).
- [ ] The cursor is a monotonic change sequence (not wall-clock time), so no change is missed between pages or concurrent edits.
- [ ] The till stores the catalog in IndexedDB. It runs a full sync on first sign-in and delta syncs every 5 minutes while online (POS-8), showing "Catalog updated at hh:mm".
- [ ] Scanning a barcode adds 1 of that barcode's unit, or increments that line (POS-4). An unknown barcode shows a clear message and a beep, and adds nothing.
- [ ] Search by name or SKU (prefix and contains) returns results as the cashier types.
- [ ] Weight products accept a typed decimal quantity (e.g. 0.750 kg). Whole units reject decimals (CAT-3).
- [ ] With 50,000 products cached, scan-to-line takes ≤ 200 ms on a mid-range PC (§8). This is measured and recorded in the report.
- [ ] Changing a price in the back office reaches the till on the next delta sync.

## Required tests
- Unit: delta merge (insert, update, tombstone) into the local store abstraction; barcode → unit lookup.
- Integration (PostgreSQL + WebApplicationFactory): snapshot then delta returns only changed rows; concurrent edit during paging isn't missed; payload has no cost fields (asserted on JSON); 401 without device token or session.
- bUnit: scan adds a line and increments on a repeat scan; unknown barcode; decimal quantity rules.
- Performance: a scripted test or benchmark for lookup across 50,000 cached products, results in the report.

## Out of scope
- Posting sales: 034. Cashier/PIN cache for offline sign-in: 037. Offline queue: 038.

## Attempt log
