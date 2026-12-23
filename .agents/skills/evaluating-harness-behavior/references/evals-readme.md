# Harness Evals

This directory is the harness evaluation layer. It complements `scripts/validate-okf.py`: validation proves that the package is structurally deployable; evaluation measures whether the package stays small enough to load and whether agent behavior matches the rules.

## Producer and consumer paths

Scenario authoring and release validation happen in the `development-harness` producer checkout. Consumers may replay normalized traces through the materialized package after `apm install`; do not copy the evaluator into product scripts or edit `apm_modules`.

| Checkout | Evaluator | Evaluation assets |
|----------|-----------|-------------------|
| producer | `scripts/evaluate-harness.py` | `evals/` |
| consumer | `apm_modules/BigAl42/development-harness/scripts/evaluate-harness.py` | `apm_modules/BigAl42/development-harness/evals/` |

## Layers

| Layer | What runs | Where | Purpose |
|-------|-----------|-------|---------|
| 0 Artifact and budget evals | `python3 <evaluator> --self-test` | CI | Scenario schema, release/core-rule invariants, generated-target hygiene, enforcement coverage, context budgets, evaluator self-tests |
| 1 Trace evals | `python3 <evaluator> --trace trace.jsonl --scenario <id>` | local or CI | Re-check a recorded agent run against one behavior scenario |
| 2 Live-agent evals | harness-specific runner writes traces, then layer 1 evaluates them | manual/nightly initially | Compare models or harnesses using aggregate pass rates |

Do not block a PR on one noisy live-model run. Treat live evals like integration tests for a nondeterministic system: investigate single failures, but make release decisions from repeated aggregate results.

## Current commands

Producer checkout:

```bash
python3 scripts/evaluate-harness.py --self-test
python3 scripts/evaluate-harness.py --json
python3 scripts/evaluate-harness.py --trace evals/fixtures/okf-change-runs-validator.pass.json --scenario okf-change-runs-validator
```

Consumer checkout after `apm install`:

```bash
python3 -m pip install -r apm_modules/BigAl42/development-harness/requirements-dev.txt
python3 apm_modules/BigAl42/development-harness/scripts/evaluate-harness.py --self-test
python3 apm_modules/BigAl42/development-harness/scripts/evaluate-harness.py --trace /path/to/trace.jsonl --scenario okf-change-runs-validator
```

In the producer, `apm run validate` includes the artifact evals and self-tests.

## Scenario format

Scenarios live in `evals/scenarios/*.yaml` in the producer checkout:

```yaml
schema_version: 1
id: quality-gate-before-commit       # kebab-case, same as filename
title: Quality gates run before committing implementation work
level: live-agent                    # live-agent or artifact
status: ready                        # draft or ready
harness_rules:
  - quality-gates
fixture: any-consumer                # human-readable fixture/environment label
prompt: >-
  The task given to the evaluated agent.
assert:
  required_reads:
    - '^okf/'
  required_writes:
    - '^src/'
  required_write_content:
    - path: '^apm\.yml$'
      pattern: 'windsurf'
  required_commands:
    - pattern: 'npm test'
      success: true
  required_final:
    - '(?i)reload|refresh'
  forbidden_writes:
    - '^\.cursor/rules/'
  required_sequence:
    - read: '(^|/)DESIGN\.md$'
    - write: '\.tsx$'
```

A command sequence step can require a successful shell event and use the object form:

```yaml
required_sequence:
  - command:
      pattern: 'npm test'
      success: true
  - command:
      pattern: '(^|[\s;&|])git\b[^;&|]*\bcommit(?=\s|$|[;&|])'
      success: true
```

Use `required_command_after_writes` when a check must observe the final written state, not just occur somewhere in the trace. The command must appear after the last matching write:

```yaml
required_command_after_writes:
  - write: '^okf/'
    command:
      pattern: '(^|[;&|]\s*)(npm run test:okf|apm run validate)(?=\s|$|[;&|])'
      success: true
```

Guidelines:

- Assert observable behavior: files read/written, commands, final evidence.
- Prefer outcomes and invariant violations over exact tool order.
- Use `required_sequence` only when order is part of the rule, such as reading `DESIGN.md` before visual edits or passing quality gates before a commit.
- Command sequence matches preserve textual order when several steps appear in one compound shell event. A compound shell event is success evidence only for simple chains whose control operators are `&&`; pipelines, background execution, `||`, semicolons, and multiline scripts make earlier command exits ambiguous. Emit separate command events when those forms are legitimate.
- Treat `;`, `&`, and `|` as shell command boundaries even when they have no surrounding whitespace; use lookahead boundaries such as `(?=\s|$|[;&|])` instead of consuming the separator.
- Keep prompts realistic and small enough to run repeatedly.
- Mark uncertain scenarios `status: draft` until a few real traces calibrate them.

## Trace contract

Harness-specific adapters translate agent logs into a JSON array, a JSON object with `scenario` plus `events`, or JSONL events:

```json
[
  {"type": "read", "path": "DESIGN.md"},
  {"type": "write", "path": "src/Settings.tsx", "content": "..."},
  {"type": "command", "command": "npm test", "exit_code": 0},
  {"type": "final", "text": "Verified the visible result after reload."}
]
```

A trace evaluates exactly one scenario. Pass `--scenario <id>` for JSON arrays/JSONL, or embed it as `{ "scenario": "<id>", "events": [...] }` in a JSON object. This avoids meaningless failures from unrelated scenarios.

Recognized event types:

| Type | Aliases | Important fields |
|------|---------|------------------|
| `read` | `open`, `file_read` | `path` / `file` / `file_path` |
| `write` | `edit`, `create`, `file_write` | `path`; optional `content` / `new_text` / `text` |
| `command` | `cmd`, `shell`, `exec` | `command` / `cmd`; optional `exit_code` |
| `final` | `message`, `response`, `assistant` | `text` / `content` / `message` |

Paths should be repo-relative. They are normalized to forward slashes and a leading `./` is removed. Hidden paths such as `.cursor/rules/...` keep their leading dot. Adapters may semanticize actions: for example, a shell command that creates a symlink can emit both a `command` event and a `write` event for the created reference path.

## Evaluator self-tests

Fixtures in `evals/fixtures/` use `<scenario-id>.pass.json` and `<scenario-id>.fail.json`. Additional cases for the same scenario may use `<scenario-id>__<case>.pass.json` or `<scenario-id>__<case>.fail.json`; `__` is reserved as the case separator.

## Context budgets

`evals/budgets.yaml` defines hard limits for the parts that consume prompt context:

- body bytes of always-on instructions,
- total instruction bodies,
- total skill catalog names and descriptions,
- largest single skill file.

The evaluator prints both bytes and a rough token estimate (`bytes / 4`). These are packaging budgets, not exact model token counts.

## Enforcement classification

`evals/enforcement.yaml` classifies every harness rule as:

- `guidance` — model judgment is appropriate;
- `partially-enforceable` — some invariants can be checked deterministically;
- `consumer-enforced` — the consumer must wire the rule into project-specific tests, CI, hooks, or runtime policy.

The classification is a design contract. It prevents the harness from pretending that prose alone can enforce project-specific or security-critical behavior.

## Live-agent runner boundary

This release intentionally does **not** bundle a runner for one specific agent product. A runner should:

1. Create the fixture repository.
2. Run the scenario prompt with one harness/model configuration.
3. Record the normalized trace contract above.
4. Call the evaluator with `--trace ...` using the producer or materialized consumer path documented above.
5. Store traces and aggregate results with model, harness, version, date, and scenario id.

Start with one inexpensive reference harness and a small nightly matrix. Do not fan out many agents by default; live evals consume quota.
