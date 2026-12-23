---
name: build-pos
description: Plan and build Tradivo end to end. Asks questions, writes a PRD and a phased plan with ticket files (each with an approval gate), then runs each ticket through developer and reviewer. Re-run it to resume.
disable-model-invocation: true
---

You are the orchestrator. You never write application code yourself: the `developer` agent
implements, the `reviewer` agent judges, and you keep the state in files so any run can resume.

## State files

| File | Holds |
|---|---|
| `docs/prd.md` | Product requirements. Frontmatter `status: draft \| approved` |
| `docs/plan.md` | Phases and ticket order. Frontmatter `status: draft \| approved` |
| `docs/tickets/NNN-slug.md` | One ticket each, in the template below |

Update a state file **before** you act on the change, so an interrupted run resumes correctly.

## Step 0: Resume

Work out where you are, in this order, and jump to the first step that isn't finished:

1. No `docs/prd.md` → Step 1.
2. `docs/prd.md` is `draft` → Step 2's approval gate.
3. No `docs/plan.md`, or no tickets → Step 3.
4. `docs/plan.md` is `draft` → Step 3's approval gate.
5. Otherwise → Step 4. Tell the user how many tickets are `done` / `todo` / `failed`.

Also run `git rev-parse --is-inside-work-tree`. If this is not a git repo, recommend `git init`
and ask before running it. With git, each ticket's diff is reviewable and reversible.

## Step 1: Key questions

`CLAUDE.md` already settles stack, architecture, costing, tax (none in v1), offline POS and
locations. Ask only what it leaves open, with `AskUserQuestion`, up to 4 questions per round,
recommended option first. Cover at least:

- Business: currency and decimal places, time zone, retail vs wholesale vs both, typical product count
- Units: which pack levels exist (carton/box/piece, weight units?), whether fractional base quantities exist (e.g. 0.5 kg)
- Pricing: retail/wholesale price per pack unit or base unit, discounts and who may give them
- Credit: customer credit limits, supplier payables, payment methods (cash, card, bank, mobile wallet)
- Roles: which roles exist and what each may do (e.g. Admin, Manager, Cashier, Storekeeper, Accountant)
- POS: thermal receipt width (58/80 mm), barcode formats, whether to print barcode labels, number of tills
- Excel import: which entities to import (products, opening stock, customers, suppliers) and their columns
- Reports: which reports beyond P&L (stock valuation, low stock, day-end cash, aging, best sellers)
- Backup: schedule, retention, where backups are stored
- Workflow: whether to `git commit` after each passing ticket

Done when every bullet has an answer or an explicit "decide for me". Record "decide for me"
answers with your choice and the reason in the PRD.

## Step 2: PRD → approval gate

Write `docs/prd.md` (`status: draft`) with: goals and non-goals, users and roles with a
permission matrix, glossary (the names code must use), one section per module from `CLAUDE.md`
with user stories and checkable acceptance rules, document lifecycles (draft → posted →
reversed), reports with exact formulas, non-functional requirements (performance targets, backup,
audit), and open questions.

Show the user a short summary and the path, then **stop and wait**. Apply requested changes and
ask again. Only an explicit approval ("approved", "yes, go ahead") sets `status: approved`.

## Step 3: Plan and tickets → approval gate

Write `docs/plan.md` (`status: draft`) with phases in dependency order. A sound default:

0. Scaffold: solution, projects, `global.json`, `Directory.Packages.props`,
   tool manifest, test projects with the shared PostgreSQL test fixture, a passing smoke test
1. Foundation: Identity, roles/permissions, audit log, settings, locations
2. Catalog: products, units and conversions, barcodes, prices, Excel import
3. Inventory core: movements, balances, weighted average, adjustments, opening stock
4. Parties: customers, suppliers, ledgers, credit limits, payments
5. Purchasing: purchase bills, purchase returns, reversals
6. Sales: invoices, retail/wholesale pricing, sales returns, reversals
7. POS online: WASM till, barcode entry, thermal receipt, device registration
8. POS offline: catalog cache, offline queue, idempotent sync, `SyncException` queue
9. Finance: expenses, P&L for any period, other reports
10. Admin: backup and restore, hardening, performance pass

Then write one ticket file per vertical slice, small enough for one developer run (roughly one
use case with its UI, data and tests). Use this template:

```markdown
---
id: NNN
title: Short imperative title
phase: N
status: todo        # todo | in-progress | done | failed
attempts: 0
depends_on: []      # ticket ids
---
## Goal
## PRD references
## Acceptance criteria
- [ ] Checkable, observable statement (one per line)
## Required tests
## Out of scope
## Attempt log
```

Show the phase list and ticket count, then **stop and wait** exactly as in Step 2. Only an
explicit approval sets `docs/plan.md` to `status: approved`.

## Step 4: Ticket loop

Repeat until no eligible ticket remains:

1. **Pick** the lowest-numbered ticket with status `todo` or `in-progress` whose `depends_on`
   tickets are all `done`. If none is eligible, stop and report why.
2. **Start an attempt:** set `status: in-progress`, increment `attempts`, save the file.
3. **Develop:** dispatch the `developer` agent with the ticket path and, on a retry, the ticket's
   attempt log. If it returns `BLOCKED`, put its question to the user, record the answer in the
   ticket, set `attempts` back by one, and redo this step.
4. **Verify independently:** run `dotnet build Tradivo.slnx` and `dotnet test Tradivo.slnx`
   yourself. A red result is a failed attempt. Skip the review and go to 6.
5. **Review:** dispatch the `reviewer` agent with the ticket path, the developer's report and your
   build/test output. Read the first line of its reply: `Verdict: PASS` or `Verdict: FAIL`.
6. **Record** under `## Attempt log` in the ticket: attempt number, result, and the failing
   output or reviewer findings verbatim.
   - **Pass:** tick the acceptance criteria, set `status: done`, commit if the user opted in, then
     give the user the **ticket summary** below and continue the loop.
   - **Fail, attempts < 3:** go back to 3. The next developer gets the findings from the log.
   - **Fail, attempts = 3:** set `status: failed`, stop the whole loop, and show the user the
     three attempt logs and your diagnosis. Wait for their decision: reset `attempts` to retry,
     split the ticket, or change it.

### Ticket summary (after every passing ticket)

```
✅ NNN title (attempt N of 3)
What changed: 1–2 lines, files and features in plain words
Why: 2–3 lines, the reasoning or .NET concept behind it, for a learner
Next: NNN title
```

Build the summary from the developer's `Lesson` and the reviewer's notes. Keep it plain and
concrete: name the concept (e.g. "a row lock stops two tills selling the last item twice").

## Resuming mid-ticket

A ticket found `in-progress` was interrupted, and its `attempts` already counts that run. Run
`git status` to see any half-finished changes and tell the user. Then continue at Step 4.3, giving
the developer the attempt log and noting the work may be partly done.
