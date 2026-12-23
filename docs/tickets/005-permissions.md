---
id: 5
title: "Permissions: policies, fixed roles, user management UI"
phase: 1
status: todo
attempts: 0
depends_on: [4]
---
## Goal
Authorize every page and endpoint by permission, deny by default, with the five fixed roles mapped
exactly to the PRD permission matrix, and let an Admin manage users.

## PRD references
IDN-3, §4 Users, roles and permissions; `CLAUDE.md` Security standards.

## Acceptance criteria
- [ ] `Permissions` static class (Application) lists every permission name in §4 as constants. No permission string is written anywhere else.
- [ ] Roles `Admin`, `Manager`, `Cashier`, `Storekeeper`, `Accountant` are seeded idempotently. The role→permission map is defined once in code and matches §4 exactly, including the Storekeeper rule of `Reports.Stock` but not `Reports.Sales`.
- [ ] A permission authorization handler resolves `[Authorize(Policy = Permissions.X)]` for every constant (dynamic policy provider). Users get the union of their roles' permissions.
- [ ] Fallback policy: authenticated user required. Only `/health`, sign-in, `/setup` and static assets are `AllowAnonymous`.
- [ ] A reflection test enumerates every routable Razor component (`@page`) and every mapped endpoint. Each must declare a permission policy or an explicit allow-list entry, so a new page without a policy fails the build's tests.
- [ ] User management (requires `Users.Manage`): list with search and active filter, create user (username, display name, roles, temporary password), edit roles, deactivate/reactivate, force password reset.
- [ ] Safety rules: an Admin can't remove their own Admin role or deactivate themselves; the last active Admin can't be deactivated or demoted.
- [ ] Role changes take effect within 1 minute for signed-in users (security stamp refresh).
- [ ] Code checks permissions, never role names. A test fails on `IsInRole(` or `Roles =` usage outside the seeding code.

## Required tests
- Unit (Application.Tests): data-driven test asserting the role→permission map equals the §4 matrix, cell by cell.
- Integration (Web.Tests): a Cashier gets 403 on the user management page; an Admin gets 200. An anonymous user is redirected to sign-in.
- Integration: last-Admin protection; self-demotion rejected.
- Unit: the reflection test for policies on every page and endpoint.

## Out of scope
Audit of user changes (006), discount limits (007), till device authorization (031).

## Attempt log
