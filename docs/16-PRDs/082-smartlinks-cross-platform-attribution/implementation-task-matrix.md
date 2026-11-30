Approving locks the requirements and your decisions. Tasks are a guide; code questions go to the coding agent.

> Plan of record, not execution order: the coding agent works one repo at a time from the requirements and the approved decisions, and links its PR on the repo epic.

---
id: implementation-task-matrix
title: Implementation Task Matrix
---

## Implementation Task Matrix — wi_prd082_c867e1

**Matrix ID:** `wi_prd082_c867e1-r1` · **Generated:** 2026-11-30T13:30:59.575289+00:00 · **Source:** `tasks` · **Verdict:** **READY with 101 warnings**

### Summary

| Metric | Value |
| :--- | :--- |
| Tasks total | 84 |
| AI-allocated | 63 |
| Manual-allocated | 21 |
| Waves | 13 |
| Conflicts | 5 |
| Requirements uncovered | 0 |
| Low-confidence allocations (<0.6) | 35 |

### Wave 0

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T001 | Confirm migration tooling/conventions used for existing `kochava_links` schema… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T002 | Confirm `links-api`'s existing DB connection config (`cmd/links-api/config.go`)… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T003 | Create `cross_platform_attribution_settings` table migration in `links-api/dock… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T101 | Confirm with the `inboard-injector` owners that the fan-out consumer is a new m… | Kochava/inboard-injector | coding-agent | ai | 0.12 | planned |
| T102 | Confirm a new subscription on `links-inboarder`'s outbound Pub/Sub topic (the s… | Kochava/inboard-injector | coding-agent | ai | 0.32 | planned |
| T103 | Confirm `ko_click_id` is the engagement identity | Kochava/inboard-injector | coding-agent | ai | 0.12 | planned |
| T201 | Implement `Matched To` attribution-type tagging (`cross_device_click` / `cross_… | Kochava/watson | coding-agent | ai | 0.60 | planned |
| T203 | Confirm which `privacy-profiles` data (types, fields) FR-025's stripping logic… | Kochava/watson | coding-agent | ai | 0.80 | planned |
| T305 | In `source/var/www/v1/cpi/click.php`, when an authenticated copy marker is pres… | Kochava/control | coding-agent | ai | 0.80 | planned |
| T412 | Consumer + `control` | UNKNOWN | manual-developer | manual | 0.10 | planned |
| T501 | Confirm `EditSmartlink.vue`'s General tab (`packages/advertiser/src/views/Links… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| T502 | Confirm the SmartLinks list expanded-row view (`packages/advertiser/src/views/L… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |

### Wave 1

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T004 | Create `toggle_audit_log` table migration in `links-api/docker/mysql/` per `dat… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T105 | Implement the app-group-membership lookup in the consumer (query `links-api`'s… | Kochava/inboard-injector | coding-agent | ai | 0.60 | planned |
| T110 | Unit tests for idempotent redelivery using fixture Pub/Sub messages with a dupl… | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T111 | Verification script or test that compares the retention purge horizon against t… | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T112a | Regression test (added 2026-09-16, see `design-review.md` §4): toggle-Off laten… | Kochava/inboard-injector | coding-agent | ai | 0.32 | planned |
| T113 | Update the consumer repository's CLAUDE.md noting the new fan-out mode, the cop… | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T115 | Replaces T303 | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T204 | Verify and, if necessary, explicitly test that no claim-lock mechanism exists o… | Kochava/watson | coding-agent | ai | 0.60 | planned |
| T208 | Integration test: one original engagement, two receiving apps, both independent… | Kochava/watson | coding-agent | ai | 0.80 | planned |
| T210 | Update `watson`'s CLAUDE.md noting the copy-marker tagging path and, once decid… | Kochava/watson | coding-agent | ai | 0.80 | planned |
| T306 | Same store-only handling for the impression handler behind `imp.control.kochava… | Kochava/control | coding-agent | ai | 0.12 | planned |
| T413 | Consumer | UNKNOWN | manual-developer | manual | 0.10 | planned |
| T416 | `control` + consumer | UNKNOWN | manual-developer | manual | 0.30 | planned |
| T418 | `control` | UNKNOWN | manual-developer | manual | 0.10 | planned |
| T503 | Add an `InputSwitch` (`packages/core/src/components/inputs/InputSwitch.vue`) to… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |

### Wave 2

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T005 | Implement BR-001/BR-002 validation logic (audit entry must specify exactly one… | Kochava/links-api | coding-agent | ai | 0.32 | planned |
| T106 | Implement the fan-out consumer's core loop, in this order: 1 | Kochava/inboard-injector | coding-agent | ai | 0.60 | planned |
| T112 | Integration test simulating partial delivery failure (one of N receiving apps u… | Kochava/inboard-injector | coding-agent | ai | 0.80 | planned |
| T114 | Load-test the fan-out consumer against representative click/impression volume o… | Kochava/inboard-injector | coding-agent | ai | 0.60 | planned |
| T205 | [BLOCKED — Open item 2] | Kochava/watson | coding-agent | ai | 0.20 | planned |
| T211 | File a separate ticket for the `privacy-profiles` `child`-type bug surfaced as… | Kochava/watson | coding-agent | ai | 0.32 | planned |
| T307 | Decide copy behavior in `is_duplicate_click()` (24h device + network/site/creat… | Kochava/control | coding-agent | ai | 0.80 | planned |
| T401 | Verify `bbq analytics` reads only data downstream of memorialization, so copies… | UNKNOWN | manual-developer | manual | 0.10 | planned |
| T414 | Consumer | UNKNOWN | manual-developer | manual | 0.10 | planned |
| T504 | Use the mock's confirmed default-off state (`state = { createAttrOn: false, edi… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |

### Wave 3

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T006 | Implement the app-group-validity classification query in `links-api/pkg/smartli… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T013 | Add `GET /smartlinks/{smartlink_id}/cross-platform-attribution/audit-log` handl… | Kochava/links-api | coding-agent | ai | 0.32 | planned |
| T014 | Unit tests for the write-path service covering: successful enable/disable, BR-0… | Kochava/links-api | manual-developer | manual | 1.00 | merged |
| T015 | Unit tests for the app-group-validity classification query against known-good a… | Kochava/links-api | manual-developer | manual | 1.00 | merged |
| T017 | Update `links-api`'s CLAUDE.md noting the new toggle endpoints and tables | Kochava/links-api | manual-developer | manual | 0.40 | merged |
| T107 | Settle idempotency for redelivered copies | Kochava/inboard-injector | coding-agent | ai | 0.60 | planned |
| T206 | Confirm (likely no code change needed) that a Child-Directed receiving app appl… | Kochava/watson | coding-agent | ai | 0.80 | planned |
| T209 | Unit tests for the stripping logic from T205 against ATT opt-out and non-opt-ou… | Kochava/watson | coding-agent | ai | 0.60 | planned |
| T308 | Test copies into iOS apps from non-iOS clicks: `click.php`'s ATT manufacturing… | Kochava/control | coding-agent | ai | 0.80 | planned |
| T309 | New (regeneration) | Kochava/control | coding-agent | ai | 0.80 | planned |
| T402 | Verify `util-alerting` | UNKNOWN | manual-developer | manual | 1.00 | planned |
| T415 | Consumer + config | UNKNOWN | manual-developer | manual | 0.30 | planned |
| T505 | Wire the switch to `links-api`'s toggle PUT endpoint (`contracts/api.yaml`'s `u… | Kochava/frontend-mos | coding-agent | ai | 0.32 | planned |

### Wave 4

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T007 | Extend `links-api/pkg/smartlinks/sql_smartlink.go`'s existing read path to also… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T016 | Integration test covering the full toggle lifecycle: view (Off) → enable → view… | Kochava/links-api | coding-agent | ai | 0.32 | planned |
| T018 | Add OpenAPI documentation cross-reference from `links-api`'s existing API docs… | Kochava/links-api | manual-developer | manual | 0.40 | merged |
| T108 | Verify lookback-window retention instead of building it | Kochava/inboard-injector | coding-agent | ai | 0.32 | planned |
| T207 | Differential-baseline integration test: a copy stored on the receiving app's tr… | Kochava/watson | coding-agent | ai | 0.60 | planned |
| T304 | Update `control`'s CLAUDE.md noting the copy marker, the authenticated channel,… | Kochava/control | coding-agent | ai | 0.80 | planned |
| T403 | Verify the customer dashboard (`analytics-query`/`frontend-dash`, confirmed per… | UNKNOWN | manual-developer | manual | 0.30 | planned |
| T506 | Wire the switch's initial state to `links-api`'s toggle GET endpoint on modal o… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |

### Wave 5

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T008 | Implement the toggle write-path service logic: persist state change, set `enabl… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T019 | Run the toggle-Off 1–2% latency/outcome-parity regression replay (per `eng-rese… | Kochava/links-api | coding-agent | ai | 0.32 | planned |
| T404 | Verify `ds-datascience`'s `fraud_wrapper` DAG output (`tbl_fraud_ad_stack`, `tb… | UNKNOWN | manual-developer | manual | 0.30 | planned |
| T507 | Implement the save-failure error state per the confirmed mock artboard ('Edit S… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| T508 | Add an in-flight/loading state on the switch between click and success/failure… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| T510 | Unit/component tests for the disabled-toggle-with-explanation rendering against… | Kochava/frontend-mos | coding-agent | ai | 0.32 | planned |
| T512 | Update `frontend-mos`'s CLAUDE.md noting the new toggle, its two UI surfaces (S… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| TG1 | Run tests & validate build | Kochava/control | test-change-gate | ai | 0.90 | planned |
| TG3 | Run tests & validate build | Kochava/inboard-injector | test-change-gate | ai | 0.90 | planned |
| TG5 | Run tests & validate build | Kochava/watson | test-change-gate | ai | 0.90 | planned |

### Wave 6

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T009 | Implement BR-004 validation (cannot enable when `app_group_valid = false`) in t… | Kochava/links-api | coding-agent | ai | 0.80 | planned |
| T406 | Verify distinguishability across the confirmed-in-scope reporting surfaces (Ana… | UNKNOWN | manual-developer | manual | 0.10 | planned |
| T509 | Design and build the disabled-toggle-with-explanation state for SmartLinks with… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| T511 | Add a 'Cross-platform attribution' label/value pair with the mock's info toolti… | Kochava/frontend-mos | coding-agent | ai | 0.80 | planned |
| T513 | Confirm with Product/design whether the save-failure banner copy and the disabl… | Kochava/frontend-mos | coding-agent | ai | 0.32 | planned |

### Wave 7

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T010 | Implement concurrent-edit conflict detection (optimistic locking on `updated_at… | Kochava/links-api | coding-agent | ai | 0.32 | planned |
| T410 | Inventory BigQuery queries that join installs/events to `clicks_primary`/`impre… | UNKNOWN | manual-developer | manual | 0.80 | planned |
| TG2 | Run tests & validate build | Kochava/frontend-mos | test-change-gate | ai | 0.90 | planned |

### Wave 8

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T011 | Add `GET /smartlinks/{smartlink_id}/cross-platform-attribution` handler in `lin… | Kochava/links-api | coding-agent | ai | 0.32 | planned |
| T407 | Implement the account-level kill lever as engineering-only internal tooling (co… | UNKNOWN | manual-developer | manual | 0.30 | planned |

### Wave 9

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T012 | Add `PUT /smartlinks/{smartlink_id}/cross-platform-attribution` handler, matchi… | Kochava/links-api | coding-agent | ai | 0.32 | planned |
| T408 | Implement `AdoptionTelemetryRecord` aggregation (likely a daily batch job, cons… | UNKNOWN | manual-developer | manual | 0.30 | planned |

### Wave 10

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T409 | Withhold the originating source-app's identity from a receiving app's customer-… | UNKNOWN | manual-developer | manual | 0.30 | planned |
| TG4 | Run tests & validate build | Kochava/links-api | test-change-gate | ai | 0.90 | planned |

### Wave 11

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T411 | Run the routed-only sizing query in the amendment's Open item 1 and bring the r… | UNKNOWN | manual-developer | manual | 0.30 | planned |

### Wave 12

| Task | Title | Repo | Owner | Allocation | Confidence | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T417 | New (regeneration) | UNKNOWN | manual-developer | manual | 0.10 | planned |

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
    T106["T106: Implement the fan-out consumer's core loop, in this order: 1"]
    T107["T107: Settle idempotency for redelivered copies"]
    T108["T108: Verify lookback-window retention instead of building it"]
    T110["T110: Unit tests for idempotent redelivery using fixture Pub/Sub…"]
    T111["T111: Verification script or test that compares the retention pur…"]
    T112["T112: Integration test simulating partial delivery failure (one o…"]
    T112a["T112a: Regression test (added 2026-09-16, see `design-review.md` §…"]
    T115["T115: Replaces T303"]
    T113["T113: Update the consumer repository's CLAUDE.md noting the new f…"]
    T114["T114: Load-test the fan-out consumer against representative click…"]
    T201["T201: Implement `Matched To` attribution-type tagging (`cross_dev…"]
    T203["T203: Confirm which `privacy-profiles` data (types, fields) FR-02…"]
    T204["T204: Verify and, if necessary, explicitly test that no claim-loc…"]
    T205["T205: [BLOCKED — Open item 2]"]
    T206["T206: Confirm (likely no code change needed) that a Child-Directe…"]
    T207["T207: Differential-baseline integration test: a copy stored on th…"]
    T208["T208: Integration test: one original engagement, two receiving ap…"]
    T209["T209: Unit tests for the stripping logic from T205 against ATT op…"]
    T210["T210: Update `watson`'s CLAUDE.md noting the copy-marker tagging…"]
    T211["T211: File a separate ticket for the `privacy-profiles` `child`-t…"]
    T305["T305: In `source/var/www/v1/cpi/click.php`, when an authenticated…"]
    T306["T306: Same store-only handling for the impression handler behind…"]
    T307["T307: Decide copy behavior in `is_duplicate_click()` (24h device…"]
    T308["T308: Test copies into iOS apps from non-iOS clicks: `click.php`'…"]
    T309["T309: New (regeneration)"]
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
    T412["T412: Consumer + `control`"]
    T413["T413: Consumer"]
    T414["T414: Consumer"]
    T415["T415: Consumer + config"]
    T416["T416: `control` + consumer"]
    T418["T418: `control`"]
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
    T417["T417: New (regeneration)"]
    TG1["TG1: Run tests & validate build"]
    TG2["TG2: Run tests & validate build"]
    TG3["TG3: Run tests & validate build"]
    TG4["TG4: Run tests & validate build"]
    TG5["TG5: Run tests & validate build"]
    T003 --> T004
    T004 --> T005
    T003 --> T005
    T005 --> T006
    T005 --> T007
    T007 --> T008
    T008 --> T009
    T009 --> T010
    T010 --> T011
    T011 --> T012
    T005 --> T013
    T005 --> T014
    T005 --> T015
    T015 --> T016
    T005 --> T017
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
    T205 --> T209
    T203 --> T210
    T210 --> T211
    T305 --> T306
    T306 --> T307
    T307 --> T308
    T307 --> T309
    T309 --> T304
    T503 --> T504
    T504 --> T505
    T505 --> T506
    T506 --> T507
    T506 --> T508
    T501 --> T508
    T508 --> T509
    T506 --> T510
    T501 --> T510
    T506 --> T511
    T506 --> T512
    T506 --> T513
    T501 --> T513
    T412 --> T413
    T413 --> T414
    T414 --> T415
    T412 --> T416
    T412 --> T418
    T418 --> T401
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
    T304 --> TG1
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
    T001 --> TG4
    T002 --> TG4
    T006 --> TG4
    T012 --> TG4
    T013 --> TG4
    T014 --> TG4
    T016 --> TG4
    T017 --> TG4
    T019 --> TG4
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
| 3 | `pkg/smartlinks/sql_smartlink.go` | T006, T007 | T007 moved to wave 4 (file conflict with T006 in wave 3) |
| 3 | `contracts/api.yaml` | T013, T018 | T018 moved to wave 4 (file conflict with T013 in wave 3) |
| 5 | `packages/core/src/components/inputs/InputSwitch.vue` | T508, T511 | T511 moved to wave 6 (file conflict with T508 in wave 5) |
| 5 | `eng-context-frontend.md` | T510, T513 | T513 moved to wave 6 (file conflict with T510 in wave 5) |

### Open Questions

- `T104` — ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed (None)
- `T106` — ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed (None)
- `T202` — ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed (None)
- `T204` — ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed (None)
- `T205` — ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed (None)
- `T207` — ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed (None)
- `T105` — **Routed-only targets (amendment Open item 1).** Copy only to apps with a route on the SmartLink, or create receive-only trackers for the rest. Narrows FR-004. Receive-only trackers would surface in Campaign Manager and `links-api` would never maintain them (Product (Ramesh), informed by T411)
- `T106` — **Routed-only targets (amendment Open item 1).** Copy only to apps with a route on the SmartLink, or create receive-only trackers for the rest. Narrows FR-004. Receive-only trackers would surface in Campaign Manager and `links-api` would never maintain them (Product (Ramesh), informed by T411)
- `T205` — **FR-025 placement (Open item 2).** The clicking device's ATT status is only derived inside `control` (Backend + Product)
- `T209` — **FR-025 placement (Open item 2).** The clicking device's ATT status is only derived inside `control` (Backend + Product)
- `T412` — Copy marker name, and whether `sanitize_meta()` keeps it (Open item 3) (`control` owner)
- `T201` — Copy marker name, and whether `sanitize_meta()` keeps it (Open item 3) (`control` owner)
- `T412` — Copy marker name, and whether `sanitize_meta()` keeps it (Open item 3) (`control` owner)
- `T306` — Impression handler separability (Open item 4). Impressions go to `adsmeasurement-ingestion`, not `control`, and carry no `ko_click_id` (T103) (`adsmeasurement-ingestion` owner)
- Value sizing: how many installs could match via cross-device IP/partial-IP steps (Open item 5) (Data)
- `T103` — Originating-platform hint on the copy for future journey reporting (Open item 6) (Backend)
- `FR-015` — **FR-015 / D-4 (Open item 7).** The amendment proposes D-4 = 0 and "no re-evaluation, consistent with native". FR-015's Gherkin still promises re-evaluation (Product (Ramesh))
- `T417` — **FR-015 / D-4 (Open item 7).** The amendment proposes D-4 = 0 and "no re-evaluation, consistent with native". FR-015's Gherkin still promises re-evaluation (Product (Ramesh))
- `T413` — T413's cache TTL deviation from FR-009/FR-010, if the cache is not invalidated on write (Product)
- `T414` — D-2's exact cross-cluster propagation SLA and retry-count numbers (Whoever designs the fan-out mechanism, informed by Product's confirmed seconds-scale direction)
- `T114` — D-2's exact cross-cluster propagation SLA and retry-count numbers (Whoever designs the fan-out mechanism, informed by Product's confirmed seconds-scale direction)
- `T107` — Idempotency beyond `control`'s 1200s click mutex, including the no-dedup case when memcache is unavailable (`control` owner)
- `T414` — Idempotency beyond `control`'s 1200s click mutex, including the no-dedup case when memcache is unavailable (`control` owner)
- `T418` — Whether authenticated copies skip the receiving tracker's network click-signature check (`click.php:164`) (`control` owner)
- `T410` — **Reports lose click context for copy-attributed installs (Open item 9).** Publish copies to BigQuery as a flagged row type that volume counts ignore, source click context from the attribution record, or accept blank click columns (Product + BigQuery/reporting owner)
- `T406` — **Reports lose click context for copy-attributed installs (Open item 9).** Publish copies to BigQuery as a flagged row type that volume counts ignore, source click context from the attribution record, or accept blank click columns (Product + BigQuery/reporting owner)
- `T401` — FR-018 per-consumer verification for `bbq analytics` (`ds-datascience` checked 2026-10-27, see T404) (Whoever owns `bbq analytics`)
- Copy-attributed installs can be flagged as short-TTI fraud in `tbl_fraud_tti_outliers` (T404) (Product + data science)
- `T101` — Consumer placement (`inboard-injector` versus `portal` or a separate service) (`inboard-injector` owners)
- `T005` — Owner allocation for T005 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T010` — Owner allocation for T010 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T011` — Owner allocation for T011 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T012` — Owner allocation for T012 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T013` — Owner allocation for T013 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T016` — Owner allocation for T016 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T017` — Owner allocation for T017 has low confidence (0.40); confirm manual-developer manually before dispatch. (marked done in the doc (- [x]) -- nothing to dispatch)
- `T018` — Owner allocation for T018 has low confidence (0.40); confirm manual-developer manually before dispatch. (marked done in the doc (- [x]) -- nothing to dispatch)
- `T019` — Owner allocation for T019 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T102` — Owner allocation for T102 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T108` — Owner allocation for T108 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T112a` — Owner allocation for T112a has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T211` — Owner allocation for T211 has low confidence (0.32); confirm coding-agent manually before dispatch. (backend: kg-service kind=backend)
- `T505` — Owner allocation for T505 has low confidence (0.32); confirm coding-agent manually before dispatch. (frontend: kg-service kind=frontend)
- `T510` — Owner allocation for T510 has low confidence (0.32); confirm coding-agent manually before dispatch. (frontend: kg-service kind=frontend)
- `T513` — Owner allocation for T513 has low confidence (0.32); confirm coding-agent manually before dispatch. (frontend: kg-service kind=frontend)
- `T415` — Owner allocation for T415 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
- `T416` — Owner allocation for T416 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
- `T403` — Owner allocation for T403 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
- `T404` — Owner allocation for T404 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
- `T407` — Owner allocation for T407 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
- `T408` — Owner allocation for T408 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
- `T409` — Owner allocation for T409 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
- `T411` — Owner allocation for T411 has low confidence (0.30); confirm manual-developer manually before dispatch. (Couldn't tell the repo's language — please confirm the owner)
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
- T306: `imp.control.kochava.com/track/impression` is a folder, not a file; dropped from the task's files
- anchored 1 partial file path to full paths from the PRD plan docs
- T003: `data-model.md` has no folder in the repo; check where it belongs
- T004: `data-model.md` has no folder in the repo; check where it belongs
- T005: `data-model.md` has no folder in the repo; check where it belongs
- T006: `links-api/pkg/smartlinks/sql_smartlink.go` has no folder in the repo; check where it belongs
- T007: `links-api/pkg/smartlinks/sql_smartlink.go` has no folder in the repo; check where it belongs
- T010: `contracts/api.yaml` has no folder in the repo; check where it belongs
- T011: `contracts/api.yaml` has no folder in the repo; check where it belongs
- T012: `contracts/api.yaml` has no folder in the repo; check where it belongs
- T013: `contracts/api.yaml` has no folder in the repo; check where it belongs
- T016: `eng-plan.md` has no folder in the repo; check where it belongs
- T017: `CLAUDE.md` has no folder in the repo; check where it belongs
- T018: `contracts/api.yaml` has no folder in the repo; check where it belongs
- T019: `eng-research.md` has no folder in the repo; check where it belongs
- T101: `eng-plan.md` has no folder in the repo; check where it belongs
- T102: `design-review.md` has no folder in the repo; check where it belongs
- T103: `links-inboarder/internal/traffic/clicks.go` has no folder in the repo; check where it belongs
- T103: `impressions.go` has no folder in the repo; check where it belongs
- T103: `clicks.go` has no folder in the repo; check where it belongs
- T106: `design-review.md` has no folder in the repo; check where it belongs
- T108: `airflow/dags/cluster-retention.py` has no folder in the repo; check where it belongs
- T112a: `design-review.md` has no folder in the repo; check where it belongs
- T205: `control/Sanitizer.php` has no folder in the repo; check where it belongs
- T207: `waterfall/sorter.go` has no folder in the repo; check where it belongs
- T207: `claim.go` has no folder in the repo; check where it belongs
- T207: `claim_v2_methods.go` has no folder in the repo; check where it belongs
- T211: `eng-plan.md` has no folder in the repo; check where it belongs
- T306: `prod/impression-inboard-injector.yaml` has no folder in the repo; check where it belongs
- T304: `CLAUDE.md` has no folder in the repo; check where it belongs
- T501: `eng-context-frontend.md` has no folder in the repo; check where it belongs
- T501: `EditSmartlink.vue` has no folder in the repo; check where it belongs
- T503: `CreativeSmartlinkTab.vue` has no folder in the repo; check where it belongs
- T503: `EditSmartlink.vue` has no folder in the repo; check where it belongs
- T505: `contracts/api.yaml` has no folder in the repo; check where it belongs
- T508: `eng-context-frontend.md` has no folder in the repo; check where it belongs
- T510: `eng-context-frontend.md` has no folder in the repo; check where it belongs
- T511: `Index.vue` has no folder in the repo; check where it belongs
- T511: `Tooltip.vue` has no folder in the repo; check where it belongs
- T513: `eng-context-frontend.md` has no folder in the repo; check where it belongs
- grounding pinned to 66bc506c; knowledge graph skipped for Kochava/frontend-mos
- grounding unavailable for Kochava/UNKNOWN: GitHub tree for Kochava/UNKNOWN failed: HTTPStatusError
- T005: path not found in repo: data-model.md
- T010: path not found in repo: contracts/api.yaml
- T011: path not found in repo: contracts/api.yaml
- T012: path not found in repo: contracts/api.yaml
- T013: path not found in repo: contracts/api.yaml
- T016: path not found in repo: tests
- T016: path not found in repo: eng-plan.md
- T017: path not found in repo: CLAUDE.md
- T018: path not found in repo: contracts/api.yaml
- T019: path not found in repo: eng-research.md
- T101: path not found in repo: eng-plan.md
- T102: path not found in repo: design-review.md
- T103: path not found in repo: links-inboarder/internal/traffic/clicks.go
- T103: path not found in repo: impressions.go
- T103: path not found in repo: clicks.go
- T108: path not found in repo: airflow/dags/cluster-retention.py
- T112a: path not found in repo: design-review.md
- T205: path not found in repo: control/Sanitizer.php
- T211: path not found in repo: eng-plan.md
- T306: path not found in repo: prod/impression-inboard-injector.yaml
- T505: path not found in repo: contracts/api.yaml
- T510: path not found in repo: eng-context-frontend.md
- T513: path not found in repo: eng-context-frontend.md
- Open item T104: ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed
- Open item T106: ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed
- Open item T202: ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed
- Open item T204: ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed
- Open item T205: ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed
- Open item T207: ~~How `watson` will accept a cross-cluster-originated candidate engagement~~ **Resolved by the amendment**: copies use the receiving app's own tracker, so no new mechanism is needed
- Open item T105: **Routed-only targets (amendment Open item 1).** Copy only to apps with a route on the SmartLink, or create receive-only trackers for the rest. Narrows FR-004. Receive-only trackers would surface in Campaign Manager and `links-api` would never maintain them
- Open item T106: **Routed-only targets (amendment Open item 1).** Copy only to apps with a route on the SmartLink, or create receive-only trackers for the rest. Narrows FR-004. Receive-only trackers would surface in Campaign Manager and `links-api` would never maintain them
- Open item T205: **FR-025 placement (Open item 2).** The clicking device's ATT status is only derived inside `control`
- Open item T209: **FR-025 placement (Open item 2).** The clicking device's ATT status is only derived inside `control`
- Open item T412: Copy marker name, and whether `sanitize_meta()` keeps it (Open item 3)
- Open item T201: Copy marker name, and whether `sanitize_meta()` keeps it (Open item 3)
- Open item T306: Impression handler separability (Open item 4). Impressions go to `adsmeasurement-ingestion`, not `control`, and carry no `ko_click_id` (T103)
- Open item: Value sizing: how many installs could match via cross-device IP/partial-IP steps (Open item 5)
- Open item T103: Originating-platform hint on the copy for future journey reporting (Open item 6)
- Open item FR-015: **FR-015 / D-4 (Open item 7).** The amendment proposes D-4 = 0 and "no re-evaluation, consistent with native". FR-015's Gherkin still promises re-evaluation
- Open item T417: **FR-015 / D-4 (Open item 7).** The amendment proposes D-4 = 0 and "no re-evaluation, consistent with native". FR-015's Gherkin still promises re-evaluation
- Open item T413: T413's cache TTL deviation from FR-009/FR-010, if the cache is not invalidated on write
- Open item T414: D-2's exact cross-cluster propagation SLA and retry-count numbers
- Open item T114: D-2's exact cross-cluster propagation SLA and retry-count numbers
- Open item T107: Idempotency beyond `control`'s 1200s click mutex, including the no-dedup case when memcache is unavailable
- Open item T414: Idempotency beyond `control`'s 1200s click mutex, including the no-dedup case when memcache is unavailable
- Open item T418: Whether authenticated copies skip the receiving tracker's network click-signature check (`click.php:164`)
- Open item T410: **Reports lose click context for copy-attributed installs (Open item 9).** Publish copies to BigQuery as a flagged row type that volume counts ignore, source click context from the attribution record, or accept blank click columns
- Open item T406: **Reports lose click context for copy-attributed installs (Open item 9).** Publish copies to BigQuery as a flagged row type that volume counts ignore, source click context from the attribution record, or accept blank click columns
- Open item T401: FR-018 per-consumer verification for `bbq analytics` (`ds-datascience` checked 2026-10-27, see T404)
- Open item: Copy-attributed installs can be flagged as short-TTI fraud in `tbl_fraud_tti_outliers` (T404)
- Open item T101: Consumer placement (`inboard-injector` versus `portal` or a separate service)

---
> Generated by: taskmatrix 0.1.0
