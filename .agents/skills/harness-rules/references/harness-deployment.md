---
type: Reference
title: Harness Deployment
description: Derivation chain from OKF harness rules to APM instructions and harness targets
tags: [harness-rules, apm, deployment]
status: stable
generated:
  by: agent/cursor-cloud
  at: 2026-12-23T16:23:49Z
---

# Harness Deployment

## Derivation chain

| Harness Rule (OKF) | APM Instruction | Cursor (generated) | Copilot (generated) |
|--------------------|-----------------|--------------------|---------------------|
| `harness-rules/english-language.md` | `english-language.instructions.md` | `.cursor/rules/english-language.mdc` | `.github/instructions/` |
| `harness-rules/instruction-following.md` | `instruction-following.instructions.md` | `.cursor/rules/instruction-following.mdc` | `.github/instructions/` |
| `harness-rules/communication.md` | `communication.instructions.md` | `.cursor/rules/communication.mdc` | … |
| `harness-rules/coding-principles.md` | `coding-principles.instructions.md` | `.cursor/rules/coding-principles.mdc` | … |
| `harness-rules/context-reasoning.md` | `context-reasoning.instructions.md` | `.cursor/rules/context-reasoning.mdc` | … |
| `harness-rules/quality-gates.md` | `quality-gates.instructions.md` | `.cursor/rules/quality-gates.mdc` | … |
| `harness-rules/okf-knowledge-workflow.md` | `okf-knowledge-workflow.instructions.md` | `.cursor/rules/okf-knowledge-workflow.mdc` | … |
| `harness-rules/domain-logic-first.md` | `domain-logic-first.instructions.md` | `.cursor/rules/domain-logic-first.mdc` | … |
| `harness-rules/sharing-privacy.md` | `sharing-privacy.instructions.md` | `.cursor/rules/sharing-privacy.mdc` | … |
| `harness-rules/web-push-privacy.md` | `web-push-privacy.instructions.md` | `.cursor/rules/web-push-privacy.mdc` | … |
| `harness-rules/mobile-web-shell.md` | `mobile-web-shell.instructions.md` | `.cursor/rules/mobile-web-shell.mdc` | … |
| `harness-rules/design-md.md` | `design-md.instructions.md` | `.cursor/rules/design-md.mdc` | … |
| `guides/okf-v0.2-application.md` | `okf-v0.2-application.instructions.md` | `.cursor/rules/okf-v0.2-application.mdc` | … |
| `guides/consumer-integration.md` | `consumer-integration.instructions.md` | `.cursor/rules/consumer-integration.mdc` | … |
| `guides/design-md-application.md` | `design-md-application.instructions.md` | `.cursor/rules/design-md-application.mdc` | … |
| `harness-rules/view-navigation-and-drilldowns.md` | `view-navigation-and-drilldowns.instructions.md` | `.cursor/rules/view-navigation-and-drilldowns.mdc` | … |
| `harness-rules/interactive-crud-completeness.md` | `interactive-crud-completeness.instructions.md` | `.cursor/rules/interactive-crud-completeness.mdc` | … |
| `harness-rules/user-action-feedback.md` | `user-action-feedback.instructions.md` | `.cursor/rules/user-action-feedback.mdc` | … |
| `harness-rules/integration-path-verification.md` | `integration-path-verification.instructions.md` | `.cursor/rules/integration-path-verification.mdc` | … |
| `harness-rules/cli-agent-friendly.md` | `cli-agent-friendly.instructions.md` | `.cursor/rules/cli-agent-friendly.mdc` | … |
| `guides/authoring-project-rules.md` | `authoring-project-rules.instructions.md` | `.cursor/rules/authoring-project-rules.mdc` | … |

## `applyTo` scoping (Minimal Context)

APM loads instructions by glob. Prefer **narrow** globs for situational rules so agents only see them when editing matching files.

| Kind | Example `applyTo` | Rules |
|------|-------------------|-------|
| Always-on | `**` | English, coding principles, quality-gates template, … |
| OKF / APM authoring | `okf/**`, `.apm/**` | OKF workflow, OKF v0.2 application |
| Domain calc | `**/lib/**`, `**/scripts/test-*` | Domain logic first |
| Sharing / ACL | `**/acl/**`, `**/invite*`, `**/member*`, `**/workspace*` | Sharing privacy |
| Push / PWA | `**/push*`, `**/service-worker*`, `**/notification*` | Web push privacy |
| Mobile UI | `**/*.{tsx,jsx,css}`, `**/shell*`, `**/nav*` | Mobile web shell |
| Visual identity | `DESIGN.md`, UI/CSS/theme globs | DESIGN.md rule + playbook |
| UI navigation | `**/App.*`, `routes`, `views`, `pages` | View navigation and drilldowns |
| CRUD / feedback | UI components, pages | CRUD completeness, user action feedback |
| CLI | `cli/`, `bin/`, command modules | CLI agent friendly |

Missing `applyTo` folds the instruction into compiled root context (`AGENTS.md`, …) instead of a path-scoped rule file. See [APM instructions docs](https://microsoft.github.io/apm/producer/author-primitives/instructions-and-agents/).

## Producer repo (development-harness)

- **Commit:** `okf/harness-rules/`, `okf/guides/`, `.apm/instructions/`, `.apm/skills/`, `apm.yml`, `evals/`, validation/evaluation scripts and dependencies, `.gitattributes` with `# apm: generated-marking off`
- **Do not commit:** producer `apm.lock.yaml` (no external APM dependencies; it only records ephemeral local deployments), `.cursor/rules/`, `.agents/skills/`, generated `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` (see `.gitignore`)
- **Consumers still commit** their own `apm.lock.yaml` to lock the harness Git ref and deployment hashes
- **`targets:`** in `apm.yml` pins compile/install harnesses (avoid machine-dependent auto-detect)

### Producer release (SemVer tag)

Consumers pin this package with a **Git ref**, e.g. `BigAl42/development-harness#v0.7.2`. APM resolves that as `git clone --branch=v0.7.2` (tag or branch with that name).

**Rule:** whenever you bump `version:` in root `apm.yml` and document `#vX.Y.Z` for consumers, you **must** create and push an annotated tag **`vX.Y.Z`** on the **merge commit** on `main` **after** merge. Bumping only `apm.yml` / README without pushing the tag breaks remote `apm install`.

```bash
# After merge of the release PR (replace commit and message)
git fetch origin main
git tag -a v0.7.2 origin/main -m "v0.7.2: short release note"
git push origin v0.7.2
git ls-remote --tags origin refs/tags/v0.7.2
```

The `update-latest` workflow moves floating tag `latest` automatically when the pushed `vX.Y.Z` tag is the highest SemVer tag; consumers who pin `#latest` receive the newest release tag target.

**Failure symptom:** `fatal: Remote branch vX.Y.Z not found in upstream origin` (sometimes wrapped in a generic HTTPS/network message).

Agents: completing a version-bump PR is **not** done until the maintainer confirms the tag exists on GitHub (or creates it in the same release step if explicitly asked).

## Devin Desktop (`windsurf` target)

APM target **`windsurf`** (Devin Desktop / legacy Windsurf):

| Output | Path |
|--------|------|
| Skills | `.agents/skills/<name>/SKILL.md` (shared with Cursor, Codex, …) |
| Path-scoped rules | `.windsurf/rules/*.md` |
| Always-on (compile) | Root `AGENTS.md` — Devin auto-injects ~16 KiB |

Devin also imports `.cursor/rules/*.mdc` and prefers `.devin/rules/` for hand-authored native rules (not yet an APM deploy root). Details: [Harness targets and .agents layout](/concepts/agents-directory-layout.md).

Consumer `targets` example: `[cursor, windsurf]`.

## Consumer project

Prefer [Consumer Integration](/guides/consumer-integration.md) and skill `integrating-development-harness`. Deploy policy: [Consumer Harness Policy](/guides/consumer-harness-policy.md).

```yaml
# apm.yml — Cursor + Devin Desktop
name: my-app
version: 0.0.0
targets:
  - cursor
  - windsurf
dependencies:
  apm:
    - BigAl42/development-harness#v0.13.0
  mcp: []
```

```bash
apm install                 # deploys primitives to declared/detected targets
apm compile                 # writes root context files for non-Copilot harnesses
apm compile --validate      # CI: frontmatter + structure, no writes
```

UI consumers also maintain root `DESIGN.md` — see [Applying DESIGN.md](/guides/design-md-application.md).

Project-specific rules stay in the consumer repo and **complement** — not replace — harness rules.

## Change workflow

1. Edit harness rule in `okf/harness-rules/`
2. Mirror `.apm/instructions/` (keep `harnessRule` + `source`; set `applyTo`)
3. Run `apm run validate`
4. Run `apm install` in producer or consumer
5. Generated targets are recreated — do not edit manually
