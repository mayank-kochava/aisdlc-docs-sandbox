# TG3: Run tests & validate build

## In short

Run the full build and tests for Kochava/inboard-injector with every task above merged.

🟢 Clear

## Overview

| Field | Value |
|---|---|
| Task ID | TG3 |
| Repo | Kochava/inboard-injector |
| Phase | Phase 7 |
| User Story | N/A |
| Parallel | No |
| Status | New |
| Owner | Test/Change Agent |

## Context

Run the full build and tests for Kochava/inboard-injector with every task above merged. Do not edit source.

This task is part of Smartlinks Cross Platform Attribution.

### Source Code Changes
```text
links-api/
├── pkg/smartlinks/
│   └── sql_smartlink.go               [MODIFY] — extend read path with CrossPlatformAttributionSetting join
├── pkg/appgroups/
│   └── sql_service.go                 [REFERENCE ONLY] — reuse cluster routing pattern, no changes expected
├── cmd/links-api/
│   └── handlers/                      [NEW] — toggle GET/PUT handlers per contracts/api.yaml
└── docker/mysql/
    └── NN_cross_platform_attribution.sql [NEW] — migration for new tables (see data-model.md)
portal/
├── internal/inserter/
│   └── insert.go                      [REFERENCE ONLY] — confirms Pub/Sub payload shape, no changes expected
└── cmd/cross-platform-fanout/         [NEW] — new consumer subscribing to clicks_primary/impressions_primary,
                                                filtering by app-group membership, writing to receiving clusters
                                                via kog-legacy/appcluster
watson/
├── cmd/watson/apptrackingtransparency/
│   └── filter.go                      [REFERENCE ONLY] — confirms privacy-profiles read pattern to follow
├── cmd/watson/[reconciler package]/   [MODIFY] — accept cross-cluster-originated candidate engagements
│                                                 as eligible waterfall candidates (exact package: Open Question)
└── cmd/watson/apptrackingtransparency/
    └── [new file]                     [NEW] — FR-025's replicated-record stripping logic, reading from
                                                privacy-profiles, modeled on the dead control/Sanitizer.php
                                                postback-scrubbing intent (not a literal reuse of filter.go)
control/
└── source/var/www/lib/KochavaControl/
    └── [SmartLink settings UI backing code] [MODIFY] — FR-023/FR-024's Child-Directed source/receiver logic,
                                                          reusing existing app_data.child_directed_app flag
```
**Structure Notes**: No new repository is created.
**Placement resolved (T101, 2026-11-09).** The fan-out consumer is **not** a `portal` command. It is two additional deployments of the existing `inboard-injector` image in the `links-inboarder` namespace, each reading its own subscription on the same `links-inboarder` outbound topics the click and impression injectors already consume — a new `INBOARD_INJECTOR_TYPE` mode, not a second subscription inside an existing process. The tree under `portal/` below is superseded.
Why, from the deployed configuration:
- `inboard-injector` is already a generic "one subscription in, one HTTP endpoint out" worker, and the fleet already runs five independent deployments of that one image across three namespaces (`click`/`impression` in `links-inboarder`, `event` in `event-measurement` ×2, `event` in `segment`), each differing only by ConfigMap. `base/click-inboard-injector.yaml` and `base/impression-inboard-injector.yaml` are byte-identical apart from names.
- A *second subscription in one process* would need new code: `cmd/inboard-injector/inboard-injector.go` passes a single `PubSub.SubscriptionID` into one `injector.Start()`. It would also share a rate limiter and a pod budget with live click ingestion, so one crash would take click ingestion down with it.
- The IAM already exists. GSA `links-traffic-processor-sa` is bound to `[links-inboarder/inboard-injector-ksa]` in both `ko-p-frontiermesh-a4rb` and `ko-q-frontiermesh-25cw`, and already holds `roles/pubsub.subscriber` on this topic's subscriptions. The new deployments reuse that KSA, so only subscription-level IAM is added.
- `portal` would be a materially harder fit: it runs in namespace `query` on the Tierpoint Talos cluster under *workload identity federation* (`cloud.google.com/workload-identity-provider: .../ko-q-tierpoint-wip-talos/...`), with GSA `portal-gsa@ko-q-query-1369` and `PUBSUB_PROJECT_ID: kochava-query-1370`. The links topics live in `ko-p-measurement-94jd`. Different cluster, different project, different auth mechanism, and a cross-project subscriber grant.
Requires one additive change in the consumer repo: a `case` for the new type in `InboardRequestConfig.Type`'s switch (`cmd/inboard-injector/inboard-injector.go`). Without it the new value falls through to `default` and builds an event-measurement request.

...

**Related work in other repos** (reference only, another task owns it; do not build it here):
- `T416` (control) also touches `inboard-injector`: In `click.php`, skip `RateLimiter::click_rate_limited` (`click.php:210`) for authenticated copies, and count copies aga…
  > `control` + consumer. In `click.php`, skip `RateLimiter::click_rate_limited` (`click.php:210`) for authenticated copies, and count copies against a separate copy-specific limiter (approved 2026-11-09, [decision record](./decision-record-t412-copy-marker.md)). The original was already rate-checked on the originating tracker, and copies would otherwise use up the receiving app's network/tracker budget and drop its native clicks. The separate limiter is required: skipping memorialization (T305) and the rate limiter with nothing in between creates an unmetered, unlogged write path. The consumer side of the `"success":false` handling is in T414. See new risk 5. Blocked by T412 - ~~T418~~ Not approved 2026-11-09 by the `control` owner ([decision record](./decision-record-t412-copy-marker.md)). Authenticated copies keep the receiving tracker's network click-signature check (`click.php:164`). It is an authenticity control the receiving tracker's owner chose, unlike the rate limiter (T416), which is a capacity control. The case also does not occur: `clickIsValid` needs `signature` and `expires` in the query (`click.php:664-682`) and `links-inboarder` appends neither, so a signature-enabled…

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
- T115 - Unit test that an engagement from a Child-Directed originating app produces no copies regardless of toggle state
- T114 - Load-test the fan-out consumer against representative click/impression volume once D-2's SLA number is set, and…
- T415 - Rollout gate before bulk enable is usable at scale: a per-account allowlist during the pilot (can share the FR-019…
- T422 - Pin in_time_ms to the original OutboundTraffic.received for every retry of a work item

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

**Parent Task:** Smartlinks Cross Platform Attribution — Kochava/inboard-injector (20 tasks · 1 PR)
**PRD:** docs/16-PRDs/082-smartlinks-cross-platform-attribution