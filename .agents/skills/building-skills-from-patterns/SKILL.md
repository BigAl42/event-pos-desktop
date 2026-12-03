---
name: building-skills-from-patterns
description: >-
  When the same multi-step workflow repeats (user corrections or agent redos),
  capture it as a new SKILL.md under the repo's skills directory. Use when a
  procedure keeps being re-derived or the user wants it encoded for reuse.
user-invocable: true
---

# Building Skills From Patterns

Promote repeated muscle memory into a named skill: research once, encode the workflow, reuse in later sessions.

Related: skill `authoring-project-rules` (always-on rules), skill `harness2-improvement-proposal` (package-level improvements).

## When to trigger

- The user asks for the **same sequence** three or more times.
- The agent **re-derives** the same steps every task (deploy, release, validate).
- A correction is a **procedure** with steps — use a **skill**. If it must be always-on, use a **project rule** instead.

## Where to put the file

| Skill kind | Location |
|------------|----------|
| Portable agent procedure (this repo) | `.agents/skills/<slug>/SKILL.md` or `.cursor/skills/` per [Consumer Harness Policy](/okf/guides/consumer-harness-policy.md) |
| Improvement to `development-harness` | Proposal + producer PR — not a consumer-only skill |

## Workflow

### 1. Name the pattern

Slug: lowercase, hyphens — `verifying-api-before-merge`, `releasing-mobile-build`.

### 2. Draft `SKILL.md`

```yaml
---
name: <slug>
description: What it does and when to use it — clear trigger phrase.
user-invocable: true
---
```

Body: **When to use** → numbered **Steps** → **Notes** (when not to use). Concrete commands; detect package manager from lockfile when needed.

### 3. Validate

- Description matches natural user requests.
- Steps executable without guessing secrets or machine-specific paths.
- No duplicate skill for the same workflow — extend an existing file if it evolved.

### 4. Tell the user

Where the file lives and that agents pick it up in new chats.

## Skills vs. rules vs. hooks

| Mechanism | Use for |
|-----------|---------|
| Skill | On-demand procedure, branching steps |
| Project rule | Always-on conventions, globs |
| Hook | Automate on save / agent stop |

## Boundary

Do not put one-off bugs or single-repo deploy hostnames into skills meant to be portable. Generalize or keep local.