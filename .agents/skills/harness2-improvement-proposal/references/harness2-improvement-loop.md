---
type: Reference
title: Harness2 — Improvement Loop
description: After coding work, analyze evidence and propose portable harness changes
tags: [harness-rules, harness2, meta, feedback]
status: stable
generated:
  by: agent/cursor
  at: 2026-11-28T22:15:00Z
---

# Harness2 — Improvement Loop

**Harness1** ships static, technology-agnostic rules via APM. **Harness2** adds a **closed feedback loop**: completed work in consumer repos becomes evidence for the next harness release.

## Goals

- Turn repeated project friction into **one** portable harness rule or a **sharpened** existing rule
- Keep stack-specific detail in consumers; only generalize what repeats across projects
- Produce reviewable proposals — never silent edits to `development-harness` from a consumer session alone

## Actors

| Role | Responsibility |
|------|----------------|
| Consumer agent | Runs skill `harness2-improvement-proposal` after substantial tasks |
| Human / harness maintainer | Accepts or rejects proposal; implements in `okf/harness-rules/` |
| APM release | Bump `apm.yml` version + mirror + validate; **push annotated Git tag `vX.Y.Z`** on merge commit (required for `#vX.Y.Z` pins) |

## Evidence sources (consumer repo)

- Git diff and commit messages from the finished task
- New or changed **project** `.cursor/rules/*.mdc` (not generated harness rules)
- Agent notes: what was unclear, retried, or duplicated harness text
- Optional: recent chat / task summary the user provides

Do **not** require access to private transcript stores; work from repo artifacts and user context.

## Outcomes (pick one per finding)

| Outcome | When |
|---------|------|
| **New harness rule** | Same principle appeared in 2+ projects or is clearly stack-neutral |
| **Sharpen existing** | Rule exists but Boundary or checklist is missing |
| **New guide / skill** | Process-only (APM pin policy, dedupe) |
| **Consumer only** | Paths, commands, product names — document in project rule |
| **No change** | One-off or already covered |

## Related

- Playbook: [Harness2 Improvement Proposal](/guides/harness2-improvement-proposal.md)
- Skill: `harness2-improvement-proposal`
- Skill: `harness-rules` (implement accepted proposals in the producer repo)