---
type: Playbook
title: Evaluating Harness Behavior
description: Maintain scenarios, evaluate traces, and turn eval failures into harness improvements
tags: [harness-rules, evaluation, behavioral-evals, playbook]
status: experimental
generated:
  by: agent/devin
  at: 2026-12-23T16:28:24Z
---

# Evaluating Harness Behavior

Use this playbook when changing harness rules, adding eval scenarios, or investigating whether the harness actually changes agent behavior. Scenario authoring happens in the producer checkout; consumers can replay traces through the materialized package after `apm install`.

## Run the artifact evals

Producer checkout:

```bash
python3 scripts/evaluate-harness.py --self-test
apm run validate
```

Consumer checkout after `apm install`:

```bash
python3 -m pip install -r apm_modules/BigAl42/development-harness/requirements-dev.txt
python3 apm_modules/BigAl42/development-harness/scripts/evaluate-harness.py --self-test
```

The artifact layer checks:

- scenario schema and coverage,
- release pin, core-rule, and generated-target invariants,
- enforcement classification coverage,
- context budgets,
- evaluator self-test fixtures.

## Evaluate a recorded trace

Normalize the agent run to the trace contract in the eval schema (`evals/README.md` in the producer, or skill reference `evals-readme.md` in consumers), then run the evaluator. Use `scripts/evaluate-harness.py` in the producer or `apm_modules/BigAl42/development-harness/scripts/evaluate-harness.py` in a consumer:

```bash
python3 <evaluator> --trace /path/to/trace.jsonl --scenario quality-gate-before-commit
```

A trace failure means the scenario's observable expectation was not met. It does not automatically prove the harness rule is wrong: first classify the cause.

## Triage a failing live eval

1. **Instruction missing** — the relevant rule/skill was not loaded or scoped correctly.
2. **Instruction ambiguous** — the rule does not state the observable behavior clearly enough.
3. **Wrong enforcement layer** — prose is being used for a rule that should be a consumer test, CI gate, hook, or runtime policy.
4. **Fixture unrealistic** — the eval environment lacks files or commands the rule expects.
5. **Assertion too brittle** — the scenario requires one exact path when several correct paths exist.
6. **Model variance** — the behavior is nondeterministic; repeat before drawing a release conclusion.

Fix the weakest layer first. Do not respond to every failure by adding more emphasis to prose.

## Add or calibrate a scenario

1. Pick one rule and one observable behavior.
2. Write a realistic prompt and fixture label in `evals/scenarios/<id>.yaml`.
3. Assert reads, writes, commands, final evidence, or ordering — not internal chain-of-thought.
4. Prefer invariants over exact sequences. Use `required_sequence` only when order matters and `required_command_after_writes` when a check must observe the final written state.
5. Add pass/fail fixtures when changing evaluator semantics.
6. Run the producer self-test `python3 scripts/evaluate-harness.py --self-test`.
7. After real traces, mark the scenario `ready` or tune it if correct agent behavior fails.

## Use live evals responsibly

- Start with one reference harness/model; expand the matrix only after traces are stable.
- Store harness version, model, date, scenario id, trace, and result.
- Use repeated aggregate pass rates for release decisions.
- Do not fan out many child agents by default: live evals consume quota.
- Quarantine or mark flaky scenarios `draft` instead of letting noise destroy trust.

## Feed Harness2

When a failure recurs across real sessions or evals, use skill `harness2-improvement-proposal` with the trace evidence. Good outcomes are:

- narrower or clearer rule text,
- a better skill trigger or reference,
- a context budget adjustment,
- a consumer-specific enforcement template,
- removal of a rule that no longer earns its context cost.
