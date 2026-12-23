---
id: 24
title: "Purchase bills: draft and post"
phase: 5
status: todo
attempts: 0
depends_on: [14, 22]
---
## Goal
Let storekeepers and managers enter supplier bills as drafts and post them. Posting brings
stock in at the true net cost, updates the weighted average, and records what is owed and paid.

## PRD references
PUR-1, PUR-2, PUR-3, PAR-4, INV-1, INV-2, CAT-3, DOC-1, DOC-2, DOC-5, DOC-6, AUD-1.

## Acceptance criteria
- [ ] A `PurchaseBill` draft has supplier, supplier bill number, date, lines (product unit, quantity, unit cost, optional line discount), bill discount and payments (PUR-1). Drafts can be edited and deleted (DOC-1).
- [ ] Posting requires `Purchases.Post`. It is rejected for an inactive supplier or product, a quantity that isn't whole for a whole-number unit, a base quantity with more than 3 decimals (CAT-3), or a future date (DOC-5).
- [ ] The bill discount is shared pro-rata by line net amount, each share rounded to 2 dp, and the rounding remainder goes to the last line. Example: three lines of 100.00 with a bill discount of 10.00 give shares 3.33 / 3.33 / 3.34.
- [ ] Unit cost per base unit = round4((line amount − line discount − bill discount share) / base quantity) (PUR-2). Example: 2 cartons at 1,200.00 (factor 12), share 24.00 → 2,376.00 / 24 = 99.0000.
- [ ] Average example (INV-2): stock of 10 pcs at 90.0000, then the bill above posts 24 pcs at 99.0000. New average = round4((900.00 + 2,376.00) / 34) = 96.3529, with `QuantityAfter` 34.
- [ ] Posting writes, in one transaction: number `PB-000001`, inbound movements, supplier ledger Credit for the bill total, an open item for the total, and for any amount paid a `SupplierPayment` allocated to this bill (PAR-4) plus audit (DOC-2).
- [ ] Amount paid must be between 0.00 and the bill total inclusive. Non-cash payments need a reference.
- [ ] The same supplier bill number (trimmed, case-insensitive) can't be posted twice for one supplier (PUR-3). A unique index enforces it.
- [ ] Posted bills are read-only. Update and delete are rejected at the Application and Data layers (DOC-1).

## Required tests
- Unit: pro-rata discount with remainder; net unit cost; average formula including zero opening stock (average = inbound cost).
- Integration (PostgreSQL): the worked examples above with exact decimals in movements, balance and ledger; partial payment of 1,000.00 on a 2,376.00 bill leaves outstanding 1,376.00; duplicate supplier bill number rejected (also concurrently); 403 for a Cashier; editing a posted bill rejected; a failure mid-post leaves no rows.

## Out of scope
- Purchase returns: 025. Reversal: 026. Excel export: 047.

## Attempt log
