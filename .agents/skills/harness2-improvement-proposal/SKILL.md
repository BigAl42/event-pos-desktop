---
name: harness2-improvement-proposal
description: >-
  After substantial coding or agent-config work, analyze the finished task (diff,
  local rules, friction) and draft a Harness2 improvement proposal for the
  BigAl42/development-harness APM package — new or sharpened harness rules,
  guides, or explicit consumer-only boundaries. Use when the user asks to
  improve the harness, at end of a large task, or after repeated rule duplication.
---

# Harness2 improvement proposal

Playbook: [Harness2 Improvement Proposal](/okf/guides/harness2-improvement-proposal.md). Model: [Harness2 — Improvement Loop](/okf/concepts/harness2-improvement-loop.md).

## When

- User asks to learn from the task and improve `development-harness`
- Finished feature/refactor that added or changed **project** `.cursor/rules` or `AGENTS.md`
- Same guidance was written twice (local + harness) or agents kept missing a portable principle
- After harness integration/dedupe in a consumer repo

## Do

1. State what “done” was for the coding task (one short paragraph)
2. Gather evidence: `git diff`, `git log -3`, list **local** (non-generated) rule files touched; note retries and user corrections
3. Skim deployed harness rules (`Source: okf/harness-rules/` in `.mdc`) and match findings to existing rule IDs
4. For each pattern, choose: **new rule** | **sharpen** | **guide/skill** | **consumer-only** | **no change**
5. Output a filled **Harness2 proposal** (playbook template) in English for harness bodies
6. If the user wants it in-repo: write `docs/harness-proposals/harness2-proposal-YYYY-MM-DD-<slug>.md` in the **consumer** (create dir if needed)
7. If implementation is requested **and** cwd is `development-harness`: use skill `harness-rules` and follow producer workflow — otherwise stop at proposal

## Do not

- Patch generated `.cursor/rules/*.mdc` in consumers as the “harness fix”
- Put product paths, CLI names, or colors into proposed harness normative text
- Auto-open a harness PR without user approval
- Propose harness changes for one-off bugs with no reusable pattern

## Quality bar for “new harness rule”

- Principle is stack-neutral and fits [tiers](/concepts/harness-rules-model.md)
- Boundary section says what remains in project rules
- `sources:` can cite the consumer file that inspired generalization

## Related

- `harness-rules` — implement in producer repo
- `authoring-project-rules` — consumer pairing
- `integrating-development-harness` — pin and dedupe