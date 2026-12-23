---
id: 51
title: Security hardening and Windows service deployment
phase: 10
status: todo
attempts: 0
depends_on: [50]
---
## Goal
Close the security gaps before v1 ships, and make Tradivo installable and runnable as a Windows
service on the shop's server PC.

## PRD references
§8 Security, §8 Deployment, IDN-1, IDN-3, POS-1, CLAUDE.md security standards

## Acceptance criteria
- [ ] HTTPS only on the LAN with HSTS. `docs/deployment.md` explains creating and trusting a local certificate on the server and tills.
- [ ] Security headers: a Blazor-compatible CSP, `X-Content-Type-Options: nosniff`, `frame-ancestors 'none'`, `Referrer-Policy: same-origin`.
- [ ] Rate limiting (ASP.NET Core rate limiter): sign-in, PIN sign-in and device pairing are limited to 10 requests/min per IP, otherwise 429. (IDN-1, POS-1)
- [ ] An **endpoint sweep test** enumerates every endpoint and routable Blazor page. It fails if any lacks a
      permission policy (only sign-in, pairing and health are allowed anonymous). (IDN-3)
- [ ] Antiforgery is enforced on all form posts. Data protection keys persist to a configured folder, so sign-ins survive restarts.
- [ ] No connection strings or secrets in committed config. `dotnet list package --vulnerable --include-transitive` reports none.
- [ ] Logs roll daily with 30-day retention. A redaction test proves passwords, PINs, tokens and connection strings never reach logs.
- [ ] The app runs as a Windows service (`UseWindowsService`). PowerShell install/uninstall scripts exist.
- [ ] `docs/deployment.md` covers:
  - installing PostgreSQL 17
  - a least-privilege app DB user (not superuser) and a separate migration user
  - the backup folder
  - the firewall rule
  - installing the till PWA
  - upgrading the app

## Required tests
- Integration: the endpoint sweep; 11 sign-in requests in a minute → the 11th returns 429; the security headers are present on a page response.
- Integration: a form post without the antiforgery token is rejected.
- Unit/integration: log redaction over the sign-in, PIN, pairing and backup code paths.
- Manual check recorded in the report: the service installs, starts, survives reboot, and uninstalls on a Windows machine (state "not verified" if not done).

## Out of scope
Performance (052), new features.

## Attempt log
