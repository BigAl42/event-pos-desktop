---
name: authoring-invariants
description: Create or review hard invariants and choose enforcement. Use when adding safety constraints or deciding whether prose needs CI, hooks, deny rules, sandboxing, or human approval.
---

# Authoring Invariants

Use this skill to separate true non-negotiables from ordinary guidance and to wire each invariant to an honest enforcement mechanism.

## When to use

- Adding a safety, privacy, data, deployment, or generated-file constraint
- Writing or reviewing `INVARIANTS.md`, `AGENTS.md`, project rules, CI checks, or hooks
- A rule uses words like “always”, “never”, or “must not”
- A violation would be costly, irreversible, security-sensitive, or hard to detect later

## Process

1. **Inventory the constraint** — write the exact behavior that must always or never happen. Avoid vague goals such as “be safe” or “use best practices”.

2. **Test whether it is really invariant**:
   - Does any legitimate exception exist?
   - Is the blast radius severe or irreversible?
   - Can the constraint be stated as a checkable fact?
   - Would a human want this enforced even when the model believes an exception applies?

   If exceptions are normal, keep it as guidance rather than inflating the invariant list.

3. **Write the invariant record**:

   | Field | Content |
   |-------|---------|
   | Invariant | One sentence: what must always or never be true |
   | Scope | Paths, environments, operations, roles, or data classes |
   | Enforcement | Test, CI job, hook, deny rule, sandbox, runtime policy, branch protection, or documented human gate |
   | Failure response | Stop, ask, roll back, block merge, alert, or escalate |
   | Exception path | Who can approve, scope of approval, and where it is recorded |

4. **Choose the weakest sufficient enforcement**:
   - **Guidance** — judgment and exceptions are expected
   - **Validation sensor** — tests/CI detect violations before merge or deploy
   - **Hook/deny rule/sandbox** — tooling prevents the action in the agent loop
   - **Branch protection/review** — a human or protected branch has the final word
   - **Runtime/policy boundary** — production infrastructure prevents the operation

5. **Do not call prose enforcement**. Text in `AGENTS.md`, rules, or skills can steer behavior, but it is not deterministic. If the invariant must hold every time, add a check or hard boundary — or explicitly classify it as only guidance.

6. **Implement in the consumer**. Keep the portable rule generic; put concrete commands, paths, hook configuration, and environment names in the consumer repo. Prefer a small number of high-value invariants over a long list nobody can operationalize.

7. **Verify the enforcement** — cause a safe test violation when practical and confirm the mechanism blocks or reports it. A CI job that no merge requires is not enforcement.

## Review checklist

- Is the invariant small, durable, and explicit?
- Is the enforcement mechanism named and actually wired?
- Is the failure response clear?
- Is there an approved exception path for rare emergencies?
- Are generated files, production data, secrets, and branch protection covered where relevant?
- Did the change avoid duplicating normal style or architecture guidance?

## Anti-patterns

- Turning every convention into an invariant
- Adding another prose warning where a deterministic check is needed
- Blocking agents without explaining why or how to escalate
- Project-specific paths or product nouns in the portable harness package
