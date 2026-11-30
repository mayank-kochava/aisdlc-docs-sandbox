# TG3: Run tests & validate build

## In short

Run the full build and tests for Kochava/inboard-injector with every task above merged.

🟢 Clear

## Overview

| Field | Value |
|---|---|
| Task ID | TG3 |
| Repo | Kochava/inboard-injector |
| Phase | Phase 6 |
| User Story | N/A |
| Parallel | No |
| Status | New |
| Owner | Test/Change Agent |

## Context

Run the full build and tests for Kochava/inboard-injector with every task above merged. Do not edit source.

This task is part of Smartlinks Cross Platform Attribution.

## Implementation Guide

1. Implement: Run tests & validate build
2. Add or update the tests listed under Files to Modify
3. Run `go test -tags=unit ./...`

## Files to Modify

| File | Create/Modify/Test | Note |
|---|---|---|
| (none captured, check the plan) | - | - |

## Acceptance Criteria

- Build and existing tests still pass.
- Existing tests pass
- New functionality has test coverage
- Code follows repository conventions (see CLAUDE.md)

## Dependencies

**Blocked by:**
- T101 - Confirm with the inboard-injector owners that the fan-out consumer is a new mode or a second subscription in this repo…
- T102 - Confirm a new subscription on links-inboarder's outbound Pub/Sub topic (the same OutboundTraffic messages…
- T108 - Verify lookback-window retention instead of building it
- T110 - Unit tests for idempotent redelivery using fixture Pub/Sub messages with a duplicate (ko_click_id, received)…
- T112 - Integration test simulating partial delivery failure (one of N receiving apps unreachable, and separately one…
- T112a - Regression test (added 2026-09-16, see design-review.md §4): toggle-Off latency specifically for SmartLinks with large…
- T115 - Replaces T303
- T114 - Load-test the fan-out consumer against representative click/impression volume once D-2's SLA number is set, and…

**Blocks:**
- none

## Testing Notes

```bash
go test -tags=unit ./...
```

## Reviewer Notes

Add suggestions here or as Asana comments; tell the agent in the Slack thread and it will apply them.

Coding agent: one PR per repo — include all `Kochava/inboard-injector` tasks in one PR on branch `impl/prd082-backend`.

---

**Parent Task:** Smartlinks Cross Platform Attribution — Kochava/inboard-injector (15 tasks · 1 PR)
**PRD:** docs/16-PRDs/082-smartlinks-cross-platform-attribution