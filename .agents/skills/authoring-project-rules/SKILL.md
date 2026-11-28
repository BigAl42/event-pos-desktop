---
name: authoring-project-rules
description: >-
  Create or trim consumer .cursor/rules that complement development-harness —
  concrete commands, globs, and domain detail without duplicating harness principles.
---

# Authoring project rules

Playbook: [Authoring Project Rules](/okf/guides/authoring-project-rules.md).

## When

- Deduping after `apm install`
- Adding `quality-gates-<project>.mdc` or domain-specific globs
- A new repo rule overlaps harness text without adding commands or paths

## Do

1. Identify the harness rule that states the principle
2. Author a short project `.mdc` with commands, paths, globs, checklists
3. Remove redundant local rules that only repeat harness prose
4. Keep German or other locale in project rules when the product team uses them

## Do not

- Hand-edit generated harness `.mdc` files
- Move product secrets, tokens, or stack-only paths into the harness package

## Related

- Skill `integrating-development-harness`
- Playbook [Consumer Integration](/okf/guides/consumer-integration.md)