---
name: maintaining-living-project-summary
description: >-
  Keep a short root architecture overview (e.g. APP_OVERVIEW.md) current when
  navigation, roles, domain APIs, or quality gates change. Use with playbook
  living-project-summary.
user-invocable: true
---

# Maintaining Living Project Summary

One **short** root file answers: “How does the app work right now?”

Playbook: [Living Project Summary](/okf/guides/living-project-summary.md).

## When to update (same change set as the code)

- New or removed screens, navigation, or drilldown flows
- Role or permission model changes
- New domain APIs, aggregation boundaries, or persistence locations
- Test, build, or commit gate changes
- New handbook or in-app help entry points

Skip when the diff is comments-only or renames with no behavioral impact (optional one-line touch if paths changed).

## Target file

Use the name the repo already chose, for example:

- `APP_OVERVIEW.md`
- `ARCHITECTURE.md`
- `docs/architecture.md`

Do not invent a second competing overview doc.

## Quality

- Bullet points over long prose
- Stable terms and paths that survive the next refactor
- Roughly **under 120 lines** — link out for depth
- After edits, quick checklist: phase/status accurate? Core workflows and central paths still named correctly?

## Do not

- Duplicate full OKF concept bodies
- Replace user handbook chapters — link to them
- Paste secrets, env values, or live credentials

## Boundary

Document language (DE/EN) and handbook directory layout are project choices. Pair with skill `updating-okf-knowledge` when architecture docs live in `okf/` instead of a root summary.