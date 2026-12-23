---
type: Playbook
title: Living Project Summary
description: Keep a short root architecture overview updated with navigation and domain changes
tags: [playbook, documentation, architecture]
status: stable
generated:
  by: agent/cursor
  at: 2026-11-28T21:00:00Z
sources:
  - id: kassensystem-app-uebersicht
    resource: /kassensystem/.cursor/rules/app-uebersicht-aktuell-halten.mdc
    title: APP_OVERVIEW maintenance (generalized)
---

# Living Project Summary

Maintain one **short** root document (e.g. `APP_OVERVIEW.md`, `ARCHITECTURE.md`) that answers “how does the app work right now?”

## When to update

- New or removed screens, navigation, or drilldown flows
- Role or permission model changes
- New domain APIs, aggregation boundaries, or persistence locations
- Test/build/commit gate changes
- New handbook or help entry points

## Quality

- Bullet points over long prose
- Stable terms and paths that stay valid across refactors
- Target roughly **under 120 lines**; link out for depth
- Mini checklist after edits: phase/status, core workflows, central paths still correct

## Skill

Deployed skill: `maintaining-living-project-summary` (after `apm install` → `.agents/skills/`).

## Boundary

Filename, language (DE/EN), and handbook directory layout are project choices.