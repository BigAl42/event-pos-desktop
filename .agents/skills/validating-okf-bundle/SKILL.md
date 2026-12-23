---
name: validating-okf-bundle
description: >-
  Run the repo's OKF bundle validator before merge. Use when editing okf/ or
  on OKF-related pull requests.
user-invocable: true
---

# Validating OKF Bundle

Confirm the `okf/` tree matches project conventions before merge.

Playbook: [OKF bundle operations](references/okf-bundle-operations.md).

## Detect the validator

Check in order:

1. `package.json` scripts — e.g. `test:okf`, `validate:okf`
2. `AGENTS.md` or project OKF rule — documented command
3. Common paths: `scripts/test-okf-bundle.ts`, `scripts/validate-okf.mjs`, `scripts/validate-okf.py`

Run whatever the **project** documents. This skill does not assume a single stack.

## Typical checks (projects often enforce)

- `okf/index.md` and `okf/log.md` exist at bundle root
- Each domain folder has `index.md` and appears in the root catalog
- Concept files have YAML frontmatter with `type` and `sources` (or project-equivalent fields)
- reserved `index.md` / `log.md` structure follows the OKF specification
- Internal links resolve (relative paths)

## Workflow

1. Run the validator command from repo root.
2. Read stderr/stdout; fix reported paths and frontmatter.
3. Re-run until exit code success.
4. Include validator success in PR notes when OKF was touched.

## When CI runs it

If CI already runs the same command, local green should match CI — do not merge with known validator failures.

## Boundary

Custom validators, extra required frontmatter fields, and domain-specific lint rules belong in the consumer repo’s docs.
