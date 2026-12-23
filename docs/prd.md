---
status: approved
version: 1.1
updated: 2026-12-23
---

# Tradivo: Product Requirements (v1)

`CLAUDE.md` holds the architecture and the non-negotiable domain rules; this PRD does not
restate them. It defines what v1 does and the exact acceptance rules tickets are built against.
Rule IDs (`INV-3`, `SAL-7`, …) are referenced from tickets and tests.

## 1. Goals and non-goals

**Goals**
- One shop (one `Location`) runs all buying, selling, stock, credit and expenses in Tradivo.
- Correct stock and correct profit/loss by construction: every number traces to posted documents.
- POS tills (up to 5) keep selling when the server or network is down.
- Owner sees profit/loss, stock value and who-owes-whom for any period in seconds.

**Non-goals for v1** (designed for, not built)
- Tax (GST/sales tax). Line/total structures leave room for a tax component.
- Multiple branches and stock transfers (every record already carries `LocationId`).
- Period close / accounting lock, full double-entry general ledger, bank reconciliation.
- Payment terminal, mobile wallet or FBR/e-invoicing API integrations.
- Scale (price-embedded) barcodes, customer-specific price lists, loyalty points, e-commerce.

## 2. Installation settings

| Setting | v1 value |
|---|---|
| Currency | PKR, symbol `Rs`, 2 decimal places |
| Time zone | `Asia/Karachi`; business date = local date of the document's timestamp |
| Scale target | Up to 50,000 products, 5 tills, 1,000,000 stock movements *(decided for you: typical large retail/wholesale shop)* |
| Receipt | 80 mm thermal, printed through the browser and the OS printer driver |
| Barcodes | Scan EAN-13, EAN-8, UPC-A, Code128 (keyboard-wedge scanners) |

## 3. Glossary (names code must use)

| Term | Meaning |
|---|---|
| `Product` | Sellable/stockable item with SKU, name, category, base unit, reorder level |
| `Unit` | A unit of measure (piece, kg, g, L, box, carton, dozen, sack…), each with `AllowsFraction` |
| `BaseUnit` | The unit stock is stored in for that product (piece, kg, L…) |
| `ProductUnit` | A unit a product is bought/sold in, with `Factor` = base units per one of this unit |
| `Barcode` | A code linked to one `ProductUnit` (scanning a carton barcode adds a carton) |
| `PriceLevel` | `Retail` or `Wholesale` |
| `ProductPrice` | Price for (`ProductUnit`, `PriceLevel`) |
| `Location` | A shop/warehouse; v1 has exactly one |
| `StockMovement` | Append-only signed base-unit quantity change with cost and source document |
| `StockBalance` | Current quantity and `AverageCost` per (product, location) |
| `Document` | Any bill/voucher with lifecycle Draft → Posted → Reversed |
| `PurchaseBill`, `PurchaseReturn` | Buying from / returning to a `Supplier` |
| `SalesInvoice` | Back-office sale, usually wholesale, to a `Customer` |
| `PosSale` | A till sale (receipt), retail or wholesale price level |
| `SalesReturn` | Goods returned by a customer, against a `SalesInvoice` or `PosSale` |
| `StockAdjustment`, `StockCount`, `OpeningStock` | Stock corrections, physical count, initial stock |
| `Expense`, `ExpenseCategory` | Business costs (rent, salaries, utilities…) |
| `Party` | Base of `Customer` and `Supplier`; `WalkInCustomer` is the built-in cash customer |
| `LedgerEntry` | Debit/credit line on a party's account; balance = sum of entries |
| `Payment` | `CustomerReceipt` or `SupplierPayment`, allocated to open documents |
| `PaymentMethod` | `Cash`, `Card`, `BankTransfer`, `MobileWallet` (non-cash need a reference) |
| `Reversal` | A posted document that exactly cancels another posted document |
| `Till`, `Device` | A registered POS station and the browser installation paired to it |
| `Shift` | A cashier's session on a till: opening float → sales → cash count |
| `SyncException` | An offline bill that could not be posted on sync, awaiting a manager |
| `AuditEntry` | Append-only record of who did what, when, before/after |

## 4. Users, roles and permissions

Roles are fixed in v1; Admin assigns users to one or more roles. Permissions are checked by
policy, never by role name in code.

| Permission | Admin | Manager | Cashier | Storekeeper | Accountant |
|---|:-:|:-:|:-:|:-:|:-:|
| `Users.Manage`, `Settings.Manage`, `Devices.Manage` | ✓ | | | | |
| `Backup.Run` | ✓ | ✓ | | | |
| `Backup.Restore` | ✓ | | | | |
| `Catalog.View` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `Catalog.Edit`, `Prices.Edit`, `Import.Run` | ✓ | ✓ | | | |
| `Parties.Edit` (customers, suppliers; credit limits also need `Credit.Override`) | ✓ | ✓ | | | ✓ |
| `Costs.View` (average cost, margins) | ✓ | ✓ | | ✓ | ✓ |
| `Pos.Sell`, `Shift.Own` | ✓ | ✓ | ✓ | | |
| `Discount.Approve` (above role limit) | ✓ | ✓ | | | |
| `Sales.Post` (`SalesInvoice`) | ✓ | ✓ | | | |
| `Returns.Post` (with original document) | ✓ | ✓ | ✓ | | |
| `Returns.Unreferenced` | ✓ | ✓ | | | |
| `Credit.Override` | ✓ | ✓ | | | |
| `Purchases.Post`, `PurchaseReturns.Post` | ✓ | ✓ | | ✓ | |
| `Stock.AdjustDraft` | ✓ | ✓ | | ✓ | |
| `Stock.AdjustPost`, `OpeningStock.Post` | ✓ | ✓ | | | |
| `Expenses.Post`, `Payments.Post` | ✓ | ✓ | | | ✓ |
| `Documents.Reverse`, `Documents.Backdate` | ✓ | ✓ | | | |
| `Reports.Sales`, `Reports.Stock` | ✓ | ✓ | | ✓ (stock only) | ✓ |
| `Reports.Financial` (P&L, aging, margin) | ✓ | ✓ | | | ✓ |
| `Audit.View` | ✓ | | | | |

- Discount limit per role (setting): Cashier 5 %, Manager and Admin unlimited. *(Decided for you.)*
- A Cashier sees no costs or margins anywhere.

## 5. Modules

Each rule is a checkable acceptance rule. "Rejected" means the use case returns a failed
`Result` with a user-readable message and nothing is persisted.

### 5.1 Identity and Audit
- **IDN-1** Users sign in with username + password; 5 failed attempts lock the account 15 min.
- **IDN-2** Passwords: min 10 chars; Admin can force reset; users change their own.
- **IDN-3** Every page and endpoint requires authentication plus a permission from §4.
- **IDN-4** Cashiers have a 4–6 digit POS PIN for fast and offline till sign-in (stored hashed).
- **IDN-5** The first Admin is created at `/setup`. It works only from localhost and only while no users exist.
- **AUD-1** An `AuditEntry` (user, UTC time, action, entity, id, before/after JSON, IP/device) is
  written in the same transaction for: create/edit of master data, every post/reverse, price
  change, discount approval, credit override, permission/user change, sign-in success/failure,
  backup, restore, import, device registration.
- **AUD-2** Audit entries cannot be updated or deleted through any code path; Admin can filter by
  user, action, entity and date.

### 5.2 Catalog
- **CAT-1** Product: unique SKU, name, optional category, base unit, reorder level, active flag.
- **CAT-2** A product has 1 or more `ProductUnit`s; the base unit has `Factor = 1`. Other factors
  are > 0 (e.g. carton 120, box 10, piece 1; sack 50 for a kg product; g 0.001).
  Once a product has movements, its base unit and existing factors are locked; new units can still be added.
- **CAT-3** Quantities in a unit with `AllowsFraction = false` must be whole numbers; fractional
  quantities have at most 3 decimals in the base unit.
- **CAT-4** Any number of custom-named pack units per product (dozen, bundle, sack…).
- **CAT-5** Each sellable `ProductUnit` must have a retail price; wholesale price is optional and
  falls back to retail when missing.
- **CAT-6** Barcodes are unique across all products and units. A product without a barcode can get
  a generated in-store EAN-13 (prefix `20`–`29`, valid check digit). 12-digit UPC-A codes are
  stored and looked up as EAN-13 with a leading `0`.
- **CAT-7** Price changes are audited with old and new values.
- **CAT-8** Products with movements cannot be deleted, only deactivated; inactive products can't be sold or bought.
- **CAT-9** Barcode labels (product name, price, barcode) can be printed for selected products/units and copy counts.

### 5.3 Excel import
- **IMP-1** Downloadable `.xlsx` templates for Products, Opening stock, Customers, Suppliers.
- **IMP-2** Upload limits: `.xlsx` only, ≤ 10 MB, ≤ 50,000 rows.
- **IMP-3** Every row is validated first; the user sees a preview (rows to create, rows to update,
  errors with row number and column). Any error blocks the whole import.
- **IMP-4** Products import upserts by SKU (creates new, updates existing); price changes are audited.
- **IMP-5** Opening stock import (SKU, unit, quantity, unit cost) creates a **draft** `OpeningStock` document.
- **IMP-6** Customers/Suppliers import (name, phone, address, credit limit, opening balance) posts an
  opening-balance `LedgerEntry` for non-zero balances.
- **IMP-7** Import is all-or-nothing in one transaction and writes one `AuditEntry` with counts.

### 5.4 Inventory
- **INV-1** Each `StockMovement` stores: product, location, signed base quantity, unit cost,
  `QuantityAfter`, `AverageCostAfter`, source document type/id/line, business date.
- **INV-2** Inbound movements recalculate the average (`CLAUDE.md` formula). When stock on hand is 0
  before the inbound, the new average is the inbound cost.
- **INV-3** An outbound movement uses the current average and never changes it.
- **INV-4** Any posting that would take a balance below 0 is rejected naming the product, the
  available quantity and the requested quantity.
- **INV-5** `OpeningStock`: inbound at the entered unit cost; allowed per product only while it has no other movements.
- **INV-6** `StockAdjustment` lines carry a reason (`Damage`, `Expiry`, `Theft`, `CountCorrection`,
  `InternalUse`, `Other` + note). Decreases go out at average cost; increases come in at average
  cost, or at an entered cost if stock is 0.
- **INV-7** Storekeeper creates a draft adjustment; only `Stock.AdjustPost` can post it.
- **INV-8** `StockCount`: user enters counted quantities; the system creates a draft
  `StockAdjustment` for the differences against the balance at count time.
- **INV-9** A product's stock card lists every movement with running quantity and average cost.

### 5.5 Parties, credit and payments
- **PAR-1** Customer and Supplier: name, phone, address, credit limit (customers; 0 = cash only), active.
- **PAR-2** Party balance = sum of its `LedgerEntry`s. Customer: debit = owes us. Supplier: credit = we owe.
- **PAR-3** Posting a credit `SalesInvoice`/`PosSale` is rejected when
  `currentBalance + unpaidAmountOfThisDocument > creditLimit`, unless a user with `Credit.Override`
  approves (reason required, audited).
- **PAR-4** A sale or purchase can be paid in full, partly or not at all at posting, with one or
  more `PaymentMethod`s; non-cash methods require a reference.
- **PAR-5** A `Payment` is allocated to open documents, oldest first by default or picked manually.
  Unallocated amounts remain as an advance on the account.
- **PAR-6** Aging buckets 0–30, 31–60, 61–90, 90+ days by document date, on unallocated document amounts.
- **PAR-7** `WalkInCustomer` exists and can never buy on credit.

### 5.6 Purchasing
- **PUR-1** `PurchaseBill`: supplier, supplier bill number, date, lines (product unit, quantity, unit
  cost, optional line discount), bill discount, amount paid.
- **PUR-2** Posting creates inbound movements at the line's net unit cost per base unit
  (line discount and a pro-rata share of the bill discount included), and supplier ledger entries.
- **PUR-3** The same supplier bill number can't be posted twice for one supplier.
- **PUR-4** `PurchaseReturn` references a posted bill; returned quantity ≤ received − already returned.
- **PUR-5** A purchase return issues stock at the current average cost (INV-3). The supplier is credited
  at the original net purchase cost. The difference is posted as `PurchaseReturnVariance` (a P&L line).

### 5.7 Sales
- **SAL-1** `SalesInvoice`: customer, date, price level (default Wholesale for customers), lines
  (product unit, quantity, unit price, line discount), bill discount, payments.
- **SAL-2** Unit price defaults from `ProductPrice`; changing it requires `Prices.Edit`, otherwise a
  discount within the role limit (§4) or a `Discount.Approve` approval.
- **SAL-3** Each line records its COGS = base quantity × the average cost at posting.
- **SAL-4** `SalesReturn` references a posted `SalesInvoice` or `PosSale`; quantity ≤ sold − already returned.
  Stock comes back at the original line's unit cost. Refunds are paid by any method, or credited to the customer account.
- **SAL-5** A return without an original document needs `Returns.Unreferenced`. It comes back at the
  current average cost (or an entered cost if stock is 0) at the current retail price.
- **SAL-6** Selling below average cost shows a warning to users with `Costs.View`. It doesn't block the sale.

### 5.8 POS (online and offline)
- **POS-1** A `Till` is paired to a browser `Device` with a one-time pairing code from Admin. The
  device receives a revocable token; sync endpoints reject unknown or revoked devices.
- **POS-2** The cashier signs in on the till with username + POS PIN. Works offline against PIN
  hashes cached at the last sync.
- **POS-3** The cashier opens a `Shift` with an opening float. All sales and refunds belong to a shift.
  Closing it records a counted cash amount and shows the variance. Shifts open and close offline
  too, and sync before their bills.
- **POS-4** Scanning a barcode adds 1 of that unit (or increments the line) within 200 ms from the
  local cache. Search by name/SKU is also available. Weight products accept a typed decimal quantity.
- **POS-5** Price level Retail by default; switching to Wholesale requires selecting a customer.
- **POS-6** Payment: split across methods, change shown for cash; credit only when online (PAR-3).
- **POS-7** Each sale gets a client GUID and a till number (`T01-000123`). Online and offline sales go
  through the same idempotent sync API; a repeated GUID returns the original result.
- **POS-8** Offline: catalog, prices, units, barcodes, customers (name and phone, no balances), active cashiers and PIN hashes are cached in
  IndexedDB and delta-synced at least every 5 minutes when online. Queued sales upload as soon
  as the server is reachable. The till shows the online/offline status and the number of queued bills.
- **POS-9** Offline sales: any immediate payment method, **no credit**, discounts only within the
  cashier's own limit (no approvals offline). A refund needs the original sale on this till's cache
  or the server.
- **POS-10** On sync, an offline sale that fails a rule (stock, inactive product, revoked device) becomes a
  `SyncException` with its reason, unposted. A manager resolves it by fixing the cause and posting it,
  or by writing it off with a reason. A write-off closes the exception without posting stock, ledger
  or revenue; its cash is listed separately on the day-end report so the shift variance is explained.
  Each sync exception stays visible until resolved.
- **POS-11** The receipt prints at 80 mm: shop header, till/bill number, date/time, cashier, lines,
  discounts, total, payments, change, and an "offline" mark when applicable. It can be reprinted
  (marked "COPY").

### 5.9 Finance and expenses
- **FIN-1** `Expense`: date, category, amount, payment method (+ reference), payee, note. Admin manages categories.
- **FIN-2** Expenses paid in cash from a till during a shift reduce that shift's expected cash.
- **FIN-3** `CustomerReceipt` and `SupplierPayment` follow PAR-4/PAR-5.

### 5.10 Admin: backup and restore
- **ADM-1** Daily automatic `pg_dump` (custom format) at a configured time into a configured folder. The last 30 backups are kept.
- **ADM-2** "Back up now" for `Backup.Run`. The backup list shows date, size and result. Failures are logged and shown on the dashboard.
- **ADM-3** Restore needs `Backup.Restore`, the admin's password re-entered, and the backup name typed to confirm.
  The app first takes a safety backup and enters maintenance mode (tills fall back to offline).
  Then it restores with `pg_restore` and audits the result.
- **ADM-4** The `pg_dump`/`pg_restore` paths and the backup folder are settings. The connection
  password is passed through the environment, never on the command line or in logs.

## 6. Document lifecycle

```
Draft ──post──> Posted ──reverse──> Reversed (+ a posted Reversal document)
  └──delete (drafts only)
```

- **DOC-1** Drafts are editable and deletable. Posted documents are read-only.
- **DOC-2** Posting validates everything and writes the document, movements, ledger entries,
  allocations and audit in one transaction. On failure nothing is written.
- **DOC-3** A reversal needs `Documents.Reverse` and a reason. It mirrors every stock and ledger effect
  of the original, dated on the reversal date. Payments allocated to the reversed document become an
  unallocated advance. A reversal that would make stock negative is rejected (INV-4).
  Mirroring an outbound movement brings stock back at the original movement's unit cost. Mirroring an
  inbound movement issues stock at the current average (INV-3). Payments, purchase returns and sales
  returns are reversible too. A bill with posted returns is reversed only after its returns are.
- **DOC-4** Reversed documents and their reversals are both visible and linked. A document can be reversed only once.
- **DOC-5** Document dates default to today; another date needs `Documents.Backdate`, and future dates are rejected.
- **DOC-6** Document numbers are gapless per type and location (`PB-000001`, `SI-000001`…). Till sales use the per-till series (POS-7).

## 7. Reports (all for any date range, by business date)

Let *period* be `[from, to]` inclusive, by business date. Reversals count on their own date.

| Report | Formula / content |
|---|---|
| **Profit & loss** | `NetSales = Σ sale line net amounts (SalesInvoice + PosSale, after line and pro-rata bill discounts) − Σ SalesReturn amounts`<br>`COGS = Σ sale line COGS − Σ return line cost (SAL-4/5)`<br>`GrossProfit = NetSales − COGS`<br>`StockWriteOffs = Σ adjustment decreases at cost − Σ adjustment increases at cost`<br>`NetProfit = GrossProfit − Expenses − StockWriteOffs + PurchaseReturnVariance`<br>Reversals subtract their original's amounts in each term; COGS and write-off terms use the reversing movement's actual cost (DOC-3), so COGS always equals movement cost. Shows each term and gross margin % = `GrossProfit / NetSales`. |
| **Stock valuation** | As of a date: per product `QuantityAfter × AverageCostAfter` of its last movement on/before the date; total. |
| **Low stock** | Active products with quantity ≤ reorder level. |
| **Day-end / shift** | Per shift: `ExpectedCash = OpeningFloat + cash sales − cash refunds + cash receipts − cash expenses`; counted; variance. Totals by till, cashier and payment method. |
| **Sales summary** | Net sales, bills count, average bill, by day / cashier / payment method / price level. |
| **Receivables / payables aging** | Per party: balance and the PAR-6 buckets. |
| **Best sellers & margin** | Per product: quantity (base units), net sales, COGS, gross profit, margin %. Sortable, top N. |

- **RPT-1** Every report reconciles: P&L `COGS` equals the sum of the relevant movements' cost, and stock valuation at
  `to` equals valuation at `from` plus inbound cost minus outbound cost in between. Integration tests check this.
- **RPT-2** Financial reports need `Reports.Financial`. All reports export to `.xlsx`.

## 8. Non-functional requirements

| Area | Requirement |
|---|---|
| Performance | POS scan-to-line ≤ 200 ms (local). Posting a 50-line document ≤ 1 s p95. Any report over 1 year ≤ 5 s at §2 scale |
| Concurrency | Two tills selling the last unit at once: one posts, the other gets a `SyncException`/rejection. Never negative |
| Reliability | No posted data is lost when a till crashes mid-sale. The offline queue survives browser restart |
| Backup | ADM-1..4. A restore is rehearsed by an automated test against a throwaway database |
| Audit | AUD-1..2 |
| Security | `CLAUDE.md` security standards. Device tokens are revocable. HTTPS on the LAN |
| Usability | POS works keyboard/scanner-only. Back office works at 1366×768 |
| Deployment | One server PC on the shop LAN (Windows), PostgreSQL 19, app as a Windows service; tills are Chrome/Edge PWAs |

## 9. Open questions

1. Should selling below average cost be **blocked** for cashiers, not just warned (SAL-6)?
2. Is backup encryption needed, if backups go to a USB drive that could be lost?
3. Will price-embedded scale barcodes be needed later (weighed goods labelled by a scale)?
4. Will customer-specific prices or payment terms (due dates for aging) be needed?
