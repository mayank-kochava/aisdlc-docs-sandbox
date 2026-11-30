# TG4: Run tests & validate build

## In short

Run the full build and tests for Kochava/links-api with every task above merged.

🟢 Clear

## Overview

| Field | Value |
|---|---|
| Task ID | TG4 |
| Repo | Kochava/links-api |
| Phase | Phase 10 |
| User Story | N/A |
| Parallel | No |
| Status | New |
| Owner | Test/Change Agent |

## Context

Run the full build and tests for Kochava/links-api with every task above merged. Do not edit source.

This task is part of Smartlinks Cross Platform Attribution.

### links-api (Go)
**Technology**: Go, MySQL — verified via `eng-research.md`
**Key Files**:
- `pkg/smartlinks/sql_smartlink.go` - existing SmartLink read path; needs to also fetch `CrossPlatformAttributionSetting`
- `cmd/links-api/config.go` - existing DB connection config, no changes needed (same instance)
**Changes**:
| Change | Type | Complexity | Notes |
|--------|------|------------|-------|
| Add `cross_platform_attribution_settings` table + migration | New | L | Straightforward schema addition, see `data-model.md` |
| Add `toggle_audit_log` table + migration | New | L | Straightforward schema addition |
| Add GET/PUT handlers for the toggle endpoint | New | M | Standard CRUD-shaped handler; BR-004 validation (can't enable without valid app-group) adds one conditional |
| Add GET handler for audit log listing | New | L | Read-only, paginated, standard pattern |
| Extend SmartLink read path to include `app_group_valid` classification (FR-014) | Modify | M | The audit-classification logic itself (is this SmartLink's app-group valid) needs to be computed — likely a join against `kochava_accounts.app_groups`, mirroring the orphaned-FK query already used for the one-time audit |

## Technical Context
**Language/Version**: Go (primary — `watson`, `portal`, `links-api`), PHP (`control`, legacy)
**Primary Dependencies**: `github.com/Kochava/privacy-profiles v1.1.1` (confirmed direct dependency of `watson`), `github.com/Kochava/kog-legacy/appcluster` (cluster routing, proven in `links-api`), existing Kafka/Pub/Sub client libraries already in `control`/`portal`
**Storage**: MySQL (`kochava_links`, `kochava_accounts` — same instance `links-api` already connects to), no new storage technology
**Testing**: `testify` (unit), `testcontainers-go` + `github.com/Kochava/testcontainers-go/integrationstestsuite` (integration) — `watson`'s existing, approved stack
**Target Platform**: Existing K4A production infrastructure (`control`, `watson`, `portal`, `links-api` deployments) — no new deployment target
**Performance Goals**: Toggle-Off path within 1–2% of pre-feature baseline (p50/p95/p99); toggle-On path within a seconds-scale SLA (exact figure: Open Question, see below)
**Constraints**: No new identity-resolution/device-graph infrastructure (explicitly out of scope, Section 6); must not assume all apps in a group share a database cluster (Cross-Cluster Support NFR); billing-volume counting must hold across every system in the FR-018 inventory

### Go Style Guide
- [x] Follows `/kochava:go-style-guide` patterns — new code should live in `watson`/`portal`/`links-api` following each repo's existing package structure, not a new repo
- [x] Error handling consistent with standards — the `ErrorResponse`/`Error` schema in `contracts/api.yaml` follows the existing Kochava API response format (`{"data": ..., "error": ...}`)
- [x] Package structure follows conventions — no new top-level packages proposed; extensions to `apptrackingtransparency`, `reconciler`, and equivalent existing packages

### Testing Standards
- [x] Test strategy covers unit/integration needs — see Phase-by-phase breakdown below and `eng-research.md`'s Testing Strategy section
- [x] Uses approved frameworks (testify, testcontainers) — confirmed as `watson`'s existing stack (`go.mod:58-60`)
- [ ] Coverage targets defined — not yet set; recommend matching whatever coverage threshold `watson`/`control`/`links-api` already enforce in CI, not inventing a new target for this feature

### Documentation
- [ ] CLAUDE.md updates planned (if needed) — recommend a brief addition to `control`/`watson`/`links-api`'s CLAUDE.md files noting the new cross-platform fan-out consumer and toggle write path, once Phase 2/3 lands
- [x] API documentation planned for new endpoints — `contracts/api.yaml`, validated against OpenAPI 3.0.3
**Standards Status**: PASS WITH NOTES (coverage targets and CLAUDE.md updates are real but non-blocking follow-ups, not standards violations)

### Confirmed Assumptions
| Spec Statement | Verified By | Notes |
...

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
- T001 - Confirm migration tooling/conventions used for existing kochava_links schema changes (check docker/mysql/ numbering…
- T002 - Confirm links-api's existing DB connection config (cmd/links-api/config.go) needs no changes — same instance, same…
- T006 - Implement the app-group-validity classification query in links-api/pkg/smartlinks/sql_smartlink.go, reusing the…
- T012 - Add PUT /smartlinks/{smartlink_id}/cross-platform-attribution handler, matching contracts/api.yaml's…
- T013 - Add GET /smartlinks/{smartlink_id}/cross-platform-attribution/audit-log handler, matching contracts/api.yaml's…
- T014 - Unit tests for the write-path service covering: successful enable/disable, BR-004 rejection, concurrent-conflict 409
- T016 - Integration test covering the full toggle lifecycle: view (Off) → enable → view (On) → disable → view (Off), asserting…
- T017 - Update links-api's CLAUDE.md noting the new toggle endpoints and tables
- T019 - Run the toggle-Off 1–2% latency/outcome-parity regression replay (per eng-research.md's Testing Strategy — confirm…
- T421 - Fail closed at configuration time: refuse to enable the cross-platform toggle on a SmartLink any of whose trackers has…

**Blocks:**
- none

## Testing Notes

```bash
go test -tags=unit ./...
```

## Reviewer Notes

Add suggestions here or as Asana comments; tell the agent in the Slack thread and it will apply them.

Coding agent: one PR per repo — include all `Kochava/links-api` tasks in one PR on branch `impl/prd082-backend`.

---

**Parent Task:** Smartlinks Cross Platform Attribution — Kochava/links-api (21 tasks · 1 PR)
**PRD:** docs/16-PRDs/082-smartlinks-cross-platform-attribution