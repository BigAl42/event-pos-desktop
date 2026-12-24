---
name: planning-and-specifying-changes
description: Plan non-trivial changes before implementation. Use for multi-file features, schema/API changes, migrations, ambiguous requirements, risky refactors, or requested implementation plans.
---

# Planning and Specifying Changes

Use this skill to make complex work explicit before code changes. The goal is not more documentation; it is fewer wrong turns, clearer approval points, and validation criteria that survive implementation.

## When to plan

Create a lightweight plan when any of these are true:

- Multiple files, systems, or repositories are affected
- Data, schema, API, auth, deployment, or billing behavior changes
- The request is ambiguous or has meaningful tradeoffs
- The operation is hard to reverse or affects production data
- The user asks for a plan, proposal, migration, or rollout strategy
- Prior agent work drifted because the target was underspecified

Skip heavy planning for small obvious fixes, one-line corrections, and well-understood repetitive tasks.

## Specify the outcome first

Before implementation detail, write the **what** and **why**:

1. User-visible or operational outcome
2. Acceptance criteria that can be checked
3. Explicit non-goals / out-of-scope items
4. Constraints from the user, project rules, harness rules, privacy, cost, and compatibility
5. Open questions that materially change the design

Ask focused questions only when the answer changes the design or risk profile. Otherwise state a reasonable assumption in the plan.

## Plan the implementation

Keep the plan short but concrete:

```markdown
## Plan

- Outcome:
- Acceptance criteria:
- Affected files/systems:
- Data/API/schema impact:
- Implementation steps:
- Validation commands/evidence:
- Rollout/rollback:
- Out of scope:
- Open questions/assumptions:
```

Use real file paths and existing component or command names after inspecting the repository. Do not invent architecture. Read the relevant `AGENTS.md`, `okf/` concepts, `DESIGN.md`, and project rules before writing the plan.

## Approval boundaries

Ask before implementing when the plan involves:

- destructive or irreversible operations
- production data or deployment behavior
- security/privacy policy changes
- large refactors or multiple valid architectures
- meaningful extra cost, child sessions, or long-running automation

For ordinary implementation work, communicate the plan and proceed unless the user steering says otherwise.

## Execute against the plan

- Implement in small, coherent slices.
- Keep scope aligned with the plan; do not silently expand it.
- If reality invalidates the plan, update the plan or tell the user before continuing.
- If the implementation goes wrong, prefer reverting to a clean state and rerunning a sharpened plan over endless local patching.
- Validate each acceptance criterion and report which evidence proves it.

## Spec artifacts

Only persist a spec file when the project or user wants durable documentation. Do not commit throwaway plans by default. If the consumer has a specs or plans convention, follow it; otherwise the conversation or PR description may be enough.

## Anti-patterns

- Writing a large spec for a trivial fix
- Planning without reading the repository
- Hiding open questions inside confident prose
- Treating the plan as immutable when facts change
- Claiming completion without mapping evidence to acceptance criteria
