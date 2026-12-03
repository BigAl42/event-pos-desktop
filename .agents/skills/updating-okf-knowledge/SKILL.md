---
name: updating-okf-knowledge
description: >-
  Incrementally update the English OKF bundle after architecture, schema, ACL,
  metrics, or domain-boundary changes. Use when finishing structural work or when
  project rules/AGENTS.md changed and OKF is stale.
user-invocable: true
---

# Updating OKF Knowledge

Keep `okf/` current without a full baseline resync.

Playbook: [OKF bundle operations](/okf/guides/okf-bundle-operations.md). Harness rule: `okf-knowledge-workflow`.

## When to use

- After a change that affects modules, schema, ACL, metrics, deploy, or domain boundaries.
- Project rules or `AGENTS.md` policy changed and OKF still describes old behavior.
- User asks to “update OKF” / “document this change”.

**Skip** pure typo, copy, or cosmetic UI refactors with no behavioral or schema meaning.

If more than roughly half the bundle is wrong or missing, switch to skill `capturing-okf-baseline`.

## Language

All new or edited concept text and `okf/log.md` entries in **English**.

## Steps

1. **Diff scope** — inspect the task branch vs. default branch; list touched product domains.

2. **Find concepts** — open matching `okf/<domain>/index.md`; update existing files; add a concept when a new module, metric, table, or constraint appears.

3. **Edit content**:
   - Refresh facts from code (prefer pure libs and tests over stale prose).
   - Update `sources`, `resource`, `description` as needed.
   - Set `generated.at` to now; use `status: deprecated` when retiring concepts.
   - Fix broken relative links.

4. **Indexes** — add/remove links in folder `index.md` and root `index.md` when the catalog changes.

5. **Log** — append one English bullet or section to `okf/log.md` (date, what changed, concept paths).

6. **Validate** — skill `validating-okf-bundle`.

7. **Commit** — include OKF in the same PR as architectural code when practical; OKF-only catch-up PRs are fine.

## Priority

Hard project rules and `AGENTS.md` **override** OKF. On conflict, fix the concept in the same change.

## Boundary

User-facing release notes, in-app “what’s new”, and handbook pages are separate product surfaces unless the project explicitly merges them into OKF.