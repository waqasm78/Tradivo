---
id: 31
title: Tills and device pairing
phase: 7
status: todo
attempts: 0
depends_on: [6, 7]
---
## Goal
Let Admin register tills and pair each to one browser installation with a one-time code. The
device gets a revocable token that every POS API call must present.

## PRD references
POS-1, §4 (`Devices.Manage`), §8 Security, AUD-1.

## Acceptance criteria
- [ ] Admin (`Devices.Manage`) creates a `Till` with a unique code `T01`…`T99`, a name and its location. A maximum of 5 active tills is a setting (§2).
- [ ] "Pair device" generates an 8-character one-time pairing code (unambiguous alphabet). It expires after 15 minutes and can be used once.
- [ ] `POST /api/pos/v1/devices/pair` with a valid code returns a device token (≥ 256 bits random). Only a hash of the token is stored. Pairing a till that already has a device replaces and revokes the old device.
- [ ] Expired, used or unknown codes return 400 with a generic message. Pairing attempts are rate-limited (10/min per IP).
- [ ] A device authentication handler accepts the token on `/api/pos/**`. Unknown or revoked tokens get 401 on every POS endpoint (POS-1).
- [ ] Admin can revoke a device. Its next request gets 401.
- [ ] The device list shows till, paired time and last seen time.
- [ ] Pairing, replacement and revocation write `AuditEntry`s (AUD-1). Tokens and codes never appear in logs.

## Required tests
- Unit: pairing code generation/expiry/single-use; token hash comparison in constant time.
- Integration (PostgreSQL + WebApplicationFactory): pair → call a protected test endpoint (200); revoke → 401; expired code → 400; reuse code → 400; re-pair revokes the old token; 403 for a Manager on till admin pages; rate limit returns 429.

## Out of scope
- Cashier sign-in on the till and shifts: 032. The POS app itself: 032.

## Attempt log
