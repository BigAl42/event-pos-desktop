---
name: evaluating-harness-behavior
description: >-
  Maintain and run harness behavioral evals, context budgets, traces, and
  enforcement classification. Use when changing harness rules, eval scenarios,
  or investigating whether agents follow the harness.
user-invocable: true
---

# Evaluating Harness Behavior

Use the playbook [Evaluating Harness Behavior](references/evaluating-harness-behavior.md), concept [Harness Evaluation](references/harness-evaluation.md), and the [trace schema](references/evals-readme.md).

## When

- Adding or changing harness rules, skills, or context budgets
- Adding/calibrating scenarios under `evals/scenarios/`
- Replaying an agent trace to verify rule-following behavior
- Deciding whether a rule should stay guidance or become deterministic enforcement

## Do

1. Run the artifact self-test:
   - Producer: `python3 scripts/evaluate-harness.py --self-test`.
   - Consumer after `apm install`: install the evaluator dependency with `python3 -m pip install -r apm_modules/BigAl42/development-harness/requirements-dev.txt`, then run `python3 apm_modules/BigAl42/development-harness/scripts/evaluate-harness.py --self-test`.
2. Keep always-on context small; check the printed byte budgets.
3. Assert observable behavior in traces: reads, writes, commands, final evidence.
4. Prefer outcome invariants over exact tool order; use `required_sequence` only when ordering is the rule and `required_command_after_writes` when a check must observe final writes.
5. Classify every harness rule in `evals/enforcement.yaml` when adding or removing rules.
6. Treat one live-model failure as evidence to investigate, not as a stable regression signal.
7. Feed recurring failures into skill `harness2-improvement-proposal`.

## Do not

- Do not use evals as an excuse to add more always-on prose.
- Do not block releases on a single nondeterministic live-agent run.
- Do not fan out many child agents for eval matrices by default; they consume quota.
- Do not encode project-specific test commands or product behavior into the portable harness package.

## Boundary

The evaluator validates scenario structure, context budgets, enforcement coverage, and normalized traces. Scenario authoring happens in the producer repo; consumers can replay traces through the materialized package under `apm_modules/BigAl42/development-harness` without copying the evaluator into product scripts. Product-specific live-agent runners belong in consumers or a separate automation layer until the trace contract has been calibrated.
