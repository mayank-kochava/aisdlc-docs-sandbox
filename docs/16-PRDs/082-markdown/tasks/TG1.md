# TG1: Run tests & validate build

## In short

Run the full build and tests for Kochava/watson with every task above merged.

🟢 Clear

## Overview

| Field | Value |
|---|---|
| Task ID | TG1 |
| Repo | Kochava/watson |
| Phase | Phase 2 |
| User Story | N/A |
| Parallel | No |
| Status | New |
| Owner | Test/Change Agent |

## Context

Run the full build and tests for Kochava/watson with every task above merged. Do not edit source.

This task is part of PRD 082 slice: tag copied engagements in watson (dry run).

## Repository: Kochava/watson
**Technology**: Go

#### T201 — Tag copies with the `Matched To` attribution type from the copy marker
Implement `Matched To` attribution-type tagging (`cross_device_click` / `cross_device_impression`) from the copy marker, following the existing `san_click`/`san_impression` pattern. `cmd/watson/kochava/clickaccess/clusteraccess/original_request_augmenter.go` already loads `original_request` onto every claim, so the marker is available there. Do **not** add origin-aware tracker resolution or `(originatingAppID, id)` dedup. The marker is the query parameter `ko_xplat_origin_app`, valued with the originating app GUID. Acceptance: a claim whose original request carries the marker is tagged with the cross-device attribution type, a claim without it is unchanged, the change has a unit test next to the code it touches, and the repo's existing tests that already run for that package still pass.


## Implementation Guide

1. Implement: Run tests & validate build
2. Add or update the tests listed under Files to Modify
3. Run `go test ./...`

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
- T201 - Tag copies with the Matched To attribution type from the copy marker

**Blocks:**
- none

## Testing Notes

```bash
go test ./...
```

## Reviewer Notes

Add suggestions here or as Asana comments; tell the agent in the Slack thread and it will apply them.

Coding agent: one PR per repo — include all `Kochava/watson` tasks in one PR on branch `impl/prd082-backend`.

---

**Parent Task:** PRD 082 slice: tag copied engagements in watson (dry run) — Kochava/watson (2 tasks · 1 PR)
**PRD:** local/082-markdown