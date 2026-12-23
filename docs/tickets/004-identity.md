---
id: 4
title: "Identity: users, sign-in, lockout, password policy"
phase: 1
status: todo
attempts: 0
depends_on: [3]
---
## Goal
Users can sign in to the back office securely with ASP.NET Core Identity, and the first Admin can be
created safely on a fresh installation.

## PRD references
IDN-1, IDN-2; `CLAUDE.md` Security standards.

## Acceptance criteria
- [ ] `AppUser : IdentityUser<Guid>` with `DisplayName`, `IsActive`, `MustChangePassword`. Identity EF stores live in `Tradivo.Data`, added by a migration.
- [ ] Cookie authentication for the Blazor Server back office. The sign-in page is a static SSR form with antiforgery. HttpOnly, Secure, SameSite=Lax cookie with a sliding 8 h expiry.
- [ ] IDN-1: 5 consecutive failed attempts lock the account for 15 minutes, and the lockout applies to new users too. A locked account shows a generic message that doesn't reveal whether the username exists.
- [ ] IDN-2: password minimum length 10; no other composition rules. A user can change their own password (current password required). An Admin can force a reset that sets a temporary password and `MustChangePassword`. Users flagged `MustChangePassword` are redirected to change it before anything else.
- [ ] Deactivated users (`IsActive = false`) cannot sign in, and their existing sessions are rejected within 1 minute (security stamp validation interval).
- [ ] First run: while **zero** users exist, `/setup` creates the first Admin user, and only for requests from localhost. Once any user exists, `/setup` returns 404.
- [ ] Sign-out works and invalidates the cookie.
- [ ] Login is rate-limited (ASP.NET Core rate limiter): at most 10 attempts per minute per IP, beyond which the response is 429.
- [ ] No password, hash or security stamp appears in logs. A test captures the log sink during sign-in.

## Required tests
- Integration (Web.Tests, Testcontainers): sign-in success; wrong password; 5 failures → locked → correct password still rejected; lockout ends after 15 minutes with a fake time provider.
- Integration: deactivated user is rejected; `MustChangePassword` redirect; setup page 404 once a user exists; setup rejected from a non-local address.
- Integration: rate limit returns 429 on the 11th attempt within a minute.
- Unit: password validator accepts 10 chars and rejects 9.

## Out of scope
Roles and permission policies (005), audit of sign-ins (006), cashier POS PIN (032), user management UI (005).

## Attempt log
