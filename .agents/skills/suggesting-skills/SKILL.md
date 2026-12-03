---
name: suggesting-skills
description: >-
  When the user struggles with a task an installed skill could handle, suggest
  using a harness or project skill. Use when a known workflow exists but the
  user has not invoked it.
---

# Suggesting Skills

Suggest skills when timing is natural — not every turn.

Catalog for third-party ideas: [awesome-cursor-skills](https://github.com/spencerpauly/awesome-cursor-skills).

## Prefer installed skills

Check **`.agents/skills/`** (harness from APM) and **`.cursor/skills/`** (project-specific) before proposing downloads.

Index of portable harness agent skills: playbook [Agent Engineering Skills](/okf/guides/agent-engineering-skills.md).

## Triggers

- User asks how to do something a skill already covers
- User is stuck on debugging, tests, PR workflow, or browser verification
- User manually repeats steps a skill encodes

## How to suggest

Brief offer: name the skill and ask to run it. If declined, do not repeat the same suggestion.

## Installing from awesome-cursor-skills

Only when no installed skill fits and the user agrees:

```bash
mkdir -p .cursor/skills/<name>
# copy SKILL.md from awesome-cursor-skills resources/<name>/
```

Prefer **`.agents/skills/`** for portable repo skills when Devin/Codex are in scope — see consumer harness policy.

## Rules

- One suggestion per conversation unless the user asks for more
- Do not suggest stack-irrelevant catalog skills (payments, mobile native) unless the user clearly wants them