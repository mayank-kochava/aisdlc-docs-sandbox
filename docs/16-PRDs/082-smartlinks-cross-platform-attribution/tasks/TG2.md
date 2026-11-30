# TG2: Run tests & validate build

## In short

Run the full build and tests for Kochava/frontend-mos with every task above merged.

🟢 Clear

## Overview

| Field | Value |
|---|---|
| Task ID | TG2 |
| Repo | Kochava/frontend-mos |
| Phase | Phase 8 |
| User Story | N/A |
| Parallel | No |
| Status | New |
| Owner | Test/Change Agent |

## Context

Run the full build and tests for Kochava/frontend-mos with every task above merged. Do not edit source.

This task is part of Smartlinks Cross Platform Attribution.

## Implementation Guide

1. Implement: Run tests & validate build
2. Add or update the tests listed under Files to Modify
3. Run `{vitest}`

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
- T501 - Confirm EditSmartlink.vue's General tab (packages/advertiser/src/views/Links/Smartlinks/components/EditSmartlink.vue…
- T502 - Confirm the SmartLinks list expanded-row view (packages/advertiser/src/views/Links/Smartlinks/Index.vue…
- T507 - Implement the save-failure error state per the confirmed mock artboard ("Edit SmartLink — save confirmation / error…
- T509 - Design and build the disabled-toggle-with-explanation state for SmartLinks with an orphaned app-group reference (per…
- T510 - Unit/component tests for the disabled-toggle-with-explanation rendering against fixture data with app_group_valid: false
- T511 - Add a "Cross-platform attribution" label/value pair with the mock's info tooltip to the expanded-row view (Index.vue)…
- T512 - Update frontend-mos's CLAUDE.md noting the new toggle, its two UI surfaces (SmartLink editor, list-row display), and…
- T513 - Confirm with Product/design whether the save-failure banner copy and the disabled-toggle explanation text (T509) are…

**Blocks:**
- none

## Testing Notes

```bash
{vitest}
```

## Reviewer Notes

Add suggestions here or as Asana comments; tell the agent in the Slack thread and it will apply them.

Coding agent: one PR per repo — include all `Kochava/frontend-mos` tasks in one PR on branch `impl/prd082-frontend`.

---

**Parent Task:** Smartlinks Cross Platform Attribution — Kochava/frontend-mos (14 tasks · 1 PR)
**PRD:** docs/16-PRDs/082-smartlinks-cross-platform-attribution