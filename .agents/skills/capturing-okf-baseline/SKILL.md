---
name: capturing-okf-baseline
description: >-
  Bootstrap or fully resync an English OKF v0.2 bundle under okf/. Use when
  first setting up OKF, after a major architecture reset, or when most domains
  are missing or stale. Prefer updating-okf-knowledge for incremental changes.
user-invocable: true
---

# Capturing OKF Baseline

Produce a conformant OKF v0.2 bundle agents can navigate before structural work.

Playbook index: [OKF bundle operations](/okf/guides/okf-bundle-operations.md). Harness rule: `okf-knowledge-workflow`.

## When to use

- First-time `okf/` setup or wholesale resync after large architecture shifts.
- User asks to document current system state in Open Knowledge Format.
- Many domain folders missing, or concepts contradict code across most of the tree.

Use skill `updating-okf-knowledge` for single-feature or narrow domain follow-ups.

## Language

Write **all** concept titles, descriptions, bodies, indexes, and `okf/log.md` in **English** (harness rule `english-language`). Keep product locale only in identifiers (routes, module names, UI labels cited as facts).

## Steps

1. **Ensure layout** under `okf/`:
   - Root `index.md` with `okf_version: "0.2"` when the repo adopts v0.2
   - Root `log.md` (directory update log)
   - One folder per **product domain** (not one mega “misc” tree); each folder has `index.md`
   - Derive domain folder names from modules, bounded contexts, or existing docs — do not copy another repo’s folder list

2. **Harvest sources** (facts only; do not invent policy):
   - `AGENTS.md`, project rules, README architecture sections
   - Pure domain libraries, schema/migration artifacts, public API surfaces
   - Executable specs in tests or scripts where they encode contracts
   - Product docs and handbooks — **densify** into concepts; do not paste verbatim marketing copy

3. **Author concepts** — one file per concept, YAML frontmatter at minimum:
   ```yaml
   ---
   type: <Domain Boundary|Module|Metric|Table|Playbook|Constraint|Reference|API Route>
   title: <English title>
   description: <One English sentence>
   resource: file://path/to/primary-source
   tags: [domain-tag]
   status: active
   sources:
     - path: path/to/source
   generated:
     by: agent:okf-baseline
     at: <ISO-8601 UTC>
   ---
   ```

4. **Priority order** (typical):
   1. Domain boundaries and what must stay isolated
   2. Auth, ACL, tenancy, sharing
   3. Persistence schema and migration constraints
   4. Core metrics and calculation boundaries
   5. Deploy, ops, and agent-facing runbooks

5. **Wire indexes**: each folder `index.md` lists child concepts with one-line descriptions and relative links; root `index.md` lists domains.

6. **Log**: append a dated English section to `okf/log.md` describing the baseline pass.

7. **Validate**: run skill `validating-okf-bundle`. Fix until green.

## Do not

- Replace project rules or end-user handbook with OKF — harvest and link
- Store secrets, env values, or user data in the bundle
- Merge unrelated bounded contexts into one vague namespace

## Boundary

Domain folder names, validator command, and harvest paths stay documented in the target repo’s `AGENTS.md`.