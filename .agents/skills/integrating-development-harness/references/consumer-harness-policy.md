---
type: Playbook
title: Consumer Harness Policy
description: Deploy strategy A/B, shared .agents layout, Devin Desktop (windsurf target), and AGENTS.md limits
tags: [playbook, consumer, cursor, devin, windsurf, apm, policy, agents]
status: stable
generated:
  by: agent/cursor
  at: 2026-12-03T10:30:00Z
sources:
  - id: consumer-cursor-policy
    resource: /development-harness/okf/guides/consumer-cursor-policy.md
    title: Prior Cursor-only policy (superseded)
---

# Consumer Harness Policy

Pick **one** deploy strategy per repo and document it in the README (one sentence). This playbook covers **Cursor**, **Devin Desktop / Devin CLI**, and other APM targets that share **`AGENTS.md`** and **`.agents/skills/`**.

## Cross-harness layout (prefer `.agents`)

| Primitive | Shared location | Harness-specific (generated) |
|-----------|-----------------|------------------------------|
| Always-on instructions (compiled) | Root **`AGENTS.md`** | `CLAUDE.md`, `GEMINI.md`, … (per target compile) |
| Harness skills (from package) | **`.agents/skills/<name>/SKILL.md`** | — |
| Project skills (you author) | **`.agents/skills/<name>/SKILL.md`** | avoid duplicate under `.cursor/skills/` unless Cursor-only |
| Path-scoped rules | — | Cursor: `.cursor/rules/*.mdc`; Devin: `.devin/rules/` or `.windsurf/rules/`; Copilot: `.github/instructions/` |

**Do not** put portable skills only under `.cursor/skills/` — Devin, Codex, and Cursor all read **`.agents/skills/`**.

Producer skills in `development-harness` live under `.apm/skills/`; `apm install` deploys them to `.agents/skills/` for converged targets.

See [Harness targets and .agents layout](/concepts/agents-directory-layout.md).

## Devin Desktop / Devin CLI

APM target name is **`windsurf`** (Devin Desktop rebrand; a native `devin` alias in upstream APM is still deferred).

```yaml
targets:
  - cursor
  - windsurf   # Devin Desktop — skills → .agents/skills/; rules → .windsurf/rules/
```

What Devin reads (high level):

| Source | Notes |
|--------|--------|
| `AGENTS.md` | Always-on; **~16 KiB** auto-injected at session start — keep critical bullets at the top |
| `.agents/skills/` | Shared skills (APM + your project skills) |
| `.devin/rules/*.md` | Preferred native glob rules (when you add them manually) |
| `.windsurf/rules/*.md` | Deployed by `apm install` for `windsurf` target |
| `.cursor/rules/*.mdc` | Devin can **import** — useful when you only declare `cursor` in `targets` |

Run `apm compile` so root **`AGENTS.md`** reflects always-on harness instructions for Codex, OpenCode, Cursor, Devin (`windsurf`), and peers.

**Strategy:** For Devin-heavy teams, add `windsurf` to `targets` and run `apm install`. For Cursor-only repos, Devin still picks up many rules via `.cursor/rules` import — less complete than `windsurf` + compile.

## Strategy A — Deploy in repo

**Commit:** `apm.yml`, `apm.lock.yaml`, harness `.cursor/rules/*.mdc`, harness `.agents/skills/*`, harness `.windsurf/rules/*` (when `windsurf` is enabled), plus **your** project rules and project skills under `.agents/skills/`.

**`.gitignore`:** only `apm_modules/` (do not ignore harness deploy paths).

**After clone:** open in Cursor or Devin — no install required.

**Use when:** small team, reproducibility without APM CLI, tracker/PWA repos.

## Strategy B — Lock only, install on clone

**Commit:** `apm.yml`, `apm.lock.yaml`, **whitelisted** project `.mdc` only (if any), **your** `.agents/skills/` if project-owned.

**`.gitignore`:** harness deploy under `.cursor/rules/`, `.agents/skills/` (harness package only — un-ignore project skill names if needed), `.windsurf/rules/` when using `windsurf`.

**After clone:**

```bash
apm install
apm compile --validate   # optional
apm compile
```

**Use when:** many local rules with a whitelist, or minimal git noise.

## Shared rules (both strategies)

| Topic | Rule |
|-------|------|
| Pin | `BigAl42/development-harness#vX.Y.Z` + committed `apm.lock.yaml` |
| Edit harness deploy | never hand-edit — `apm install` after pin bump |
| Harness path-scoped rules | `.cursor/rules/*.mdc` (cursor), `.windsurf/rules/*.md` (windsurf) |
| Harness + project skills | **`.agents/skills/<name>/`** |
| Always-on context | **`AGENTS.md`** via `apm compile` |
| Pairing | harness principle + `quality-gates-<project>.mdc` with commands |

## AGENTS.md size (Devin / Codex)

Keep always-on harness text lean. Put situational guidance in:

- narrow `applyTo` instructions (deployed as scoped rules), or
- skills under `.agents/skills/` with clear `description` frontmatter.

Put **project** hard rules in consumer `AGENTS.md` or domain `.mdc` files — not duplicated in the harness package.

## Harness2 (after large tasks)

After a substantial PR that touched agent config or repeated new guidance:

1. Run skill `harness2-improvement-proposal`
2. Save output under `docs/harness-proposals/` if useful
3. Open harness PR only when a pattern is stack-neutral and repeats

Playbook: [Harness2 Improvement Proposal](/guides/harness2-improvement-proposal.md)

## Related

- [Consumer Integration](/guides/consumer-integration.md)
- Skill `integrating-development-harness`
- [Harness targets and .agents layout](/concepts/agents-directory-layout.md)
- [Harness Deployment](/reference/harness-deployment.md)

## Supersedes

[Consumer Cursor Policy](/guides/consumer-cursor-policy.md) — kept as a short pointer for old links.