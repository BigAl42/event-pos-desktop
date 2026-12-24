---
type: Playbook
title: Consumer Integration
description: How a consumer repo adds BigAl42/development-harness via APM and dedupes local rules
tags: [apm, consumer, integration, playbook, harness-rules]
status: stable
generated:
  by: agent/cursor
  at: 2026-12-23T16:23:49Z
---

# Consumer Integration

Playbook for **consumer** repositories (e.g. trackers) that depend on `BigAl42/development-harness`. For authoring harness rules in this package, see [Applying OKF v0.2](/guides/okf-v0.2-application.md).

## Goal

- Install portable harness rules via APM
- Keep **only** project-specific hard rules in the consumer repo
- Do not duplicate harness principles as hand-maintained Cursor rules

## Prerequisites

```bash
curl -sSL https://aka.ms/apm-unix | sh   # if APM CLI missing
```

Pin a **released** Git tag (prefer SemVer). The tag must exist on GitHub (`refs/tags/vX.Y.Z`); `apm install` clones with `--branch=vX.Y.Z`. A maintainer version bump without pushing the tag causes install failure.

```text
BigAl42/development-harness#v0.13.0
# or: BigAl42/development-harness#latest
```

## Minimal `apm.yml` templates

Start with Cursor only; add **`windsurf`** when using **Devin Desktop** (APM name for Devin; skills deploy to `.agents/skills/`).

### Cursor only

```yaml
name: <repo-name>
version: 0.0.0
targets:
  - cursor
dependencies:
  apm:
    - BigAl42/development-harness#v0.13.0
  mcp: []
```

### Cursor + Devin Desktop

```yaml
name: <repo-name>
version: 0.0.0
targets:
  - cursor
  - windsurf
dependencies:
  apm:
    - BigAl42/development-harness#v0.13.0
  mcp: []
```

After install, run `apm compile` so root **`AGENTS.md`** is available to Devin, Codex, OpenCode, and other AGENTS readers. See [Consumer Harness Policy](/guides/consumer-harness-policy.md).

## Install and validate

```bash
apm install
apm compile --validate
apm compile
```

## What to commit

| Path | Commit? |
|------|---------|
| `apm.yml` | yes |
| `apm.lock.yaml` | yes |
| Project rules (`AGENTS.md`, domain `.cursor/rules/*.mdc` you author) | yes |
| Generated harness deploy output (from this package) | no — do not hand-edit; regenerate with `apm install` |

Project rules **complement** harness rules. They do not replace them.

## Conflict priority

1. Explicit user instruction in the current message  
2. Project rules / `AGENTS.md` in the consumer repo  
3. Harness rules (this package)  
4. General best practices  

If a local hard rule conflicts with harness knowledge (OKF), **local wins** — fix OKF/knowledge in the same change when the consumer has `okf/`.

## Dedup checklist

After install, compare local `.cursor/rules/` and `AGENTS.md` to harness rules.

**Remove or shorten** local text that only repeats:

- English language / coding principles / communication / instruction-following  
- Quality-gates **principle** (keep concrete project commands locally)  
- OKF consume/maintain workflow (when `okf/` exists)  
- Sharing privacy (membership invite-only; no global user directory)  
- Web push privacy (no broadcast; prefs; gone endpoints; no secrets)  
- Mobile web shell (portals; safe areas; ≥16px inputs; ~44px targets)  
- Domain-logic-first (pure calc; metrics before UI)
- DESIGN.md **workflow** (keep the product’s own `DESIGN.md` tokens locally)

**Keep** locally:

- Stack hard rules (framework docs, “not X”, self-hosted backend specifics)  
- Concrete paths, collections, scripts, CTAs  
- Concrete quality-gate **commands** (`npm test`, `npx tsc --noEmit`, `npm run test:okf`, …)  
- Domain module boundaries with real file globs  
- Product priority and deploy/git conventions for this repo  
- Root **`DESIGN.md`** visual identity (create via skill `authoring-design-md` if UI product and missing)

## DESIGN.md in the consumer

- UI products should have a repo-root `DESIGN.md` per [Applying DESIGN.md](/guides/design-md-application.md)  
- After harness install, the `design-md` rule expects agents to read/update it for visual work  
- Do not invent product colors in the harness package  

## OKF in the consumer

- If the repo has `okf/`: follow [OKF Knowledge Workflow](/harness-rules/okf-knowledge-workflow.md)  
- If it does **not**: do not create a full OKF baseline unless the user asks; harness OKF rules simply do not apply  

## Finish

- Feature branch + PR: harness dep added, local rules deduped, what stayed project-local  
- Do not invent product features as part of integration  
- New harness-facing docs and commits in **English**
- Choose deploy **Strategy A or B** — [Consumer Harness Policy](/guides/consumer-harness-policy.md)
- Project skills: **`.agents/skills/`** (not `.cursor/skills/` unless Cursor-only legacy)
- After a **large** agent-config or harness upgrade PR: optional skill `harness2-improvement-proposal` → `docs/harness-proposals/`

## Related

- Skill: `integrating-development-harness` (agent workflow)  
- Skill: `authoring-design-md` (visual identity file)  
- Skill: `harness2-improvement-proposal` (package feedback loop)  
- [Consumer Harness Policy](/guides/consumer-harness-policy.md)  
- [Harness Deployment](/reference/harness-deployment.md)  
- [Harness Rules — Model](/concepts/harness-rules-model.md)
