---
name: integrating-development-harness
description: >-
  Integrate BigAl42/development-harness into a consumer repo via APM (apm.yml,
  install, compile, dedupe local rules). Covers Cursor, Devin (windsurf target),
  and .agents/skills layout. Use when adding or upgrading the harness dependency.
---

# Integrating development-harness

Follow the playbook [Consumer Integration](references/consumer-integration.md). Deploy policy: [Consumer Harness Policy](references/consumer-harness-policy.md).

## When

- User asks to add/upgrade `BigAl42/development-harness`
- Repo has no `apm.yml` harness dep yet, or pin is outdated
- Local rules heavily duplicate portable principles
- User mentions Devin Desktop / Devin CLI

## Do

1. Ensure APM CLI: `curl -sSL https://aka.ms/apm-unix | sh` if `apm` missing  
2. Create/update root `apm.yml`:
   - `dependencies.apm`: `BigAl42/development-harness#v0.12.1` (or newer tag the user names)
   - Default `targets: [cursor]`; add `windsurf` when the user uses **Devin Desktop**  
3. Run `apm install`, then `apm compile --validate`, then `apm compile`  
4. Commit `apm.yml` and `apm.lock.yaml`  
5. Deduplicate local `.cursor/rules/` and `AGENTS.md` using the playbook checklist; use skill `authoring-project-rules` dedupe checklist  
6. Harness skills land in **`.agents/skills/`** — remove duplicate copies under `.cursor/skills/` with the same `name:`  
7. Put **new project-only** skills under `.agents/skills/` (or `.cursor/skills/` when Cursor-only per policy)  
8. Keep concrete quality-gate **commands** and stack/domain rules in the consumer  
9. If UI product and root `DESIGN.md` is missing, use skill `authoring-design-md` (ask if unclear)  
10. Document deploy Strategy A or B in consumer README (one sentence)  
11. Open a PR: harness dep + dedupe summary; no unrelated product work  

## Devin notes

- APM target name is `windsurf`, not `devin`  
- `AGENTS.md` auto-context is ~16 KiB on Devin — keep always-on text lean; use skills for situational flows  
- Devin can import `.cursor/rules` — `windsurf` + `compile` is still recommended for Devin-primary repos  

## Do not

- Hand-edit generated harness deploy files  
- Put project commands, domain paths, or product colors into the harness package  
- Create full `okf/` baseline unless the user asks  
- Use `.cursor/skills/` as the only home for portable project skills when Devin or Codex are in scope  

## Priority

User instruction > consumer project rules / `AGENTS.md` > harness rules > best practices.

## Related

- Playbook: [Consumer Integration](references/consumer-integration.md)
- Reference: [Harness targets and .agents layout](references/agents-directory-layout.md)
- Skill `authoring-design-md` — consumer `DESIGN.md`  
- [Harness Deployment](references/harness-deployment.md)
- Skill `harness-rules` — authoring/maintaining the harness package itself  
- Skill `authoring-project-rules` — consumer `.mdc` without dupes
