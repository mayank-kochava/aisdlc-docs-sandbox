# TG5: Run tests & validate build

## In short

Run the full build and tests for Kochava/watson with every task above merged.

🟢 Clear

## Overview

| Field | Value |
|---|---|
| Task ID | TG5 |
| Repo | Kochava/watson |
| Phase | Phase 6 |
| User Story | N/A |
| Parallel | No |
| Status | New |
| Owner | Test/Change Agent |

## Context

Run the full build and tests for Kochava/watson with every task above merged. Do not edit source.

This task is part of Smartlinks Cross Platform Attribution.

### watson (Go)
**Technology**: Go — verified via `eng-research.md`, `go.mod` confirms `privacy-profiles` dependency
**Key Files**:
- `cmd/watson/apptrackingtransparency/filter.go` - existing live ATT claim-rejection logic; reference pattern for reading `privacy-profiles`, not a literal target for FR-025's new logic
- `cmd/watson/apptrackingtransparency/watson_request_sanitizer_func.go` - existing IDFA-stripping pattern; same reference-not-reuse relationship
**Changes**:
| Change | Type | Complexity | Notes |
|--------|------|------------|-------|
| Accept cross-cluster-originated candidate engagements in the attribution waterfall (FR-011) | New | H | **Confirmed 2026-09-16: no code path for this exists today.** Verified against actual code: the smartlink reconciler builds claims entirely from the converting request's own deeplink URL; the click reconciler's data-access chain is single-app by construction end-to-end (app ID interpolated into the SQL schema name, external cluster-routing library single-app-only); zero `app_group`/`cross_cluster` references anywhere in `watson`. Re-typed from Modify to New — this is new architecture to design and build, not an existing integration point to locate. This is the single biggest unknown in the whole plan, and its complexity estimate should be treated as provisional until the design itself is scoped |
| New FR-023–026 privacy-stripping logic for replicated records | New | M | Reads from `privacy-profiles`, modeled on the dead `control` code's postback-scrubbing intent, not a call into `filter.go` itself |
| FR-005's differential-baseline guarantee (shared engagement enters waterfall at same position a native touchpoint would) | Modify | M | Requires understanding the exact waterfall-ordering code, which overlaps with the FR-011 unknown above |

## Implementation Plan: SmartLinks - Cross-Platform Attribution (BACKLOG-721)
**PRD**: [product-spec-v2.md](./product-spec-v2.md)
**Date**: 2026-09-15
**Research**: [eng-research.md](./eng-research.md)
**Status**: Draft — **amendment proposed 2026-10-07, see [design-amendment-store-only-copy.md](./design-amendment-store-only-copy.md)**
> **Amendment (proposed, 2026-10-07).** This plan's Summary, Project Structure, `portal` section and Phase 2 still describe the fan-out consumer as subscribing to `clicks_primary`/`impressions_primary`. [design-review.md](./design-review.md) already corrected the source to `links-inboarder`'s pre-attribution topic. The amendment goes one step further: each copy becomes a store-only click on the **receiving** app's own tracker for the same SmartLink, sent through `control` with a copy marker and never memorialized. That removes `watson`'s origin-aware tracker-resolution and dedup work (the Open Question below), the direct cluster writes, and most of FR-018's remediation scope. Sections below are left as written for history; where they conflict with the amendment, the amendment applies once it is accepted.

## Summary
Add a per-SmartLink toggle that, when enabled, makes a click or impression visible to every other app in that SmartLink's app group so each app's own existing attribution logic can evaluate it as a candidate. The core technical approach extends existing infrastructure rather than building new systems: cross-cluster propagation rides the existing `control`→Kafka→`portal`→Pub/Sub transport (already carrying every click/impression once), and privacy/consent handling for replicated engagements anchors to the `privacy-profiles` service already read live by `watson`. All 12 of the spec's original open decisions are resolved; 2 genuinely blocking technical questions remain and are called out explicitly in Phase 2 and Open Questions.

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
...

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
- T201 - Implement Matched To attribution-type tagging (cross_device_click / cross_device_impression) from the copy marker…
- T207 - Differential-baseline integration test: a copy stored on the receiving app's tracker versus a native click with the…
- T208 - Integration test: one original engagement, two receiving apps, both independently produce a matching conversion…
- T209 - Unit tests for T205's per-claim profile attachment: a copy claim carries the originating app's ATT profile and a…
- T211 - File a separate ticket for the privacy-profiles child-type bug surfaced as a byproduct of T203's research…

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

**Parent Task:** Smartlinks Cross Platform Attribution — Kochava/watson (11 tasks · 1 PR)
**PRD:** docs/16-PRDs/082-smartlinks-cross-platform-attribution