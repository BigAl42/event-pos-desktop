---
type: Reference
title: Harness Rules — Model
description: What harness rules are and how they differ from project rules and deploy targets
tags: [harness-rules, architecture, okf]
status: stable
generated:
  by: agent/devin
  at: 2026-12-23T12:00:00Z
---

# Harness Rules — Model

## Three layers

```
┌─────────────────────────────────────────────────────────┐
│  1. Harness Rules (OKF)     okf/harness-rules/*.md      │
│     Portable, harness-agnostic, versioned               │
│     type: Harness Rule                                  │
└──────────────────────────┬──────────────────────────────┘
                           │ derived / mirrored
┌──────────────────────────▼──────────────────────────────┐
│  2. APM Instructions        .apm/instructions/*.md      │
│     Deploy primitives for all harnesses                 │
└──────────────────────────┬──────────────────────────────┘
                           │ apm install (per target)
┌──────────────────────────▼──────────────────────────────┐
│  3. Harness targets (generated, not source of truth)     │
│     Shared:  AGENTS.md (compile), .agents/skills/        │
│     Cursor:  .cursor/rules/*.mdc                         │
│     Devin:   .windsurf/rules/ (APM target: windsurf)    │
│     Copilot: .github/instructions/                       │
└──────────────────────────────────────────────────────────┘
```

## Evaluation sidecar

`evals/` and `scripts/evaluate-harness.py` are not a fourth deployment layer. They validate the packaging and behavior of the three layers above: context budgets, release invariants, generated-target hygiene, scenario definitions, enforcement classification, and normalized agent traces. Deployment remains limited to OKF → APM → harness targets.

## Harness rule vs. project rule

| | Harness Rule | Project Rule |
|---|--------------|--------------|
| **Scope** | Cross-project, all repos | One repo / domain |
| **Location** | `development-harness/okf/harness-rules/` | Target project (e.g. `.cursor/rules/`) |
| **Example** | Coding principles, OKF workflow, sharing privacy | Domain modules, stack build, local ACL paths |
| **Distribution** | APM package | Local in project |

## Harness rule vs. Cursor rule

A **Cursor rule** (`.mdc`) is a **deploy target**, not the definition.

- Definition: `okf/harness-rules/<name>.md` (OKF v0.2, `type: Harness Rule`)
- Derivation: `.apm/instructions/<name>.instructions.md` with `applyTo` globs (narrow for situational rules; `**` only for always-on)
- Deploy: `apm install` writes `.cursor/rules/<name>.mdc` (when Cursor target is active); `apm compile --validate` checks primitives without writing

**Never** maintain harness rules directly as `.cursor/rules/` — that is harness-specific and not portable.

## Consumption priority

1. Explicit user instruction
2. Project rules in the target repo
3. Harness rules (this package)
4. General best practices

## Tiers (technology-agnostic)

| Tier | Purpose | Examples |
|------|---------|----------|
| 1 | Agent meta | instruction following, communication, English |
| 2 | Engineering | coding principles, quality gates, domain logic first, integration path |
| 3 | Cross-product | sharing privacy, mobile shell, DESIGN.md |
| 4 | UI patterns | drilldowns, CRUD completeness, user feedback |
| 5 | Process | consumer integration, authoring project rules, OKF workflow |

Normative rule text avoids framework and vendor names. One-line examples belong in guides or a **Boundary** section.

## Boundary checklist (per harness rule)

- State what stays in the consumer: commands, paths, collection names, locale
- Do not embed stack-specific APIs in the normative bullets
- Use `sources:` in OKF frontmatter when generalized from a project rule

## Harness + project rule pair

| Harness (generated) | Project (local) |
|-------------------|-----------------|
| `quality-gates` | `quality-gates-<project>.mdc` with test/build commands |
| `mobile-web-shell` | shell components, tenant label, globs |
| `view-navigation-and-drilldowns` | router enum, role names, currency format |

See [Authoring Project Rules](/guides/authoring-project-rules.md).

## Related

- [Harness Deployment](/reference/harness-deployment.md)
- [Harness targets and .agents layout](/concepts/agents-directory-layout.md)
- [Harness Evaluation](/concepts/harness-evaluation.md)
- [Applying OKF v0.2](/guides/okf-v0.2-application.md)
