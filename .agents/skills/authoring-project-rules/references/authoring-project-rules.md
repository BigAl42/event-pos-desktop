---
type: Playbook
title: Authoring Project Rules
description: Turn a harness principle into a consumer Cursor rule with commands, globs, and dedupe
tags: [playbook, harness-rules, consumer, cursor]
status: stable
generated:
  by: agent/cursor
  at: 2026-11-28T21:00:00Z
---

# Authoring Project Rules

Harness rules state **portable principles**. Consumer repos add **project rules** (`.cursor/rules/*.mdc`) with stack paths, commands, and domain names.

## When

- Adding `development-harness` to a repo
- A local rule duplicates a harness rule verbatim
- A harness rule needs concrete test/build commands or globs

## Harness + project pair

| Harness (generated) | Project (you author) |
|---------------------|----------------------|
| `quality-gates.mdc` | `quality-gates-<project>.mdc` — `npm test`, `cargo test`, `npx tauri build`, Husky |
| `mobile-web-shell.mdc` | e.g. header tabs, tenant label, component globs |
| `view-navigation-and-drilldowns.mdc` | view enum, router file, role names |

Do **not** hand-maintain copies of harness always-on principles.

## Authoring checklist

1. Read the harness rule in `okf/harness-rules/` (or deployed `.mdc` after `apm install`)
2. Create `<topic>-<project>.mdc` with:
   - `description` — what is **specific** to this repo
   - `globs` when the rule is situational (not global)
   - `alwaysApply: true` only for repo-wide gates or conventions
3. Keep the body short: commands, paths, domain vocabulary, checklists
4. Link harness principle in one line (`See harness rule … — this file adds commands only`)
5. Remove local rules that repeat harness text without adding concrete detail

## Project skills

Author consumer skills under **`.agents/skills/<name>/SKILL.md`** so Cursor, Devin (`windsurf`), and Codex can discover them. Use `.cursor/skills/` only when the skill is Cursor-specific and must not ship to other harnesses.

## Dedupe signals

Remove or trim local rules when they only repeat:

- minimal scope / no over-engineering
- English documentation
- invite-by-email / no user directory
- portal/safe-area mobile guidance without repo-specific nav

Keep local rules when they add **non-portable** detail.

## Related

- [Consumer Integration](/guides/consumer-integration.md)
- Skill `integrating-development-harness`
- Skill `authoring-project-rules`