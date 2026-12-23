---
status: approved
updated: 2026-12-23
---

# Tradivo: Build plan (v1)

Built from `docs/prd.md` (approved). Each ticket is one vertical slice: domain + application +
data + UI/API + tests, small enough for one developer run. Ticket files live in `docs/tickets/`
and hold the live `status` and `attempts`; this file is only the order and the map.

**Ordering principle:** the stock and money engine (phase 3) is built and proven before any
document that moves stock or money uses it. Every later phase reuses it, never re-implements it.

**Workflow:** after each ticket passes build, tests and review, commit it on `main` as one commit
(`feat(NNN): <title>`), so each ticket's diff stays reviewable and reversible (user decision, 2026-12-23).

## Phases and tickets

| # | Ticket | PRD rules | Depends on |
|---|---|---|---|
| **0** | **Scaffold** | | |
| 001 | Scaffold solution, build and test infrastructure | §8 Deployment | — |
| 002 | Shared kernel: Result, money rounding, quantities, business clock | §2, CLAUDE.md money | 001 |
| 003 | Data foundation: DbContext, conventions, transactions, first migration | CLAUDE.md data | 002 |
| **1** | **Foundation** | | |
| 004 | Identity: users, sign-in, lockout, password policy | IDN-1, IDN-2 | 003 |
| 005 | Permissions: policies, fixed roles, user management UI | IDN-3, §4 | 004 |
| 006 | Audit log: append-only entries and admin viewer | AUD-1, AUD-2 | 005 |
| 007 | Settings, the single location, back-office shell | §2, §4 discount limits | 006 |
| 008 | Document numbering and document dates | DOC-5, DOC-6 | 007 |
| **2** | **Catalog** | | |
| 009 | Units and products with pack-unit conversions | CAT-1–4, CAT-8 | 007 |
| 010 | Retail and wholesale prices per product unit | CAT-5, CAT-7 | 009 |
| 011 | Barcodes: unique codes, in-store EAN-13, lookup | CAT-6 | 009 |
| 012 | Barcode label printing | CAT-9 | 010, 011 |
| 013 | Excel import framework and products import | IMP-1–4, IMP-7 | 010, 011 |
| **3** | **Inventory core** | | |
| 014 | Stock engine: movements, balances, weighted average, row locks | INV-1–4 | 008, 009 |
| 015 | Opening stock document and opening stock import | INV-5, IMP-5 | 013, 014 |
| 016 | Stock adjustments: draft, approve, post | INV-6, INV-7 | 014 |
| 017 | Stock count to draft adjustment | INV-8 | 016 |
| 018 | Stock card | INV-9 | 014 |
| 019 | Reversal framework; reversing opening stock and adjustments | DOC-1–4 | 015, 016 |
| **4** | **Parties** | | |
| 020 | Customers, suppliers and the walk-in customer | PAR-1, PAR-7 | 007 |
| 021 | Party ledger, balances, opening balances and party import | PAR-2, IMP-6 | 008, 013, 020 |
| 022 | Customer receipts and supplier payments with allocation | PAR-4, PAR-5, FIN-3, DOC-3 | 019, 021 |
| 023 | Credit limit check and manager override | PAR-3 | 021 |
| **5** | **Purchasing** | | |
| 024 | Purchase bills: draft and post | PUR-1–3, PAR-4 | 014, 022 |
| 025 | Purchase returns with return variance | PUR-4, PUR-5, DOC-3 | 019, 024 |
| 026 | Purchase bill reversal | DOC-3 | 019, 024 |
| **6** | **Sales** | | |
| 027 | Sales invoice draft with pricing and discount rules | SAL-1, SAL-2 | 008, 010, 020 |
| 028 | Sales invoice posting: COGS, ledger, credit, payments | SAL-3, SAL-6, PAR-3, PAR-4 | 014, 022, 023, 027 |
| 029 | Sales returns, referenced and unreferenced | SAL-4, SAL-5, DOC-3 | 019, 028 |
| 030 | Sales invoice reversal | DOC-3 | 019, 028 |
| **7** | **POS online** | | |
| 031 | Tills and device pairing | POS-1 | 006, 007 |
| 032 | POS app shell: PWA, cashier PIN sign-in, shifts | IDN-4, POS-2 (online), POS-3 | 004, 031 |
| 033 | Catalog sync API, IndexedDB cache, scan and search to cart | POS-4, POS-8 (catalog) | 010, 011, 032 |
| 034 | POS sale posting through the idempotent sync API | POS-5–7 | 028, 033 |
| 035 | Thermal receipt printing and reprint | POS-11 | 034 |
| 036 | Refunds at the till | SAL-4 (POS), POS-9 (refunds) | 029, 034 |
| **8** | **POS offline** | | |
| 037 | Offline cashier sign-in with cached PIN hashes | POS-2 (offline) | 032, 033 |
| 038 | Offline sale queue and shifts, background upload, status indicator | POS-3 (offline), POS-8, POS-9 | 034, 037 |
| 039 | SyncException queue and manager resolution | POS-10 | 038 |
| 040 | Concurrency and resilience tests for tills | §8 Concurrency, Reliability | 038 |
| **9** | **Finance and reports** | | |
| 041 | Expenses and categories, including till cash expenses | FIN-1, FIN-2 | 019, 022, 032 |
| 042 | Profit and loss report with reconciliation tests | §7 P&L, RPT-1 | 016, 025, 029, 041 |
| 043 | Stock valuation and low stock reports | §7, RPT-1 | 014 |
| 044 | Day-end/shift and sales summary reports | §7, POS-3 | 022, 036, 041 |
| 045 | Receivables and payables aging | PAR-6, §7 | 022 |
| 046 | Best sellers and product margin | §7 | 029 |
| 047 | Excel export for all reports | RPT-2 | 042–046 |
| **10** | **Admin and hardening** | | |
| 048 | Backups: scheduled, on demand, retention | ADM-1, ADM-2, ADM-4 | 006, 007 |
| 049 | Restore with safety backup and maintenance mode | ADM-3, §8 Backup | 048 |
| 050 | Dashboard | ADM-2, §7 | 039, 043, 044, 048 |
| 051 | Security hardening and Windows service deployment | §8 Security, Deployment | 050 |
| 052 | Performance pass at target scale | §8 Performance | 051 |

**52 tickets in 11 phases.**

## Milestones you can try out

- After **008**: sign in, manage users and roles, see the audit log.
- After **019**: a working catalog and stock, with weighted average cost you can verify on the stock card.
- After **030**: full back-office buying and selling with credit.
- After **036**: a working online till with receipts.
- After **040**: tills survive a network outage.
- After **052**: v1 complete.
