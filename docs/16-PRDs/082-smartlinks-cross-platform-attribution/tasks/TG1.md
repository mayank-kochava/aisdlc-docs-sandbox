# TG1: Run tests & validate build

## In short

Run the full build and tests for Kochava/control with every task above merged.

🟢 Clear

## Overview

| Field | Value |
|---|---|
| Task ID | TG1 |
| Repo | Kochava/control |
| Phase | Phase 9 |
| User Story | N/A |
| Parallel | No |
| Status | New |
| Owner | Test/Change Agent |

## Context

Run the full build and tests for Kochava/control with every task above merged. Do not edit source.

This task is part of Smartlinks Cross Platform Attribution.

### control (PHP)
**Technology**: PHP — verified via `eng-research.md`
**Key Files**:
- `source/var/www/api-includes/model/KochavaApp.php:604-607` - existing `bool_child_directed_app()`, the confirmed hook for FR-023/FR-024
- `source/var/www/lib/KochavaControl/Request.php:97,431` - existing per-request hydration of the Child-Directed flag
**Changes**:
| Change | Type | Complexity | Notes |
|--------|------|------------|-------|
| FR-023: block replication entirely for Child-Directed-app-originated engagements | New | L | Clean hook already exists; this is a straightforward conditional at whatever point replication is triggered |
| FR-024: no new behavior for Child-Directed apps as receivers | N/A | — | Explicitly "no new behavior" per the spec — existing restrictions already apply |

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

### Testing Standards
- [x] Test strategy covers unit/integration needs — see Phase-by-phase breakdown below and `eng-research.md`'s Testing Strategy section
- [x] Uses approved frameworks (testify, testcontainers) — confirmed as `watson`'s existing stack (`go.mod:58-60`)
- [ ] Coverage targets defined — not yet set; recommend matching whatever coverage threshold `watson`/`control`/`links-api` already enforce in CI, not inventing a new target for this feature

### Documentation
- [ ] CLAUDE.md updates planned (if needed) — recommend a brief addition to `control`/`watson`/`links-api`'s CLAUDE.md files noting the new cross-platform fan-out consumer and toggle write path, once Phase 2/3 lands
- [x] API documentation planned for new endpoints — `contracts/api.yaml`, validated against OpenAPI 3.0.3
**Standards Status**: PASS WITH NOTES (coverage targets and CLAUDE.md updates are real but non-blocking follow-ups, not standards violations)

...

**Related work in other repos** (reference only, another task owns it; do not build it here):
- `T412` (inboard-injector) also touches `control`: Authenticated copy-marker channel between the fan-out consumer and `control`'s click handler
  > Consumer + `control`. Authenticated copy-marker channel between the fan-out consumer and `control`'s click handler. Blocks T305, T416. See amendment new risk 0. Blocked by T419 Decided shape (2026-11-09, `control` owner, [decision record](./decision-record-t412-copy-marker.md)): - Marker. Query parameter `ko_xplat_origin_app`, value = the originating app GUID. Never a bare boolean: `sanitize_meta()`'s `$values_to_discard` contains `''`, so an empty-valued key is silently dropped from `clickmeta` (`click.class.php:962`). The GUID value also supplies T201's `cross_device_click` lineage, so no second key is needed. - Signature. HMAC-SHA256 over method + path + the full query string as sent (including the swapped `campaign_id` and the marker) + a signing timestamp. Carried in headers `X-Kochava-Copy-Signature` and `X-Kochava-Copy-Timestamp`. Hyphens, not underscores: `control` is nginx → php-fpm over stock `fastcgi_params` (`source/etc/docker-configs/nginx/conf.d/default.conf:17`) and nginx's `underscores_in_headers` defaults to `off`. - Expiry. Short, measured from signing time, not from `in_time_ms`/engagement time. Every T414 retry signed fresh. - Secret. Dedicated, consumer + `con…

## Implementation Guide

1. Implement: Run tests & validate build
2. Add or update the tests listed under Files to Modify
3. Run `for f in {files}; do case $f in *.php) php -l $f || exit 1;; esac; done`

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
- T308 - Test copies into iOS apps from non-iOS clicks
- T309 - Tests for T305 and T412 together (T306 is v2, so no impression case in v1 — add a negative test asserting the consumer…
- T304 - Update control's CLAUDE.md noting the copy marker, the authenticated channel, the store-only path in click.php and the…
- T416 - In click.php, skip RateLimiter::click_rate_limited (click.php:210) for authenticated copies, and count copies against…
- T424 - In clickIsValid, click.php:671 compares signatures with !==; switch to hash_equals (it appears nowhere in control today)

**Blocks:**
- none

## Testing Notes

```bash
for f in {files}; do case $f in *.php) php -l $f || exit 1;; esac; done
```

## Reviewer Notes

Add suggestions here or as Asana comments; tell the agent in the Slack thread and it will apply them.

Coding agent: one PR per repo — include all `Kochava/control` tasks in one PR on branch `impl/prd082-backend`.

---

**Parent Task:** Smartlinks Cross Platform Attribution — Kochava/control (12 tasks · 1 PR)
**PRD:** docs/16-PRDs/082-smartlinks-cross-platform-attribution