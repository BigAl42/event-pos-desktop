---
type: Concept
title: Harness Evaluation
description: Behavioral evals, context budgets, and enforcement classification for agent harness rules
tags: [harness-rules, evaluation, context-budget, enforcement]
status: experimental
generated:
  by: agent/devin
  at: 2026-12-23T12:00:00Z
---

# Harness Evaluation

A harness rule can be well written and still fail in practice. Packaging validation answers **“can this context deploy?”** Evaluation answers **“does the loaded context change agent behavior, and what does it cost?”**

## Separation of concerns

| Question | Mechanism | Examples |
|----------|-----------|----------|
| Is the package structurally valid? | Static validation | OKF frontmatter, links, APM primitives, portable references |
| Is the context small enough? | Context budgets | always-on bytes, skill catalog bytes, largest skill body |
| Does the agent follow the rule? | Behavioral evals | reads `DESIGN.md` before UI edits, runs validation after OKF edits |
| Must the rule allow no exceptions? | Deterministic enforcement | CI checks, hooks, secret scanning, consumer runtime policy |

Behavioral evals are integration tests for the harness. They assert observable intermediate behavior — files read, files written, commands run, final evidence — rather than only whether a broad coding task eventually passed.

## Context as a budget

Every always-on rule competes with the actual task. The harness therefore treats context as a budgeted artifact:

- Always-on instructions have a strict byte budget.
- Skill catalog descriptions have a separate budget because names/descriptions are visible even when bodies are lazy-loaded.
- Long procedures and reference material belong in skills or `references/`, not in root instructions.
- Budgets are packaging guardrails, not exact token accounting; model tokenizers differ.

## Guidance vs enforcement

Most rules should remain guidance. Models need room for exceptions and judgment. A rule becomes a deterministic enforcement candidate only when violating it is unambiguous and expensive:

- **guidance** — contextual principles such as minimal diffs or communication style;
- **partially-enforceable** — some invariants can be checked, such as committed secrets or OKF structure;
- **consumer-enforced** — the generic harness cannot know the concrete test, UI path, RBAC model, or CLI contract, so the consumer must wire enforcement locally.

`evals/enforcement.yaml` records the classification for every harness rule. It is a design contract, not proof that enforcement already exists in consumers.

## Eval maturity model

1. **Artifact evals** run on every PR: scenario schema, enforcement coverage, context budgets, evaluator self-tests.
2. **Trace evals** replay normalized agent logs offline and produce deterministic pass/fail evidence.
3. **Live-agent evals** execute realistic prompts in fixture repos. Because models are nondeterministic, single runs are diagnostic; repeated aggregate pass rates are the release signal.
4. **Harness2 feedback** uses eval failures, user corrections, and recurring friction to propose rule or enforcement changes.

The first maturity goal is a small, stable eval suite that is cheap enough to run often. A large scenario corpus without reliable traces is less useful than a few calibrated scenarios.
