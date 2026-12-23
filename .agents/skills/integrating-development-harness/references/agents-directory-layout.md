---
type: Reference
title: Harness Targets and .agents Layout
description: Where APM deploys skills, AGENTS.md, and harness-native rules (Cursor, Devin/windsurf, Codex, …)
tags: [harness-rules, apm, agents, devin, cursor, reference]
status: stable
generated:
  by: agent/cursor
  at: 2026-12-03T10:30:00Z
sources:
  - id: apm-targets-matrix
    resource: https://microsoft.github.io/apm/reference/targets-matrix/
    title: APM targets matrix
  - id: devin-rules
    resource: https://docs.devin.ai/cli/extensibility/rules
    title: Devin Rules & AGENTS.md
---

# Harness Targets and `.agents` Layout

APM separates **portable** artifacts from **harness-native** deploy paths.

## Three buckets

```
okf/harness-rules/ + .apm/instructions/ + .apm/skills/
              │
              ├── apm compile ──► AGENTS.md (+ CLAUDE.md, …)
              │
              └── apm install ──┬──► .agents/skills/     (skills — cross-tool)
                                ├──► .cursor/rules/      (cursor)
                                ├──► .windsurf/rules/     (windsurf / Devin Desktop)
                                └──► .github/instructions/ (copilot)
```

## Use `.agents/` for skills

These targets deploy package skills to **`.agents/skills/<name>/SKILL.md`** (project scope):

Cursor, Copilot, Codex, Gemini, OpenCode, Antigravity, **`windsurf` (Devin Desktop)**, and the `agent-skills` target.

**Convention:** **`.agents/`** (plural) — not `.agent/`. Singular `AGENT.md` at repo root is a Devin-supported **filename** for always-on rules, not a skill directory.

Project-authored skills belong in the same tree: `.agents/skills/<your-skill>/SKILL.md`.

## Use `AGENTS.md` for always-on compile

`apm compile` builds root (and sometimes nested) **`AGENTS.md`** from instructions with broad `applyTo`. Multiple harnesses read it:

- Devin CLI / Devin Desktop (~16 KiB auto-inject)
- Codex (32 KiB default chain)
- Cursor (optional bridge)
- OpenCode, Claude (with imports), etc.

Situational rules stay out of the root file when possible — they deploy to harness-specific rule trees via `apm install`.

## Devin (`windsurf` target)

| Primitive | APM deploy path | Devin also reads |
|-----------|-----------------|------------------|
| skills | `.agents/skills/` | `.devin/skills/`, legacy `.windsurf/skills/` |
| instructions | `.windsurf/rules/*.md` | `.devin/rules/` (preferred if you add manually), `.cursor/rules` import |
| compile | `AGENTS.md` | same |

APM does not yet deploy instructions directly to `.devin/rules/` ([#1799](https://github.com/microsoft/apm/issues/1799)). For full Devin native rules, add `windsurf` to `targets` or maintain `.devin/rules/` by hand for gaps.

## What stays harness-native

Path-scoped rules need vendor formats:

- Cursor: `.mdc` + `globs` / `alwaysApply`
- Devin/Windsurf: `trigger` + `globs` in `.md` under rules dirs
- Copilot: `.github/instructions/*.instructions.md`

Do not duplicate harness rule **text** in those files — regenerate with `apm install`.

## Consumer `targets` examples

```yaml
# Cursor IDE only
targets: [cursor]

# Cursor + Devin Desktop
targets: [cursor, windsurf]

# Max portability (compile + multi-deploy)
targets: [cursor, claude, copilot, codex, windsurf]
```

Pin one harness package tag; run `apm install` then `apm compile`.

## Related

- [Consumer Harness Policy](/guides/consumer-harness-policy.md)
- [Harness Deployment](/reference/harness-deployment.md)
- [Harness Rules — Model](/concepts/harness-rules-model.md)