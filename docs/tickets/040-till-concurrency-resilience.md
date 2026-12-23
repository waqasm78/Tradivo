---
id: 40
title: Concurrency and resilience tests for tills
phase: 8
status: todo
attempts: 0
depends_on: [38]
---
## Goal
Prove, with automated tests, that concurrent tills and crashes can never create negative stock,
duplicate bills or lost sales. Fix any defect the tests expose.

## PRD references
§8 Concurrency, §8 Reliability, INV-4, POS-7, POS-10, DOC-2

## Acceptance criteria
- [ ] Two tills sell the last unit at the same moment (online): exactly one `PosSale` posts, the other
      is rejected with an insufficient-stock message, and the balance is 0, never −1.
- [ ] The same race with both tills offline then syncing together: one posts, the other becomes a `SyncException`.
- [ ] 5 tills × 50 concurrent sales of 1 unit on a product with stock 100 (250 attempts): exactly
      100 post, the sum of movements = −100, the balance is 0, the average cost is unchanged, and no request fails with an unhandled deadlock.
- [ ] The same GUID sent concurrently from two requests (double click, retry) posts once. Both responses are identical.
- [ ] Server commits but the till never receives the ack (connection cut): the replay returns the original result with no duplicate.
- [ ] A server failure mid-posting (exception after movements, before commit) leaves nothing written. The retry posts once. (DOC-2)
- [ ] An in-progress cart survives a till page reload (autosaved to IndexedDB). Completed queued sales survive a browser kill.
- [ ] Every defect found is fixed in this ticket with its test kept in the suite.
- [ ] Browser tests are tagged `Category=Browser`, and the run command is documented in the test project README.

## Required tests
- Integration (PostgreSQL, Testcontainers, real HTTP via `WebApplicationFactory`, parallel `Task`s) for each concurrency case above.
- Integration with a fault-injecting decorator around the posting transaction for the mid-posting failure.
- Browser (Playwright): cart reload recovery; kill the browser process with 2 queued bills → restart → both upload once.

## Out of scope
Performance targets (052), SyncException UI (039).

## Attempt log
