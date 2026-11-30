Approving locks the requirements and your decisions. Tasks are a guide; code questions go to the coding agent.

> Plan of record, not execution order: the coding agent works one repo at a time from the requirements and the approved decisions, and links its PR on the repo epic.

---
id: implementation-task-matrix
title: Implementation Task Matrix
---

## Implementation Task Matrix — wi_prd082_2bfe34

**Matrix ID:** `wi_prd082_2bfe34-r1` · **Generated:** 2026-11-30T15:11:38.512335+00:00 · **Source:** `tasks` · **Verdict:** **READY with 132 warnings**

### Summary

| Metric | Value |
| :--- | :--- |
| Tasks total | 91 |
| AI-allocated | 71 |
| Manual-allocated | 20 |
| Waves | 19 |
| Conflicts | 3 |
| Requirements uncovered | 0 |
| Low-confidence allocations (<0.6) | 27 |

### Wave 0

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T001 | Confirm migration tooling/conventions used for existing `kochava_links` schema… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T002 | Confirm `links-api`'s existing DB connection config (`cmd/links-api/config.go`)… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T003 | Create `cross_platform_attribution_settings` table migration in `links-api/dock… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T005 | Implement BR-001/BR-002 validation logic (audit entry must specify exactly one… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T101 | Confirm with the `inboard-injector` owners that the fan-out consumer is a new m… | Kochava/inboard-injector | manual-developer | manual | 0.80 | merged |
| T102 | Confirm a new subscription on `links-inboarder`'s outbound Pub/Sub topic (the s… | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T103 | Confirm `ko_click_id` is the engagement identity | Kochava/inboard-injector | coding-agent | ai | 0.12 | planned |
| T201 | Implement `Matched To` attribution-type tagging (`cross_device_click` / `cross_… | Kochava/watson | coding-agent | ai | 0.60 | planned |
| T203 | ~~Confirm which `privacy-profiles` data (types, fields) FR-025's stripping logi… | Kochava/watson | manual-developer | manual | 0.50 | merged |
| T305 | In `source/var/www/v1/cpi/click.php`, when an authenticated copy marker is pres… | Kochava/control | coding-agent | ai | 0.60 | planned |
| T412 | Authenticated copy-marker channel between the fan-out consumer and `control`'s… | Kochava/inboard-injector | coding-agent | ai | 0.12 | planned |
| T501 | Confirm `EditSmartlink.vue`'s General tab (`packages/advertiser/src/views/Links… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| T502 | Confirm the SmartLinks list expanded-row view (`packages/advertiser/src/views/L… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |

### Wave 1

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T004 | Create `toggle_audit_log` table migration in `links-api/docker/mysql/` per `dat… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T105 | Implement the app-group-membership lookup in the consumer (query `links-api`'s… | Kochava/inboard-injector | coding-agent | ai | 0.60 | planned |
| T110 | Unit tests for idempotent redelivery using fixture Pub/Sub messages with a dupl… | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T111 | Verification script or test that compares the retention purge horizon against t… | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T112a | Regression test (added 2026-09-16, see `design-review.md` §4): toggle-Off laten… | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T113 | Update the consumer repository's CLAUDE.md noting the new fan-out mode, the cop… | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T115 | Unit test that an engagement from a Child-Directed originating app produces no… | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T204 | Verify and, if necessary, explicitly test that no claim-lock mechanism exists o… | Kochava/watson | coding-agent | ai | 0.60 | planned |
| T208 | Integration test: one original engagement, two receiving apps, both independent… | Kochava/watson | coding-agent | ai | 0.80 | planned |
| T209 | Unit tests for T205's per-claim profile attachment: a copy claim carries the or… | Kochava/watson | coding-agent | ai | 0.80 | planned |
| T210 | Update `watson`'s CLAUDE.md noting the copy-marker tagging path and, only if T2… | Kochava/watson | coding-agent | ai | 0.80 | planned |
| T306 | Store-only impression copies | Kochava/control | coding-agent | ai | 0.12 | planned |
| T413 | Evaluate toggle state as of `OutboundTraffic.received` using per-SmartLink tran… | Kochava/inboard-injector | coding-agent | ai | 0.60 | planned |
| T416 | In `click.php`, skip `RateLimiter::click_rate_limited` (`click.php:210`) for au… | Kochava/control | coding-agent | ai | 0.12 | planned |
| T503 | Add an `InputSwitch` (`packages/core/src/components/inputs/InputSwitch.vue`) to… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |

### Wave 2

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T006 | Implement the app-group-validity classification query in `links-api/pkg/smartli… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T013 | Add `GET /smartlinks/{smartlink_id}/cross-platform-attribution/audit-log` handl… | Kochava/links-api | coding-agent | ai | 0.32 | planned |
| T014 | Unit tests for the write-path service covering: successful enable/disable, BR-0… | Kochava/links-api | manual-developer | manual | 1.00 | merged |
| T015 | Unit tests for the app-group-validity classification query against known-good a… | Kochava/links-api | manual-developer | manual | 1.00 | merged |
| T017 | Update `links-api`'s CLAUDE.md noting the new toggle endpoints and tables | Kochava/links-api | manual-developer | manual | 0.40 | merged |
| T106 | Implement the fan-out consumer's core loop, in this order | Kochava/inboard-injector | coding-agent | ai | 0.60 | planned |
| T112 | Integration test simulating partial delivery failure (one of N receiving apps u… | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T114 | Load-test the fan-out consumer against representative click/impression volume o… | Kochava/inboard-injector | coding-agent | ai | 0.60 | planned |
| T205 | Product restated FR-025 so a copy is evaluated under the receiving app's own Pr… | Kochava/watson | coding-agent | ai | 0.28 | planned |
| T211 | File a separate ticket for the `privacy-profiles` `child`-type bug surfaced as… | Kochava/watson | coding-agent | ai | 0.80 | planned |
| T306a | Give impressions an engagement ID | Kochava/control | coding-agent | ai | 0.32 | planned |
| T414 | Split each original message into durable per-target work items before acking, a… | Kochava/inboard-injector | coding-agent | ai | 0.60 | planned |
| T419 | Decide the path copies take to `control` | UNKNOWN | manual-developer | manual | 0.10 | planned |
| T504 | Use the mock's confirmed default-off state (`state = { createAttrOn: false, edi… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |

### Wave 3

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T007 | Extend `links-api/pkg/smartlinks/sql_smartlink.go`'s existing read path to also… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T016 | Integration test covering the full toggle lifecycle: view (Off) → enable → view… | Kochava/links-api | coding-agent | ai | 0.32 | planned |
| T018 | Add OpenAPI documentation cross-reference from `links-api`'s existing API docs… | Kochava/links-api | manual-developer | manual | 0.40 | merged |
| T107 | Settle idempotency for redelivered copies | Kochava/inboard-injector | coding-agent | ai | 0.12 | planned |
| T206 | Confirm (likely no code change needed) that a Child-Directed receiving app appl… | Kochava/watson | coding-agent | ai | 0.80 | planned |
| T306b | Confirm the T306a engagement ID reaches a queryable column | Kochava/control | coding-agent | ai | 0.32 | planned |
| T415 | Rollout gate before bulk enable is usable at scale: a per-account allowlist dur… | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T420 | `SELECT COUNT(*) FROM kochava_conversions.trackers WHERE smart_link_id IS NOT N… | UNKNOWN | manual-developer | manual | 1.00 | merged |
| T505 | Wire the switch to `links-api`'s toggle PUT endpoint (`contracts/api.yaml`'s `u… | Kochava/frontend-mos | coding-agent | ai | 0.32 | planned |

### Wave 4

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T008 | Implement the toggle write-path service logic: persist state change, set `enabl… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T019 | Run the toggle-Off 1–2% latency/outcome-parity regression replay (per `eng-rese… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T108 | Verify lookback-window retention instead of building it | Kochava/inboard-injector | coding-agent | ai | 0.32 | planned |
| T207 | Differential-baseline integration test: a copy stored on the receiving app's tr… | Kochava/watson | coding-agent | ai | 0.60 | planned |
| T307 | Decide copy behavior in `is_duplicate_click()` (24h device + network/site/creat… | Kochava/control | coding-agent | ai | 0.60 | planned |
| T421 | Fail closed at configuration time: refuse to enable the cross-platform toggle o… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T506 | Wire the switch's initial state to `links-api`'s toggle GET endpoint on modal o… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |

### Wave 5

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T009 | Implement BR-004 validation (cannot enable when `app_group_valid = false`) in t… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T304 | Update `control`'s CLAUDE.md noting the copy marker, the authenticated channel,… | Kochava/control | coding-agent | ai | 0.80 | planned |
| T308 | Test copies into iOS apps from non-iOS clicks | Kochava/control | coding-agent | ai | 0.32 | planned |
| T309 | Tests for T305 and T412 together (T306 is v2, so no impression case in v1 — add… | Kochava/control | coding-agent | ai | 0.60 | planned |
| T422 | Pin `in_time_ms` to the original `OutboundTraffic.received` for every retry of… | Kochava/inboard-injector | coding-agent | ai | 0.60 | planned |
| T507 | Implement the save-failure error state per the confirmed mock artboard ('Edit S… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| T508 | Add an in-flight/loading state on the switch between click and success/failure… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| T510 | Unit/component tests for the disabled-toggle-with-explanation rendering against… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| T511 | Add a 'Cross-platform attribution' label/value pair with the mock's info toolti… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| T512 | Update `frontend-mos`'s CLAUDE.md noting the new toggle, its two UI surfaces (S… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| T513 | Confirm with Product/design whether the save-failure banner copy and the disabl… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| TG5 | Run tests & validate build | Kochava/watson | test-change-gate | ai | 0.90 | planned |

### Wave 6

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T010 | Implement concurrent-edit conflict detection (optimistic locking on `updated_at… | Kochava/links-api | coding-agent | ai | 0.32 | planned |
| T423 | Dual-key signature acceptance (`COPY_SIGNING_KEY_CURRENT` + `COPY_SIGNING_KEY_P… | Kochava/control | manual-developer | manual | 0.60 | planned |
| T509 | Design and build the disabled-toggle-with-explanation state for SmartLinks with… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| TG3 | Run tests & validate build | Kochava/inboard-injector | test-change-gate | ai | 0.90 | planned |

### Wave 7

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T011 | Add `GET /smartlinks/{smartlink_id}/cross-platform-attribution` handler in `lin… | Kochava/links-api | coding-agent | ai | 0.32 | planned |
| T424 | In `clickIsValid`, `click.php:671` compares signatures with `!==`; switch to `h… | Kochava/control | coding-agent | ai | 0.80 | planned |
| TG2 | Run tests & validate build | Kochava/frontend-mos | test-change-gate | ai | 0.90 | planned |

### Wave 8

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T012 | Add `PUT /smartlinks/{smartlink_id}/cross-platform-attribution` handler, matchi… | Kochava/links-api | coding-agent | ai | 0.32 | planned |
| T401 | Verify `bbq analytics` reads only data downstream of memorialization, so copies… | UNKNOWN | manual-developer | manual | 0.10 | planned |
| TG1 | Run tests & validate build | Kochava/control | test-change-gate | ai | 0.90 | planned |

### Wave 9

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T402 | Verify `util-alerting` | UNKNOWN | manual-developer | manual | 1.00 | planned |
| TG4 | Run tests & validate build | Kochava/links-api | test-change-gate | ai | 0.90 | planned |

### Wave 10

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T403 | Verify the customer dashboard (`analytics-query`/`frontend-dash`, confirmed per… | UNKNOWN | manual-developer | manual | 0.30 | planned |

### Wave 11

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T404 | Verify `ds-datascience`'s `fraud_wrapper` DAG output (`tbl_fraud_ad_stack`, `tb… | UNKNOWN | manual-developer | manual | 0.30 | planned |

### Wave 12

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T406 | Verify distinguishability across the confirmed-in-scope reporting surfaces (Ana… | UNKNOWN | manual-developer | manual | 0.10 | planned |

### Wave 13

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T410 | Inventory BigQuery queries that join installs/events to `clicks_primary`/`impre… | UNKNOWN | manual-developer | manual | 0.80 | planned |

### Wave 14

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T407 | Implement the account-level kill lever as engineering-only internal tooling (co… | UNKNOWN | manual-developer | manual | 0.30 | planned |

### Wave 15

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T408 | Implement `AdoptionTelemetryRecord` aggregation (likely a daily batch job, cons… | UNKNOWN | manual-developer | manual | 0.30 | planned |

### Wave 16

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T409 | Withhold the originating source-app's identity from a receiving app's customer-… | UNKNOWN | manual-developer | manual | 0.30 | planned |

### Wave 17

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T411 | Run the routed-only sizing query in the amendment's Open item 1 and bring the r… | UNKNOWN | manual-developer | manual | 1.00 | merged |

### Wave 18

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T417 | Get Product sign-off (Ramesh) to restate FR-015 as 'no re-evaluation, consisten… | UNKNOWN | manual-developer | manual | 1.00 | merged |

### Dependency Graph

```mermaid
graph LR
    T001["T001: Confirm migration tooling/conventions used for existing `ko…"]
    T002["T002: Confirm `links-api`'s existing DB connection config (`cmd/l…"]
    T003["T003: Create `cross_platform_attribution_settings` table migratio…"]
    T004["T004: Create `toggle_audit_log` table migration in `links-api/doc…"]
    T005["T005: Implement BR-001/BR-002 validation logic (audit entry must…"]
    T006["T006: Implement the app-group-validity classification query in `l…"]
    T007["T007: Extend `links-api/pkg/smartlinks/sql_smartlink.go`'s existi…"]
    T008["T008: Implement the toggle write-path service logic: persist stat…"]
    T009["T009: Implement BR-004 validation (cannot enable when `app_group_…"]
    T010["T010: Implement concurrent-edit conflict detection (optimistic lo…"]
    T011["T011: Add `GET /smartlinks/{smartlink_id}/cross-platform-attribut…"]
    T012["T012: Add `PUT /smartlinks/{smartlink_id}/cross-platform-attribut…"]
    T013["T013: Add `GET /smartlinks/{smartlink_id}/cross-platform-attribut…"]
    T014["T014: Unit tests for the write-path service covering: successful…"]
    T015["T015: Unit tests for the app-group-validity classification query…"]
    T016["T016: Integration test covering the full toggle lifecycle: view (…"]
    T017["T017: Update `links-api`'s CLAUDE.md noting the new toggle endpoi…"]
    T018["T018: Add OpenAPI documentation cross-reference from `links-api`'…"]
    T019["T019: Run the toggle-Off 1–2% latency/outcome-parity regression r…"]
    T101["T101: Confirm with the `inboard-injector` owners that the fan-out…"]
    T102["T102: Confirm a new subscription on `links-inboarder`'s outbound…"]
    T103["T103: Confirm `ko_click_id` is the engagement identity"]
    T105["T105: Implement the app-group-membership lookup in the consumer (…"]
    T106["T106: Implement the fan-out consumer's core loop, in this order"]
    T107["T107: Settle idempotency for redelivered copies"]
    T108["T108: Verify lookback-window retention instead of building it"]
    T110["T110: Unit tests for idempotent redelivery using fixture Pub/Sub…"]
    T111["T111: Verification script or test that compares the retention pur…"]
    T112["T112: Integration test simulating partial delivery failure (one o…"]
    T112a["T112a: Regression test (added 2026-09-16, see `design-review.md` §…"]
    T115["T115: Unit test that an engagement from a Child-Directed originat…"]
    T113["T113: Update the consumer repository's CLAUDE.md noting the new f…"]
    T114["T114: Load-test the fan-out consumer against representative click…"]
    T201["T201: Implement `Matched To` attribution-type tagging (`cross_dev…"]
    T203["T203: ~~Confirm which `privacy-profiles` data (types, fields) FR-…"]
    T204["T204: Verify and, if necessary, explicitly test that no claim-loc…"]
    T205["T205: Product restated FR-025 so a copy is evaluated under the re…"]
    T206["T206: Confirm (likely no code change needed) that a Child-Directe…"]
    T207["T207: Differential-baseline integration test: a copy stored on th…"]
    T208["T208: Integration test: one original engagement, two receiving ap…"]
    T209["T209: Unit tests for T205's per-claim profile attachment: a copy…"]
    T210["T210: Update `watson`'s CLAUDE.md noting the copy-marker tagging…"]
    T211["T211: File a separate ticket for the `privacy-profiles` `child`-t…"]
    T305["T305: In `source/var/www/v1/cpi/click.php`, when an authenticated…"]
    T306["T306: Store-only impression copies"]
    T306a["T306a: Give impressions an engagement ID"]
    T306b["T306b: Confirm the T306a engagement ID reaches a queryable column"]
    T307["T307: Decide copy behavior in `is_duplicate_click()` (24h device…"]
    T308["T308: Test copies into iOS apps from non-iOS clicks"]
    T309["T309: Tests for T305 and T412 together (T306 is v2, so no impress…"]
    T304["T304: Update `control`'s CLAUDE.md noting the copy marker, the au…"]
    T501["T501: Confirm `EditSmartlink.vue`'s General tab (`packages/advert…"]
    T502["T502: Confirm the SmartLinks list expanded-row view (`packages/ad…"]
    T503["T503: Add an `InputSwitch` (`packages/core/src/components/inputs/…"]
    T504["T504: Use the mock's confirmed default-off state (`state = { crea…"]
    T505["T505: Wire the switch to `links-api`'s toggle PUT endpoint (`cont…"]
    T506["T506: Wire the switch's initial state to `links-api`'s toggle GET…"]
    T507["T507: Implement the save-failure error state per the confirmed mo…"]
    T508["T508: Add an in-flight/loading state on the switch between click…"]
    T509["T509: Design and build the disabled-toggle-with-explanation state…"]
    T510["T510: Unit/component tests for the disabled-toggle-with-explanati…"]
    T511["T511: Add a 'Cross-platform attribution' label/value pair with th…"]
    T512["T512: Update `frontend-mos`'s CLAUDE.md noting the new toggle, it…"]
    T513["T513: Confirm with Product/design whether the save-failure banner…"]
    T412["T412: Authenticated copy-marker channel between the fan-out consu…"]
    T413["T413: Evaluate toggle state as of `OutboundTraffic.received` usin…"]
    T414["T414: Split each original message into durable per-target work it…"]
    T415["T415: Rollout gate before bulk enable is usable at scale: a per-a…"]
    T416["T416: In `click.php`, skip `RateLimiter::click_rate_limited` (`cl…"]
    T419["T419: Decide the path copies take to `control`"]
    T420["T420: `SELECT COUNT(*) FROM kochava_conversions.trackers WHERE sm…"]
    T421["T421: Fail closed at configuration time: refuse to enable the cro…"]
    T422["T422: Pin `in_time_ms` to the original `OutboundTraffic.received`…"]
    T423["T423: Dual-key signature acceptance (`COPY_SIGNING_KEY_CURRENT` +…"]
    T424["T424: In `clickIsValid`, `click.php:671` compares signatures with…"]
    T401["T401: Verify `bbq analytics` reads only data downstream of memori…"]
    T402["T402: Verify `util-alerting`"]
    T403["T403: Verify the customer dashboard (`analytics-query`/`frontend-…"]
    T404["T404: Verify `ds-datascience`'s `fraud_wrapper` DAG output (`tbl_…"]
    T406["T406: Verify distinguishability across the confirmed-in-scope rep…"]
    T410["T410: Inventory BigQuery queries that join installs/events to `cl…"]
    T407["T407: Implement the account-level kill lever as engineering-only…"]
    T408["T408: Implement `AdoptionTelemetryRecord` aggregation (likely a d…"]
    T409["T409: Withhold the originating source-app's identity from a recei…"]
    T411["T411: Run the routed-only sizing query in the amendment's Open it…"]
    T417["T417: Get Product sign-off (Ramesh) to restate FR-015 as 'no re-e…"]
    TG1["TG1: Run tests & validate build"]
    TG2["TG2: Run tests & validate build"]
    TG3["TG3: Run tests & validate build"]
    TG4["TG4: Run tests & validate build"]
    TG5["TG5: Run tests & validate build"]
    T003 --> T004
    T004 --> T006
    T005 --> T006
    T004 --> T007
    T005 --> T007
    T007 --> T008
    T008 --> T009
    T009 --> T010
    T010 --> T011
    T011 --> T012
    T004 --> T013
    T005 --> T013
    T004 --> T014
    T005 --> T014
    T004 --> T015
    T005 --> T015
    T015 --> T016
    T004 --> T017
    T005 --> T017
    T004 --> T018
    T005 --> T018
    T018 --> T019
    T103 --> T105
    T105 --> T106
    T106 --> T107
    T107 --> T108
    T103 --> T110
    T103 --> T111
    T111 --> T112
    T103 --> T112a
    T103 --> T115
    T103 --> T113
    T113 --> T114
    T203 --> T204
    T204 --> T205
    T205 --> T206
    T206 --> T207
    T203 --> T208
    T203 --> T209
    T203 --> T210
    T210 --> T211
    T305 --> T306
    T306 --> T306a
    T306a --> T306b
    T306b --> T307
    T307 --> T308
    T307 --> T309
    T307 --> T304
    T503 --> T504
    T504 --> T505
    T505 --> T506
    T506 --> T507
    T506 --> T508
    T508 --> T509
    T506 --> T510
    T506 --> T511
    T506 --> T512
    T506 --> T513
    T412 --> T413
    T413 --> T414
    T414 --> T415
    T412 --> T416
    T416 --> T419
    T419 --> T420
    T420 --> T421
    T421 --> T422
    T422 --> T423
    T423 --> T424
    T424 --> T401
    T401 --> T402
    T402 --> T403
    T403 --> T404
    T404 --> T406
    T406 --> T410
    T410 --> T407
    T407 --> T408
    T408 --> T409
    T409 --> T411
    T411 --> T417
    T308 --> TG1
    T309 --> TG1
    T304 --> TG1
    T416 --> TG1
    T424 --> TG1
    T501 --> TG2
    T502 --> TG2
    T507 --> TG2
    T509 --> TG2
    T510 --> TG2
    T511 --> TG2
    T512 --> TG2
    T513 --> TG2
    T101 --> TG3
    T102 --> TG3
    T108 --> TG3
    T110 --> TG3
    T112 --> TG3
    T112a --> TG3
    T115 --> TG3
    T114 --> TG3
    T415 --> TG3
    T422 --> TG3
    T001 --> TG4
    T002 --> TG4
    T006 --> TG4
    T012 --> TG4
    T013 --> TG4
    T014 --> TG4
    T016 --> TG4
    T017 --> TG4
    T019 --> TG4
    T421 --> TG4
    T201 --> TG5
    T207 --> TG5
    T208 --> TG5
    T209 --> TG5
    T211 --> TG5
```

### Conflicts

| Wave | File | Tasks | Resolution |
| :--- | :--- | :--- | :--- |
| 0 | `packages/advertiser/src/views/Links/Smartlinks/components/EditSmartlink.vue` | T501, T503 | T503 moved to wave 1 (file conflict with T501 in wave 0) |
| 2 | `pkg/smartlinks/sql_smartlink.go` | T006, T007 | T007 moved to wave 3 (file conflict with T006 in wave 2) |
| 2 | `contracts/api.yaml` | T013, T018 | T018 moved to wave 3 (file conflict with T013 in wave 2) |

### Open Questions

- `T104` — ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed (None)
- `T106` — ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed (None)
- `T202` — ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed (None)
- `T204` — ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed (None)
- `T205` — ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed (None)
- `T207` — ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed (None)
- `T105` — ~~Routed-only targets (amendment Open item 1)~~ **Resolved 2026-11-06 (Product)**: v1 copies only to apps with a tracker for the SmartLink. Narrows FR-004 (None)
- `T106` — ~~Routed-only targets (amendment Open item 1)~~ **Resolved 2026-11-06 (Product)**: v1 copies only to apps with a tracker for the SmartLink. Narrows FR-004 (None)
- `FR-025` — ~~**FR-025 placement (Open item 2).** The clicking device's ATT status is only derived inside `control`. Product chose (a), `control` applies the originating app's Privacy Profile at store time (2026-11-06)~~ **Answered by Backend 2026-11-09: (a) is not feasible — `control` has no privacy-profile access, and the restriction depends on the matched waterfall level, so it is unknowable at store time. Falls back to (b) in `watson`, per-claim, with FR-025's scope narrowed to iOS → iOS copies** (Sizing re-run owner and date: to be named by the `watson` owner)
- `T205` — ~~**FR-025 placement (Open item 2).** The clicking device's ATT status is only derived inside `control`. Product chose (a), `control` applies the originating app's Privacy Profile at store time (2026-11-06)~~ **Answered by Backend 2026-11-09: (a) is not feasible — `control` has no privacy-profile access, and the restriction depends on the matched waterfall level, so it is unknowable at store time. Falls back to (b) in `watson`, per-claim, with FR-025's scope narrowed to iOS → iOS copies** (Sizing re-run owner and date: to be named by the `watson` owner)
- `T412` — ~~Copy marker name, and whether `sanitize_meta()` keeps it (Open item 3)~~ **Resolved 2026-11-09**: `ko_xplat_origin_app`, value = originating app GUID. `sanitize_meta()` is a denylist (`click.class.php:944`), so the key survives into `clickmeta`. Two traps: an empty value is dropped (`$values_to_discard` contains `''`), and keys are compared case-folded, so the name must not fold onto `campaign_id`, `network_id`, `in_time`, `ip` or `site_id` (None)
- `T201` — ~~Copy marker name, and whether `sanitize_meta()` keeps it (Open item 3)~~ **Resolved 2026-11-09**: `ko_xplat_origin_app`, value = originating app GUID. `sanitize_meta()` is a denylist (`click.class.php:944`), so the key survives into `clickmeta`. Two traps: an empty value is dropped (`$values_to_discard` contains `''`), and keys are compared case-folded, so the name must not fold onto `campaign_id`, `network_id`, `in_time`, `ip` or `site_id` (None)
- `T306` — **Per-request ingestion mode (Open item 4, re-framed 2026-11-09).** Separability is not the question — `adsmeasurement-ingestion` already has Reconcilable/Unreconcilable/Drop (`traffic/ingestion_mode.go:15-17`), routed per `(accountGuid, mode, trafficType)` (`traffic/pubsubtopic_queuer.go:46`). But mode resolves per **account** (`pubsubtopic/infraclienttopic/getter.go:62`, per-account helm releases) and Unreconcilable is the verification-**failure** bucket (`trafficverificationapi/verifier.go:81`). Ask: can mode be set per request instead? (`adsmeasurement-ingestion` owner — see the ownership row below)
- `v2` — **Per-request ingestion mode (Open item 4, re-framed 2026-11-09).** Separability is not the question — `adsmeasurement-ingestion` already has Reconcilable/Unreconcilable/Drop (`traffic/ingestion_mode.go:15-17`), routed per `(accountGuid, mode, trafficType)` (`traffic/pubsubtopic_queuer.go:46`). But mode resolves per **account** (`pubsubtopic/infraclienttopic/getter.go:62`, per-account helm releases) and Unreconcilable is the verification-**failure** bucket (`trafficverificationapi/verifier.go:81`). Ask: can mode be set per request instead? (`adsmeasurement-ingestion` owner — see the ownership row below)
- `v1` — **Per-request ingestion mode (Open item 4, re-framed 2026-11-09).** Separability is not the question — `adsmeasurement-ingestion` already has Reconcilable/Unreconcilable/Drop (`traffic/ingestion_mode.go:15-17`), routed per `(accountGuid, mode, trafficType)` (`traffic/pubsubtopic_queuer.go:46`). But mode resolves per **account** (`pubsubtopic/infraclienttopic/getter.go:62`, per-account helm releases) and Unreconcilable is the verification-**failure** bucket (`trafficverificationapi/verifier.go:81`). Ask: can mode be set per request instead? (`adsmeasurement-ingestion` owner — see the ownership row below)
- `T306` — **No CODEOWNERS for `adsmeasurement-ingestion`**, nor for `adsmeasurement/` in `ko-k8s-apps`. By commit history the de facto owner is Carter Currin (70 commits in the repo; 93 in `ko-k8s-apps/adsmeasurement/` in the last year); most recent repo committers are Cornel Ghiban, Adrian Landman and Jason Catmull (Eng management — assign before T306 starts)
- Value sizing: how many installs could match via cross-device IP/partial-IP steps (Open item 5) (Data)
- `T103` — Originating-platform hint on the copy for future journey reporting (Open item 6) (Backend)
- ~~FR-015 / D-4 (Open item 7)~~ **Accepted 2026-11-06 (Product)**: D-4 = 0, "no re-evaluation, consistent with native". FR-015's Gherkin updated (T417) (None)
- `T413` — ~~T413's cache TTL deviation from FR-009/FR-010~~ **Resolved 2026-11-06 (Product)**: invalidate on write, 30s TTL backstop (60s cap), kill lever never cached (None)
- `T414` — D-2's exact cross-cluster propagation SLA and retry-count numbers. Product will not set them (2026-11-06): engineering proposes them from `control` telemetry and brings them back to Product, keeping the gap small because it bounds conversions outside FR-015 (Engineering (fan-out owner), from `control` telemetry)
- `T114` — D-2's exact cross-cluster propagation SLA and retry-count numbers. Product will not set them (2026-11-06): engineering proposes them from `control` telemetry and brings them back to Product, keeping the gap small because it bounds conversions outside FR-015 (Engineering (fan-out owner), from `control` telemetry)
- `T107` — ~~Idempotency beyond `control`'s 1200s click mutex, including the no-dedup case when memcache is unavailable~~ **Resolved 2026-11-09**: consumer-side dedupe on `(ko_click_id, received, target_app_id)`, no durable check in `control`, `in_time_ms` pinned per T422 (None)
- `T414` — ~~Idempotency beyond `control`'s 1200s click mutex, including the no-dedup case when memcache is unavailable~~ **Resolved 2026-11-09**: consumer-side dedupe on `(ko_click_id, received, target_app_id)`, no durable check in `control`, `in_time_ms` pinned per T422 (None)
- `T418` — ~~Whether authenticated copies skip the receiving tracker's network click-signature check (`click.php:164`)~~ **Resolved 2026-11-09: no.** Replaced by T420 + T421. T420 found 0 affected trackers on 2026-11-10 (None)
- `T412` — **Path from the consumer to `control` (T419).** The public `control.kochava.com` is the legacy inboarder edge, which queues requests: it very likely loses the signature headers and returns only its own 200 (finding 2026-11-19). Proposed: option A, run the consumer in TierPoint and send to a `control` pool's in-cluster Service (precedent: `event-inboard-injector-control`). Open: confirm the edge is off the table, choose A or B, and pick the target pool (`vip` or `primary`) and confirm its capacity. Also confirm which cluster serves `v1/cpi/click`: `control`'s Exceptions panel is labelled `encrypted-measurement-cluster`, the other panels `ko-p-tierpoint-observant-octopus`, and option A needs the consumer in the target pool's cluster (`control` owner + SRE)
- `T305` — **Path from the consumer to `control` (T419).** The public `control.kochava.com` is the legacy inboarder edge, which queues requests: it very likely loses the signature headers and returns only its own 200 (finding 2026-11-19). Proposed: option A, run the consumer in TierPoint and send to a `control` pool's in-cluster Service (precedent: `event-inboard-injector-control`). Open: confirm the edge is off the table, choose A or B, and pick the target pool (`vip` or `primary`) and confirm its capacity. Also confirm which cluster serves `v1/cpi/click`: `control`'s Exceptions panel is labelled `encrypted-measurement-cluster`, the other panels `ko-p-tierpoint-observant-octopus`, and option A needs the consumer in the target pool's cluster (`control` owner + SRE)
- `T416` — **Path from the consumer to `control` (T419).** The public `control.kochava.com` is the legacy inboarder edge, which queues requests: it very likely loses the signature headers and returns only its own 200 (finding 2026-11-19). Proposed: option A, run the consumer in TierPoint and send to a `control` pool's in-cluster Service (precedent: `event-inboard-injector-control`). Open: confirm the edge is off the table, choose A or B, and pick the target pool (`vip` or `primary`) and confirm its capacity. Also confirm which cluster serves `v1/cpi/click`: `control`'s Exceptions panel is labelled `encrypted-measurement-cluster`, the other panels `ko-p-tierpoint-observant-octopus`, and option A needs the consumer in the target pool's cluster (`control` owner + SRE)
- `T414` — **How `control` reports a rejected copy (new risk 6).** `click.php:61-62` always ends with HTTP 200 and `{"success":true}`, including the ATT/FAA rejection (`click.php:476`) and the click-mutex return (`click.php:551`). A mutex hit means nothing was stored by that request, not that the click is already stored: the counter is incremented before the write (`click.class.php:779-810`). Today's callers never read the body (`inboard-injector` acts only on non-200, `links-inboarder` requires exactly 200). **Proposed (2026-11-20):** distinct status codes, returned only when the authenticated marker is present, so native traffic is unchanged: `200` stored, `409` mutex hit, `422` deterministic rejection (ATT/FAA, invalid request, bad signature), `5xx` transient. Status codes work with the retry library the consumer inherits from `inboard-injector`, which retries any non-200; T414 must map `409` and `422` to no-retry. A body field or header would need parsing added to the consumer (`control` owner)
- `FR-011` — **How `control` reports a rejected copy (new risk 6).** `click.php:61-62` always ends with HTTP 200 and `{"success":true}`, including the ATT/FAA rejection (`click.php:476`) and the click-mutex return (`click.php:551`). A mutex hit means nothing was stored by that request, not that the click is already stored: the counter is incremented before the write (`click.class.php:779-810`). Today's callers never read the body (`inboard-injector` acts only on non-200, `links-inboarder` requires exactly 200). **Proposed (2026-11-20):** distinct status codes, returned only when the authenticated marker is present, so native traffic is unchanged: `200` stored, `409` mutex hit, `422` deterministic rejection (ATT/FAA, invalid request, bad signature), `5xx` transient. Status codes work with the retry library the consumer inherits from `inboard-injector`, which retries any non-200; T414 must map `409` and `422` to no-retry. A body field or header would need parsing added to the consumer (`control` owner)
- `T309` — **How `control` reports a rejected copy (new risk 6).** `click.php:61-62` always ends with HTTP 200 and `{"success":true}`, including the ATT/FAA rejection (`click.php:476`) and the click-mutex return (`click.php:551`). A mutex hit means nothing was stored by that request, not that the click is already stored: the counter is incremented before the write (`click.class.php:779-810`). Today's callers never read the body (`inboard-injector` acts only on non-200, `links-inboarder` requires exactly 200). **Proposed (2026-11-20):** distinct status codes, returned only when the authenticated marker is present, so native traffic is unchanged: `200` stored, `409` mutex hit, `422` deterministic rejection (ATT/FAA, invalid request, bad signature), `5xx` transient. Status codes work with the retry library the consumer inherits from `inboard-injector`, which retries any non-200; T414 must map `409` and `422` to no-retry. A body field or header would need parsing added to the consumer (`control` owner)
- `T419` — **How `control` reports a rejected copy (new risk 6).** `click.php:61-62` always ends with HTTP 200 and `{"success":true}`, including the ATT/FAA rejection (`click.php:476`) and the click-mutex return (`click.php:551`). A mutex hit means nothing was stored by that request, not that the click is already stored: the counter is incremented before the write (`click.class.php:779-810`). Today's callers never read the body (`inboard-injector` acts only on non-200, `links-inboarder` requires exactly 200). **Proposed (2026-11-20):** distinct status codes, returned only when the authenticated marker is present, so native traffic is unchanged: `200` stored, `409` mutex hit, `422` deterministic rejection (ATT/FAA, invalid request, bad signature), `5xx` transient. Status codes work with the retry library the consumer inherits from `inboard-injector`, which retries any non-200; T414 must map `409` and `422` to no-retry. A body field or header would need parsing added to the consumer (`control` owner)
- `T422` — **The click mutex can lose a copy (T422, found 2026-11-20).** The mutex counter is incremented before the click is written (`click.class.php:779-810`). If the first attempt fails after the increment (DB error, exception, 5xx), every request with the same key gets HTTP 200 and stores nothing for 1200s. T422 pins `in_time_ms`, so every retry reuses that key, and D-2's retry window (about 3 min) is well inside 1200s: the copy is lost silently. Timeouts add a second case: if the consumer's timeout is shorter than `control`'s own request limit, a retry can hit the mutex of an attempt that later succeeded, so a mutex hit means either stored or lost. Rare (`control`'s fatalities plus exceptions run at about 1 in 100,000 requests, 7-day dashboard), but never alerted. Options: (i) `control` releases the key when the write fails; (ii) `control` reports the mutex hit distinctly (new risk 6) and the consumer counts it; (iii) stop pinning `in_time_ms` and rely only on T107's consumer dedupe. Also confirm `control`'s request limit (`request_terminate_timeout` / `max_execution_time`) so D-2's timeout can exceed it (`control` owner)
- `T414` — **The click mutex can lose a copy (T422, found 2026-11-20).** The mutex counter is incremented before the click is written (`click.class.php:779-810`). If the first attempt fails after the increment (DB error, exception, 5xx), every request with the same key gets HTTP 200 and stores nothing for 1200s. T422 pins `in_time_ms`, so every retry reuses that key, and D-2's retry window (about 3 min) is well inside 1200s: the copy is lost silently. Timeouts add a second case: if the consumer's timeout is shorter than `control`'s own request limit, a retry can hit the mutex of an attempt that later succeeded, so a mutex hit means either stored or lost. Rare (`control`'s fatalities plus exceptions run at about 1 in 100,000 requests, 7-day dashboard), but never alerted. Options: (i) `control` releases the key when the write fails; (ii) `control` reports the mutex hit distinctly (new risk 6) and the consumer counts it; (iii) stop pinning `in_time_ms` and rely only on T107's consumer dedupe. Also confirm `control`'s request limit (`request_terminate_timeout` / `max_execution_time`) so D-2's timeout can exceed it (`control` owner)
- `T307` — **Copies in `is_duplicate_click()` (T307, new risk 2).** A copy can mark a later native click in the receiving app as `duplicate_of` the copy, or the reverse. Skip dedup for copies and exclude them from the lookup, or show the collision cannot happen. Check the `session_id` path too (`control` owner)
- `T423` — **Config checksum annotation on `control`'s chart (T423).** Without one, an env-only ConfigMap edit never reaches running pods, so a key rotation needs an explicit `rollout restart` (`control` owner)
- `T410` — **Reports lose click context for copy-attributed installs (Open item 9).** Product chose to source click context from the attribution record (2026-11-06) (BigQuery/reporting owner)
- `T406` — **Reports lose click context for copy-attributed installs (Open item 9).** Product chose to source click context from the attribution record (2026-11-06) (BigQuery/reporting owner)
- `T401` — FR-018 per-consumer verification for `bbq analytics` (`ds-datascience` checked 2026-10-27, see T404) (Whoever owns `bbq analytics`)
- Copy-attributed installs can be flagged as short-TTI fraud in `tbl_fraud_tti_outliers` (T404). Product (2026-11-06): not acceptable, fix in scope (Data science)
- `T101` — ~~Consumer placement (`inboard-injector` versus `portal` or a separate service)~~ **Resolved 2026-11-09 (Kochava/docs#1954)**: two more `inboard-injector` deployments, one per outbound topic, selected by `INBOARD_INJECTOR_TYPE` (None)
- `T010` — Owner allocation for T010 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T011` — Owner allocation for T011 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T012` — Owner allocation for T012 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T013` — Owner allocation for T013 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T016` — Owner allocation for T016 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T017` — Owner allocation for T017 has low confidence (0.40); confirm manual-developer manually before dispatch. (marked done in the doc (- [x]) -- nothing to dispatch)
- `T018` — Owner allocation for T018 has low confidence (0.40); confirm manual-developer manually before dispatch. (marked done in the doc (- [x]) -- nothing to dispatch)
- `T108` — Owner allocation for T108 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T203` — Owner allocation for T203 has low confidence (0.50); confirm manual-developer manually before dispatch. (marked done in the doc (- [x]) -- nothing to dispatch)
- `T306a` — Owner allocation for T306a has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T306b` — Owner allocation for T306b has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T308` — Owner allocation for T308 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T505` — Owner allocation for T505 has low confidence (0.32); confirm coding-agent manually before dispatch. (frontend: kg-service kind=frontend)
- `T403` — Owner allocation for T403 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
- `T404` — Owner allocation for T404 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
- `T407` — Owner allocation for T407 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
- `T408` — Owner allocation for T408 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
- `T409` — Owner allocation for T409 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
- Couldn't tell the language of UNKNOWN — please confirm the owner for its tasks (repo-stack-unknown)

### Warnings

- T001: `docker/mysql` is a folder, not a file; dropped from the task's files
- T003: `links-api/docker/mysql` is a folder, not a file; dropped from the task's files
- T004: `links-api/docker/mysql` is a folder, not a file; dropped from the task's files
- T011: `links-api/cmd/links-api/handlers` is a folder, not a file; dropped from the task's files
- T016: `Kochava/integrations-testsuite` is a folder, not a file; dropped from the task's files
- T018: `/smartlinks` is a folder, not a file; dropped from the task's files
- T018: `/links` is a folder, not a file; dropped from the task's files
- T103: `math/rand` is a folder, not a file; dropped from the task's files
- T205: `control/source` is a folder, not a file; dropped from the task's files
- T306: `imp.control.kochava.com/track/impression` is a folder, not a file; dropped from the task's files
- T306: `track/impression` is a folder, not a file; dropped from the task's files
- T419: `ko-k8s-apps/event-measurement/inboard-injector-control/prod` is a folder, not a file; dropped from the task's files
- T424: `Kochava/control#638` is a folder, not a file; dropped from the task's files
- anchored 2 partial file paths to full paths from the PRD plan docs
- T006: `links-api/pkg/smartlinks/sql_smartlink.go` has no folder in the repo; check where it belongs
- T007: `links-api/pkg/smartlinks/sql_smartlink.go` has no folder in the repo; check where it belongs
- T010: `contracts/api.yaml` has no folder in the repo; check where it belongs
- T011: `contracts/api.yaml` has no folder in the repo; check where it belongs
- T012: `contracts/api.yaml` has no folder in the repo; check where it belongs
- T013: `contracts/api.yaml` has no folder in the repo; check where it belongs
- T017: `CLAUDE.md` has no folder in the repo; check where it belongs
- T018: `contracts/api.yaml` has no folder in the repo; check where it belongs
- T103: `links-inboarder/internal/traffic/clicks.go` has no folder in the repo; check where it belongs
- T103: `traffic/http_request_parser.go` has no folder in the repo; check where it belongs
- T103: `impressions.go` has no folder in the repo; check where it belongs
- T103: `clicks.go` has no folder in the repo; check where it belongs
- T107: `api-includes/confirm.class.php` has no folder in the repo; check where it belongs
- T107: `./decision-record-t412-copy-marker.md` has no folder in the repo; check where it belongs
- T108: `airflow/dags/cluster-retention.py` has no folder in the repo; check where it belongs
- T203: `sql_service_profiles.go` has no folder in the repo; check where it belongs
- T205: `./design-amendment-store-only-copy.md` has no folder in the repo; check where it belongs
- T205: `sql_service_profiles.go` has no folder in the repo; check where it belongs
- T207: `waterfall/sorter.go` has no folder in the repo; check where it belongs
- T207: `claim.go` has no folder in the repo; check where it belongs
- T207: `claim_v2_methods.go` has no folder in the repo; check where it belongs
- T306: `prod/impression-inboard-injector.yaml` has no folder in the repo; check where it belongs
- T306: `cmd/servecommand/build.go` has no folder in the repo; check where it belongs
- T306: `traffic/ingestion_mode.go` has no folder in the repo; check where it belongs
- T306: `traffic/pubsubtopic_queuer.go` has no folder in the repo; check where it belongs
- T306a: `internal/traffic/impressions.go` has no folder in the repo; check where it belongs
- T306a: `clicks.go` has no folder in the repo; check where it belongs
- T306b: `traffic/http_request_parser.go` has no folder in the repo; check where it belongs
- T308: `./design-amendment-store-only-copy.md` has no folder in the repo; check where it belongs
- T308: `filter.go` has no folder in the repo; check where it belongs
- T304: `CLAUDE.md` has no folder in the repo; check where it belongs
- T501: `EditSmartlink.vue` has no folder in the repo; check where it belongs
- T503: `CreativeSmartlinkTab.vue` has no folder in the repo; check where it belongs
- T503: `EditSmartlink.vue` has no folder in the repo; check where it belongs
- T505: `contracts/api.yaml` has no folder in the repo; check where it belongs
- T511: `Index.vue` has no folder in the repo; check where it belongs
- T511: `Tooltip.vue` has no folder in the repo; check where it belongs
- T412: `source/etc/docker-configs/nginx/conf.d/default.conf` has no folder in the repo; check where it belongs
- T412: `api-includes/tracker.class.php` has no folder in the repo; check where it belongs
- T412: `inboard-injector/internal/request/helper.go` has no folder in the repo; check where it belongs
- T412: `./decision-record-t412-copy-marker.md` has no folder in the repo; check where it belongs
- T412: `Secretfile.yaml` has no folder in the repo; check where it belongs
- T416: `./decision-record-t412-copy-marker.md` has no folder in the repo; check where it belongs
- grounding pinned to 66bc506c; knowledge graph skipped for Kochava/frontend-mos
- grounding unavailable for Kochava/UNKNOWN: GitHub tree for Kochava/UNKNOWN failed: HTTPStatusError
- T010: path not found in repo: contracts/api.yaml
- T011: path not found in repo: contracts/api.yaml
- T012: path not found in repo: contracts/api.yaml
- T013: path not found in repo: contracts/api.yaml
- T016: path not found in repo: tests
- T017: path not found in repo: CLAUDE.md
- T018: path not found in repo: contracts/api.yaml
- T103: path not found in repo: links-inboarder/internal/traffic/clicks.go
- T103: path not found in repo: traffic/http_request_parser.go
- T103: path not found in repo: impressions.go
- T103: path not found in repo: clicks.go
- T107: path not found in repo: api-includes/confirm.class.php
- T107: path not found in repo: ./decision-record-t412-copy-marker.md
- T108: path not found in repo: airflow/dags/cluster-retention.py
- T203: path not found in repo: sql_service_profiles.go
- T205: path not found in repo: ./design-amendment-store-only-copy.md
- T205: path not found in repo: sql_service_profiles.go
- T306: path not found in repo: prod/impression-inboard-injector.yaml
- T306: path not found in repo: cmd/servecommand/build.go
- T306: path not found in repo: traffic/ingestion_mode.go
- T306: path not found in repo: traffic/pubsubtopic_queuer.go
- T306a: path not found in repo: internal/traffic/impressions.go
- T306a: path not found in repo: clicks.go
- T306b: path not found in repo: traffic/http_request_parser.go
- T308: path not found in repo: filter.go
- T505: path not found in repo: contracts/api.yaml
- T412: path not found in repo: source/etc/docker-configs/nginx/conf.d/default.conf
- T412: path not found in repo: api-includes/tracker.class.php
- T412: path not found in repo: ./decision-record-t412-copy-marker.md
- T412: path not found in repo: Secretfile.yaml
- T416: path not found in repo: ./decision-record-t412-copy-marker.md
- T410: task too large (6 files (max 5)); consider splitting
- Open item T104: ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed
- Open item T106: ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed
- Open item T202: ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed
- Open item T204: ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed
- Open item T205: ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed
- Open item T207: ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed
- Open item T105: ~~Routed-only targets (amendment Open item 1)~~ **Resolved 2026-11-06 (Product)**: v1 copies only to apps with a tracker for the SmartLink. Narrows FR-004
- Open item T106: ~~Routed-only targets (amendment Open item 1)~~ **Resolved 2026-11-06 (Product)**: v1 copies only to apps with a tracker for the SmartLink. Narrows FR-004
- Open item FR-025: ~~**FR-025 placement (Open item 2).** The clicking device's ATT status is only derived inside `control`. Product chose (a), `control` applies the originating app's Privacy Profile at store time (2026-11-06)~~ **Answered by Backend 2026-11-09: (a) is not feasible — `control` has no privacy-profile access, and the restriction depends on the matched waterfall level, so it is unknowable at store time. Falls back to (b) in `watson`, per-claim, with FR-025's scope narrowed to iOS → iOS copies**
- Open item T205: ~~**FR-025 placement (Open item 2).** The clicking device's ATT status is only derived inside `control`. Product chose (a), `control` applies the originating app's Privacy Profile at store time (2026-11-06)~~ **Answered by Backend 2026-11-09: (a) is not feasible — `control` has no privacy-profile access, and the restriction depends on the matched waterfall level, so it is unknowable at store time. Falls back to (b) in `watson`, per-claim, with FR-025's scope narrowed to iOS → iOS copies**
- Open item T412: ~~Copy marker name, and whether `sanitize_meta()` keeps it (Open item 3)~~ **Resolved 2026-11-09**: `ko_xplat_origin_app`, value = originating app GUID. `sanitize_meta()` is a denylist (`click.class.php:944`), so the key survives into `clickmeta`. Two traps: an empty value is dropped (`$values_to_discard` contains `''`), and keys are compared case-folded, so the name must not fold onto `campaign_id`, `network_id`, `in_time`, `ip` or `site_id`
- Open item T201: ~~Copy marker name, and whether `sanitize_meta()` keeps it (Open item 3)~~ **Resolved 2026-11-09**: `ko_xplat_origin_app`, value = originating app GUID. `sanitize_meta()` is a denylist (`click.class.php:944`), so the key survives into `clickmeta`. Two traps: an empty value is dropped (`$values_to_discard` contains `''`), and keys are compared case-folded, so the name must not fold onto `campaign_id`, `network_id`, `in_time`, `ip` or `site_id`
- Open item T306: **Per-request ingestion mode (Open item 4, re-framed 2026-11-09).** Separability is not the question — `adsmeasurement-ingestion` already has Reconcilable/Unreconcilable/Drop (`traffic/ingestion_mode.go:15-17`), routed per `(accountGuid, mode, trafficType)` (`traffic/pubsubtopic_queuer.go:46`). But mode resolves per **account** (`pubsubtopic/infraclienttopic/getter.go:62`, per-account helm releases) and Unreconcilable is the verification-**failure** bucket (`trafficverificationapi/verifier.go:81`). Ask: can mode be set per request instead?
- Open item v2: **Per-request ingestion mode (Open item 4, re-framed 2026-11-09).** Separability is not the question — `adsmeasurement-ingestion` already has Reconcilable/Unreconcilable/Drop (`traffic/ingestion_mode.go:15-17`), routed per `(accountGuid, mode, trafficType)` (`traffic/pubsubtopic_queuer.go:46`). But mode resolves per **account** (`pubsubtopic/infraclienttopic/getter.go:62`, per-account helm releases) and Unreconcilable is the verification-**failure** bucket (`trafficverificationapi/verifier.go:81`). Ask: can mode be set per request instead?
- Open item v1: **Per-request ingestion mode (Open item 4, re-framed 2026-11-09).** Separability is not the question — `adsmeasurement-ingestion` already has Reconcilable/Unreconcilable/Drop (`traffic/ingestion_mode.go:15-17`), routed per `(accountGuid, mode, trafficType)` (`traffic/pubsubtopic_queuer.go:46`). But mode resolves per **account** (`pubsubtopic/infraclienttopic/getter.go:62`, per-account helm releases) and Unreconcilable is the verification-**failure** bucket (`trafficverificationapi/verifier.go:81`). Ask: can mode be set per request instead?
- Open item T306: **No CODEOWNERS for `adsmeasurement-ingestion`**, nor for `adsmeasurement/` in `ko-k8s-apps`. By commit history the de facto owner is Carter Currin (70 commits in the repo; 93 in `ko-k8s-apps/adsmeasurement/` in the last year); most recent repo committers are Cornel Ghiban, Adrian Landman and Jason Catmull
- Open item: Value sizing: how many installs could match via cross-device IP/partial-IP steps (Open item 5)
- Open item T103: Originating-platform hint on the copy for future journey reporting (Open item 6)
- Open item: ~~FR-015 / D-4 (Open item 7)~~ **Accepted 2026-11-06 (Product)**: D-4 = 0, "no re-evaluation, consistent with native". FR-015's Gherkin updated (T417)
- Open item T413: ~~T413's cache TTL deviation from FR-009/FR-010~~ **Resolved 2026-11-06 (Product)**: invalidate on write, 30s TTL backstop (60s cap), kill lever never cached
- Open item T414: D-2's exact cross-cluster propagation SLA and retry-count numbers. Product will not set them (2026-11-06): engineering proposes them from `control` telemetry and brings them back to Product, keeping the gap small because it bounds conversions outside FR-015
- Open item T114: D-2's exact cross-cluster propagation SLA and retry-count numbers. Product will not set them (2026-11-06): engineering proposes them from `control` telemetry and brings them back to Product, keeping the gap small because it bounds conversions outside FR-015
- Open item T107: ~~Idempotency beyond `control`'s 1200s click mutex, including the no-dedup case when memcache is unavailable~~ **Resolved 2026-11-09**: consumer-side dedupe on `(ko_click_id, received, target_app_id)`, no durable check in `control`, `in_time_ms` pinned per T422
- Open item T414: ~~Idempotency beyond `control`'s 1200s click mutex, including the no-dedup case when memcache is unavailable~~ **Resolved 2026-11-09**: consumer-side dedupe on `(ko_click_id, received, target_app_id)`, no durable check in `control`, `in_time_ms` pinned per T422
- Open item T418: ~~Whether authenticated copies skip the receiving tracker's network click-signature check (`click.php:164`)~~ **Resolved 2026-11-09: no.** Replaced by T420 + T421. T420 found 0 affected trackers on 2026-11-10
- Open item T412: **Path from the consumer to `control` (T419).** The public `control.kochava.com` is the legacy inboarder edge, which queues requests: it very likely loses the signature headers and returns only its own 200 (finding 2026-11-19). Proposed: option A, run the consumer in TierPoint and send to a `control` pool's in-cluster Service (precedent: `event-inboard-injector-control`). Open: confirm the edge is off the table, choose A or B, and pick the target pool (`vip` or `primary`) and confirm its capacity. Also confirm which cluster serves `v1/cpi/click`: `control`'s Exceptions panel is labelled `encrypted-measurement-cluster`, the other panels `ko-p-tierpoint-observant-octopus`, and option A needs the consumer in the target pool's cluster
- Open item T305: **Path from the consumer to `control` (T419).** The public `control.kochava.com` is the legacy inboarder edge, which queues requests: it very likely loses the signature headers and returns only its own 200 (finding 2026-11-19). Proposed: option A, run the consumer in TierPoint and send to a `control` pool's in-cluster Service (precedent: `event-inboard-injector-control`). Open: confirm the edge is off the table, choose A or B, and pick the target pool (`vip` or `primary`) and confirm its capacity. Also confirm which cluster serves `v1/cpi/click`: `control`'s Exceptions panel is labelled `encrypted-measurement-cluster`, the other panels `ko-p-tierpoint-observant-octopus`, and option A needs the consumer in the target pool's cluster
- Open item T416: **Path from the consumer to `control` (T419).** The public `control.kochava.com` is the legacy inboarder edge, which queues requests: it very likely loses the signature headers and returns only its own 200 (finding 2026-11-19). Proposed: option A, run the consumer in TierPoint and send to a `control` pool's in-cluster Service (precedent: `event-inboard-injector-control`). Open: confirm the edge is off the table, choose A or B, and pick the target pool (`vip` or `primary`) and confirm its capacity. Also confirm which cluster serves `v1/cpi/click`: `control`'s Exceptions panel is labelled `encrypted-measurement-cluster`, the other panels `ko-p-tierpoint-observant-octopus`, and option A needs the consumer in the target pool's cluster
- Open item T414: **How `control` reports a rejected copy (new risk 6).** `click.php:61-62` always ends with HTTP 200 and `{"success":true}`, including the ATT/FAA rejection (`click.php:476`) and the click-mutex return (`click.php:551`). A mutex hit means nothing was stored by that request, not that the click is already stored: the counter is incremented before the write (`click.class.php:779-810`). Today's callers never read the body (`inboard-injector` acts only on non-200, `links-inboarder` requires exactly 200). **Proposed (2026-11-20):** distinct status codes, returned only when the authenticated marker is present, so native traffic is unchanged: `200` stored, `409` mutex hit, `422` deterministic rejection (ATT/FAA, invalid request, bad signature), `5xx` transient. Status codes work with the retry library the consumer inherits from `inboard-injector`, which retries any non-200; T414 must map `409` and `422` to no-retry. A body field or header would need parsing added to the consumer
- Open item FR-011: **How `control` reports a rejected copy (new risk 6).** `click.php:61-62` always ends with HTTP 200 and `{"success":true}`, including the ATT/FAA rejection (`click.php:476`) and the click-mutex return (`click.php:551`). A mutex hit means nothing was stored by that request, not that the click is already stored: the counter is incremented before the write (`click.class.php:779-810`). Today's callers never read the body (`inboard-injector` acts only on non-200, `links-inboarder` requires exactly 200). **Proposed (2026-11-20):** distinct status codes, returned only when the authenticated marker is present, so native traffic is unchanged: `200` stored, `409` mutex hit, `422` deterministic rejection (ATT/FAA, invalid request, bad signature), `5xx` transient. Status codes work with the retry library the consumer inherits from `inboard-injector`, which retries any non-200; T414 must map `409` and `422` to no-retry. A body field or header would need parsing added to the consumer
- Open item T309: **How `control` reports a rejected copy (new risk 6).** `click.php:61-62` always ends with HTTP 200 and `{"success":true}`, including the ATT/FAA rejection (`click.php:476`) and the click-mutex return (`click.php:551`). A mutex hit means nothing was stored by that request, not that the click is already stored: the counter is incremented before the write (`click.class.php:779-810`). Today's callers never read the body (`inboard-injector` acts only on non-200, `links-inboarder` requires exactly 200). **Proposed (2026-11-20):** distinct status codes, returned only when the authenticated marker is present, so native traffic is unchanged: `200` stored, `409` mutex hit, `422` deterministic rejection (ATT/FAA, invalid request, bad signature), `5xx` transient. Status codes work with the retry library the consumer inherits from `inboard-injector`, which retries any non-200; T414 must map `409` and `422` to no-retry. A body field or header would need parsing added to the consumer
- Open item T419: **How `control` reports a rejected copy (new risk 6).** `click.php:61-62` always ends with HTTP 200 and `{"success":true}`, including the ATT/FAA rejection (`click.php:476`) and the click-mutex return (`click.php:551`). A mutex hit means nothing was stored by that request, not that the click is already stored: the counter is incremented before the write (`click.class.php:779-810`). Today's callers never read the body (`inboard-injector` acts only on non-200, `links-inboarder` requires exactly 200). **Proposed (2026-11-20):** distinct status codes, returned only when the authenticated marker is present, so native traffic is unchanged: `200` stored, `409` mutex hit, `422` deterministic rejection (ATT/FAA, invalid request, bad signature), `5xx` transient. Status codes work with the retry library the consumer inherits from `inboard-injector`, which retries any non-200; T414 must map `409` and `422` to no-retry. A body field or header would need parsing added to the consumer
- Open item T422: **The click mutex can lose a copy (T422, found 2026-11-20).** The mutex counter is incremented before the click is written (`click.class.php:779-810`). If the first attempt fails after the increment (DB error, exception, 5xx), every request with the same key gets HTTP 200 and stores nothing for 1200s. T422 pins `in_time_ms`, so every retry reuses that key, and D-2's retry window (about 3 min) is well inside 1200s: the copy is lost silently. Timeouts add a second case: if the consumer's timeout is shorter than `control`'s own request limit, a retry can hit the mutex of an attempt that later succeeded, so a mutex hit means either stored or lost. Rare (`control`'s fatalities plus exceptions run at about 1 in 100,000 requests, 7-day dashboard), but never alerted. Options: (i) `control` releases the key when the write fails; (ii) `control` reports the mutex hit distinctly (new risk 6) and the consumer counts it; (iii) stop pinning `in_time_ms` and rely only on T107's consumer dedupe. Also confirm `control`'s request limit (`request_terminate_timeout` / `max_execution_time`) so D-2's timeout can exceed it
- Open item T414: **The click mutex can lose a copy (T422, found 2026-11-20).** The mutex counter is incremented before the click is written (`click.class.php:779-810`). If the first attempt fails after the increment (DB error, exception, 5xx), every request with the same key gets HTTP 200 and stores nothing for 1200s. T422 pins `in_time_ms`, so every retry reuses that key, and D-2's retry window (about 3 min) is well inside 1200s: the copy is lost silently. Timeouts add a second case: if the consumer's timeout is shorter than `control`'s own request limit, a retry can hit the mutex of an attempt that later succeeded, so a mutex hit means either stored or lost. Rare (`control`'s fatalities plus exceptions run at about 1 in 100,000 requests, 7-day dashboard), but never alerted. Options: (i) `control` releases the key when the write fails; (ii) `control` reports the mutex hit distinctly (new risk 6) and the consumer counts it; (iii) stop pinning `in_time_ms` and rely only on T107's consumer dedupe. Also confirm `control`'s request limit (`request_terminate_timeout` / `max_execution_time`) so D-2's timeout can exceed it
- Open item T307: **Copies in `is_duplicate_click()` (T307, new risk 2).** A copy can mark a later native click in the receiving app as `duplicate_of` the copy, or the reverse. Skip dedup for copies and exclude them from the lookup, or show the collision cannot happen. Check the `session_id` path too
- Open item T423: **Config checksum annotation on `control`'s chart (T423).** Without one, an env-only ConfigMap edit never reaches running pods, so a key rotation needs an explicit `rollout restart`
- Open item T410: **Reports lose click context for copy-attributed installs (Open item 9).** Product chose to source click context from the attribution record (2026-11-06)
- Open item T406: **Reports lose click context for copy-attributed installs (Open item 9).** Product chose to source click context from the attribution record (2026-11-06)
- Open item T401: FR-018 per-consumer verification for `bbq analytics` (`ds-datascience` checked 2026-10-27, see T404)
- Open item: Copy-attributed installs can be flagged as short-TTI fraud in `tbl_fraud_tti_outliers` (T404). Product (2026-11-06): not acceptable, fix in scope
- Open item T101: ~~Consumer placement (`inboard-injector` versus `portal` or a separate service)~~ **Resolved 2026-11-09 (Kochava/docs#1954)**: two more `inboard-injector` deployments, one per outbound topic, selected by `INBOARD_INJECTOR_TYPE`

---
> Generated by: taskmatrix 0.1.0
