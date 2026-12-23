---
id: 32
title: "POS app shell: PWA, cashier PIN sign-in, shifts"
phase: 7
status: todo
attempts: 0
depends_on: [4, 31]
---
## Goal
Create the real till app in `src/Tradivo.Pos` as an installable Blazor WebAssembly PWA. A paired
till lets a cashier sign in with username + PIN, open a shift with a float, and close it with a cash count.

## PRD references
IDN-4, POS-1, POS-2 (online), POS-3, §8 Usability and Security, AUD-1.

## Acceptance criteria
- [ ] `src/Tradivo.Pos` is a Blazor WASM PWA with a web app manifest (name, icons, `display: standalone`) and a service worker that caches the app shell. Reloading the app with the network off still opens the shell.
- [ ] First run shows a pairing screen (031). The device token is stored in IndexedDB and sent on every API call.
- [ ] Back office: Admin or the user sets a 4–6 digit POS PIN for users with `Pos.Sell`. The PIN is stored only as a slow salted hash, PBKDF2 or Identity's hasher (IDN-4).
- [ ] `POST /api/pos/v1/sessions` with device token + username + PIN returns a short-lived cashier session token (12 h max) bound to that device. Five wrong PINs lock the user's POS sign-in for 15 minutes.
- [ ] All POS endpoints except pairing require both a valid device token and a valid cashier session, plus `Pos.Sell`. A missing session gets 401, and a user without `Pos.Sell` gets 403.
- [ ] Shifts (POS-3), all audited:
  - Open: opening float ≥ 0.00. One open shift per till at a time.
  - Close: enter counted cash. Expected = opening float plus the cash movements later tickets add (034, 036, 041). Variance = counted − expected.
  - The shift is read-only once closed.
- [ ] Shift example: float 5,000.00 with no sales, counted 4,990.00 → expected 5,000.00, variance −10.00.
- [ ] The UI works keyboard-only (Tab/Enter, F-keys documented on screen) and fits 1366×768 (§8).

## Required tests
- Unit: PIN format validation; shift expected/variance calculation.
- Integration (PostgreSQL + WebApplicationFactory): sign-in with correct/incorrect PIN; lockout after 5; session from device A rejected on device B; second open shift on the same till rejected; closed shift can't be modified; 403 for a Storekeeper.
- bUnit: pairing screen and shift open/close components.

## Out of scope
- Catalog cache and cart: 033. Sales: 034. Offline sign-in with cached PIN hashes: 037. Opening/closing shifts while offline: 038.

## Attempt log
