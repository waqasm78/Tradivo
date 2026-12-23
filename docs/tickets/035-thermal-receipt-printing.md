---
id: 35
title: Thermal receipt printing and reprint
phase: 7
status: todo
attempts: 0
depends_on: [34]
---
## Goal
Print an 80 mm receipt for every completed till sale through the browser and the OS printer
driver, and allow reprints clearly marked as copies.

## PRD references
POS-11, POS-7, §2 Receipt, CLAUDE.md Offline POS (printed receipt is final).

## Acceptance criteria
- [ ] The receipt is rendered from data held on the till, so it prints offline too. Contents (POS-11):
  - shop header (name, address, phone from settings), till code and bill number
  - date/time in `Asia/Karachi`, cashier
  - lines: name, quantity + unit, unit price, line total
  - discounts, net total, each payment with method and reference, change
- [ ] The bill number is also printed as a Code128 barcode so 036 can scan it for refunds.
- [ ] Sales captured offline print an "OFFLINE" mark. Reprints print "COPY" prominently. Reprint requires the sale to exist on this till or the server.
- [ ] Print CSS targets 80 mm paper width (72 mm printable), monospaced amounts right-aligned, `Rs` with 2 dp, and no browser header/footer.
- [ ] Printing starts automatically after the sale completes. The till docs explain Chrome/Edge `--kiosk-printing` for silent printing.
- [ ] Every reprint writes an `AuditEntry` (sale, cashier, time) once the till is online.
- [ ] Long product names wrap without breaking the column alignment of amounts.

## Required tests
- bUnit: receipt component renders all POS-11 fields for a sample sale (cash + card with reference, a discount, change 265.50); "OFFLINE" and "COPY" marks; long-name wrapping.
- Unit: Code128 encoding of `T01-000123` matches the known reference pattern.
- Integration (WebApplicationFactory): reprint audit endpoint requires a session and records the entry.

## Out of scope
- Barcode labels: 012. ESC/POS raw printing: not in v1. Refunds: 036.

## Attempt log
