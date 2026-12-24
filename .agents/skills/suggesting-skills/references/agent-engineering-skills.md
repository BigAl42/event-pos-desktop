---
type: Playbook
title: Agent Engineering Skills
description: Index of portable harness skills for debugging, testing, review, and ship workflows
tags: [playbook, skills, agent-ops]
status: stable
generated:
  by: agent/cursor
  at: 2026-12-03T13:45:00Z
sources:
  - id: kredit-tracker-skills-scan
    resource: /kredit-tracker/.cursor/skills/
    title: Agent skill toolkit (generalized)
---

# Agent Engineering Skills

Technology-agnostic skills deployed via `apm install` → **`.agents/skills/`**. Project-only procedures stay in **`.cursor/skills/`**.

## Debug and quality

| Skill | Use when |
|-------|----------|
| `systematic-debugging` | Reproduce → isolate → fix |
| `grinding-until-pass` | Loop until test/build/lint green |
| `auto-type-checking` | Typecheck after edits |
| `writing-tests` | Add or improve test coverage |
| `reviewing-code` | Single-thread code review |
| `parallel-code-review` | Multiple review angles |
| `auditing-security` | Security checklist pass |
| `accessibility-auditing` | a11y review |
| `responsive-testing` | Layout breakpoints |
| `api-smoke-testing` | HTTP/API smoke |
| `verifying-in-browser` | UI verify after changes |

## Planning and governance

| Skill | Use when |
|-------|----------|
| `planning-and-specifying-changes` | Plan/spec non-trivial changes before implementation |
| `authoring-invariants` | Declare and enforce hard invariants |

## Ship and collaboration

| Skill | Use when |
|-------|----------|
| `creating-pr` | Open a pull request |
| `writing-commit-messages` | Draft commit messages |
| `suggesting-skills` | Nudge user toward an installed skill |

## Meta

| Skill | Use when |
|-------|----------|
| `building-skills-from-patterns` | Encode a repeated workflow |
| `harness2-improvement-proposal` | Improve `development-harness` after a task |

## OKF (separate index)

See [OKF Bundle Operations](okf-bundle-operations.md).

## Consumer dedupe

After pinning v0.9.0+, remove duplicate `.cursor/skills/` copies that only repeat harness text. Keep project skills with local paths (deploy hosts, domain modules).

## Boundary

`merge-and-deploy` and similar host-specific flows stay **project skills**, not in this bundle.