---
type: Playbook
title: OKF Bundle Operations
description: Index of harness skills for baseline capture, incremental updates, and validation
tags: [playbook, okf, skills, maintenance]
status: stable
generated:
  by: agent/cursor
  at: 2026-12-03T12:00:00Z
sources:
  - id: consumer-okf-skills-scan
    resource: /development-harness/docs/harness-proposals/harness2-proposal-2026-12-03-consumer-skills-and-ui-rules.md
    title: Harness2 consumer skills scan (2026-12-03)
---

# OKF Bundle Operations

Harness rule **`okf-knowledge-workflow`** states *when* to read and update OKF. These **skills** are the *how* — deployed to `.agents/skills/` after `apm install`.

| Task | Skill |
|------|--------|
| First setup or full resync | `capturing-okf-baseline` |
| After architectural or schema work | `updating-okf-knowledge` |
| Before merge / CI parity | `validating-okf-bundle` |

## Choose baseline vs. incremental

| Situation | Use |
|-----------|-----|
| Most domains missing or contradict code | `capturing-okf-baseline` |
| One feature or domain changed | `updating-okf-knowledge` |
| Validator failed or OKF-only PR | `validating-okf-bundle` |

## Consumer setup

1. Pin `development-harness` at a release that includes these skills (v0.8.0+).
2. `apm install --runtime cursor` (or your target).
3. Remove duplicate copies under `.cursor/skills/` if they only repeat harness text; keep project-specific harvest paths in `AGENTS.md` or a thin project rule.

## Boundary

Domain folder names, validator scripts, and “always-on” OKF rules remain in the consumer repo.

Related: [Applying OKF v0.2](okf-v0.2-application.md), [OKF Knowledge Workflow](../harness-rules/okf-knowledge-workflow.md).