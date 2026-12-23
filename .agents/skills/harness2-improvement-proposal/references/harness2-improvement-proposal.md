---
type: Playbook
title: Harness2 Improvement Proposal
description: Template and workflow for proposing changes to development-harness after coding work
tags: [playbook, harness2, consumer, apm]
status: stable
generated:
  by: agent/cursor
  at: 2026-11-28T22:15:00Z
---

# Harness2 Improvement Proposal

Use after a **substantial coding task** (feature, integration, recurring bug class, new project rule). Skill: `harness2-improvement-proposal`.

## Trigger

- Task touched agent config (`apm.yml`, `.cursor/rules/`, dedupe) or repeated the same guidance in prose
- User asks to improve the harness from what was learned
- End of session with non-trivial diff

Skip for typos-only, secrets, or single-line fixes with no pattern.

## Workflow

1. **Summarize the task** — outcome, repos touched, files changed (categories, not full dump)
2. **Collect evidence** — `git diff`, new/changed **local** rules, friction (retries, wrong assumptions)
3. **Map to harness** — read current rules in `okf/harness-rules/` or deployed `.mdc`; list overlaps and gaps
4. **Decide per finding** — new rule / sharpen / guide / consumer-only / no change (see [Harness2 loop](/concepts/harness2-improvement-loop.md))
5. **Write proposal** — use template below (English for harness text)
6. **Next step** — consumer: save under `docs/harness-proposals/` **or** hand off to harness PR; do not edit generated harness `.mdc` in place

## Proposal template

Save as `harness2-proposal-YYYY-MM-DD-<slug>.md`:

```markdown
# Harness2 proposal: <title>

- **Consumer repo:** <name>
- **Task summary:** <1–3 sentences>
- **Evidence:** <commits, local rule paths, short quotes>

## Findings

### 1. <short name>

- **Pattern observed:** …
- **Recommended outcome:** new rule | sharpen `<rule-id>` | guide | consumer-only | no change
- **Proposed harness text (draft):** … (technology-agnostic; Boundary section)
- **sources:** (for OKF frontmatter) project path + one-line title
- **Consumer boundary:** what stays local

## Checklist

- [ ] Not stack-specific in normative bullets
- [ ] No duplicate of existing harness rule without merge plan
- [ ] APM mapping row drafted (harnessRule, applyTo)

## Suggested harness PR scope

- Files: `okf/harness-rules/…`, `.apm/instructions/…`, `okf/index.md`, version bump
- Tag: v0.x.y
```

## Implementing an accepted proposal (producer repo)

1. Edit `development-harness/okf/harness-rules/` with `type: Harness Rule` + `sources:`
2. Mirror `.apm/instructions/`
3. `apm run validate`
4. Release: bump `apm.yml`, merge, push annotated tag `vX.Y.Z` (required); consumers bump pin

Playbook [Authoring Project Rules](/guides/authoring-project-rules.md) for the opposite direction (harness → local `.mdc`).
