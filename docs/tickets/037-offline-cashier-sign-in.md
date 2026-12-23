---
id: 37
title: Offline cashier sign-in with cached PIN hashes
phase: 8
status: todo
attempts: 0
depends_on: [32, 33]
---
## Goal
A cashier can sign in on a paired till while the server is unreachable, using a POS PIN checked
against hashes cached at the last sync, without weakening online security.

## PRD references
POS-2 (offline), IDN-1, IDN-4, POS-9, AUD-1

## Acceptance criteria
- [ ] The till delta-sync payload (033) includes, for each active user with `Pos.Sell`: user id,
      username, display name, discount limit %, and the PIN hash (salted, slow KDF such as
      PBKDF2-SHA256, ≥ 100,000 iterations). It never includes a plaintext PIN or the account password hash. (IDN-4)
- [ ] Deactivated, locked or `Pos.Sell`-revoked users, and users whose PIN changed, are removed or updated in the cache on the next sync.
- [ ] When the server is unreachable, username + PIN is verified on the till against the cache.
      On success the session is marked `Offline` and the till header shows it. (POS-2)
- [ ] When the server is reachable, sign-in always goes to the server; the cache is only a fallback.
- [ ] 5 failed offline PIN attempts lock that cashier on that device for 15 minutes. (IDN-1)
- [ ] Offline sign-in attempts (success and failure) are stored locally and uploaded as `AuditEntry`s on reconnect. (AUD-1)
- [ ] An offline session cannot approve discounts above the cashier's own limit or use credit. (POS-9)
- [ ] When the server revokes a device, the till clears its cached cashier data the next time it reaches the server.
- [ ] The KDF used verifies correctly in Blazor WASM; if .NET WASM lacks it, Web Crypto via JS interop is used, and the developer report says which.

## Required tests
- Unit: PIN verifier accepts the correct PIN and rejects a wrong one; lockout after 5 failures and unlock after 15 minutes (fake clock).
- Integration (PostgreSQL, Testcontainers): the sync payload has no plaintext PIN or password hash; inactive, locked and non-`Pos.Sell` users are excluded; a PIN change appears in the next delta.
- Browser (Playwright): go offline → sign in with the correct PIN succeeds and the wrong one fails; go online → the queued audit entries appear on the server.
- Integration: a revoked device's sync request gets 401/403, and the till clears the cache.

## Out of scope
Offline sale queue and upload (038), SyncException handling (039), online PIN management UI (032).

## Attempt log
