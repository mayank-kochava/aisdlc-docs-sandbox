# TG1: Run tests & validate build

## In short

Run the full build and tests for Kochava/control with every task above merged.

🟢 Clear

## Overview

| Field | Value |
|---|---|
| Task ID | TG1 |
| Repo | Kochava/control |
| Phase | Phase 2 |
| User Story | N/A |
| Parallel | No |
| Status | New |
| Owner | Test/Change Agent |

## Context

Run the full build and tests for Kochava/control with every task above merged. Do not edit source.

This task is part of PRD 082 slice: constant-time click signature compare in control (dry run).

## Repository: Kochava/control
**Technology**: PHP

#### T424 — Compare click signatures with `hash_equals` in `clickIsValid`
In `clickIsValid` (`source/var/www/v1/cpi/click.php`), the click signature check compares the signature from the query string with the calculated one using `!==`. Switch it to `hash_equals` (it appears nowhere in `control` today). The PRD cites `click.php:671`; on `main` today the comparison sits near line 785. Scope: that one comparison only. Leave the log statement that follows it untouched, it is a separate change. Acceptance: the comparison uses `hash_equals`, a missing or non-string `signature` value is treated as an invalid signature and does not throw, the file passes `php -l`, and the diff touches only `click.php` (plus a test if the repo has a click signature test to extend).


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
- T424 - Compare click signatures with hash_equals in clickIsValid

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

**Parent Task:** PRD 082 slice: constant-time click signature compare in control (dry run) — Kochava/control (2 tasks · 1 PR)
**PRD:** local/082-markdown