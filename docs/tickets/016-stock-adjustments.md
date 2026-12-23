---
id: 16
title: "Stock adjustments: draft, approve, post"
phase: 3
status: todo
attempts: 0
depends_on: [14]
---
## Goal
Record stock corrections (damage, theft, expiry, count corrections) as reasoned adjustment documents.
A storekeeper drafts them and a manager posts them, at correct cost, so P&L can report write-offs.

## PRD references
INV-6, INV-7, INV-4, DOC-1, DOC-2, DOC-5, DOC-6; §7 P&L `StockWriteOffs`.

## Acceptance criteria
- [ ] `StockAdjustment` document: status, date, note, lines (ProductUnit, Direction `Increase|Decrease`, Quantity > 0 in that unit, Reason, Note, optional EnteredUnitCost), number `SA-000001`.
- [ ] INV-6 reasons: `Damage`, `Expiry`, `Theft`, `CountCorrection`, `InternalUse`, `Other`. `Other` requires a note of ≥ 5 characters.
- [ ] INV-7: `Stock.AdjustDraft` can create/edit/delete drafts; only `Stock.AdjustPost` can post.
- [ ] Decrease lines go out at the current average (INV-3). Increase lines come in at the current average when the balance is > 0, so the average is unchanged. When the balance is 0, an EnteredUnitCost (per entered unit, converted to base) is required, and posting fails with "Enter a unit cost: product has no stock" if missing. An EnteredUnitCost on a line whose balance is > 0 is rejected.
- [ ] Each posted line stores its movement value, used by P&L (`StockWriteOffs` = decreases − increases).
- [ ] Example: balance 20 pc @ 116.2000. Decrease 2 pc Damage → out at 116.2000, value −232.40, balance 18 @ 116.2000. Increase 1 pc CountCorrection → in at 116.2000, balance 19 @ 116.2000.
- [ ] Example at zero stock: increase 5 kg with EnteredUnitCost 50.0000 → balance 5 @ 50.0000.
- [ ] Decrease beyond stock → INV-4 rejection for the whole document; it stays draft.
- [ ] Posting runs in one transaction with numbering, date rule, movements and `AuditEntry`.
- [ ] UI: list with status/reason filters, editor, and a "Post" action visible only with `Stock.AdjustPost`. Values are visible only with `Costs.View`.

## Required tests
- Integration (Testcontainers): both examples with exact balances and values.
- Integration: zero-stock increase without cost rejected; with cost accepted; cost on a non-zero-balance line rejected.
- Integration: Storekeeper can save a draft but gets 403 on post; Manager posts.
- Integration: decrease beyond stock rejected and no number consumed.
- Unit: `Other` reason needs a note.

## Out of scope
Stock count sheets (017), reversal (019), P&L report (042).

## Attempt log
