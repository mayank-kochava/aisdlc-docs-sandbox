# TG1: Run tests & validate build

## In short

Run the full build and tests for Kochava/ko-k8s-apps with every task above merged.

🟢 Clear

## Overview

| Field | Value |
|---|---|
| Task ID | TG1 |
| Repo | Kochava/ko-k8s-apps |
| Phase | Phase 2 |
| User Story | N/A |
| Parallel | No |
| Status | New |
| Owner | Test/Change Agent |

## Context

Run the full build and tests for Kochava/ko-k8s-apps with every task above merged. Do not edit source.

This task is part of Synthetic slice (synthetic): add a part-of label to the n8n ServiceAccount (dry run).

## Repository: Kochava/ko-k8s-apps
**Technology**: Kubernetes manifests (kustomize), YAML


## Implementation Guide

1. Implement: Run tests & validate build
2. Add or update the tests listed under Files to Modify
3. Run `for f in {files}; do case $f in */templates/*|templates/*) ;; *.yaml|*.yml) grep -q '{{' $f || python3 -c 'import sys,yaml; list(yaml.safe_load_all(open(sys.argv[1])))' $f || exit 1;; esac; done`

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
- T901 - Add a part-of label to the n8n ServiceAccount (synthetic)

**Blocks:**
- none

## Testing Notes

```bash
for f in {files}; do case $f in */templates/*|templates/*) ;; *.yaml|*.yml) grep -q '{{' $f || python3 -c 'import sys,yaml; list(yaml.safe_load_all(open(sys.argv[1])))' $f || exit 1;; esac; done
```

## Reviewer Notes

Add suggestions here or as Asana comments; tell the agent in the Slack thread and it will apply them.

Coding agent: one PR per repo — include all `Kochava/ko-k8s-apps` tasks in one PR on branch `impl/prd900-infra`.

---

**Parent Task:** Synthetic slice (synthetic): add a part-of label to the n8n ServiceAccount (dry run) — Kochava/ko-k8s-apps (2 tasks · 1 PR)
**PRD:** local/900-markdown