---
name: harness-rules
description: Apply when loading, authoring, or deploying portable Harness Rules from the OKF v0.2 bundle. Use for cross-project agent context, OKF conformance, or mirroring harness-rules to APM instructions — not for editing Cursor rules directly.
---

# Harness Rules Skill

Portable **Harness Rules** from `okf/harness-rules/` — harness-agnostic, not Cursor-specific.

## When to Use

- Consume or write harness rules
- Apply OKF v0.2 + harness rules model
- Mirror OKF → APM instructions

To **add this package to another repo**, use skill `integrating-development-harness` and playbook [Consumer Integration](/okf/guides/consumer-integration.md).

## Do Not

- Do **not** maintain harness rules directly in `.cursor/rules/` — those are generated targets
- Do **not** put project-specific rules in the harness package

## Model

1. **Source:** `okf/harness-rules/*.md` (`type: Harness Rule`)
2. **APM:** `.apm/instructions/*.instructions.md`
3. **Targets:** `.cursor/rules/`, `.github/instructions/` (generated via `apm install`)

See [Harness Rules — Model](/okf/concepts/harness-rules-model.md) for tiers (meta → engineering → UI patterns → process).

v0.7 adds: view navigation/drilldowns, CRUD completeness, user feedback, integration path verification, CLI agent friendly.

After substantial work in a **consumer** repo, use skill `harness2-improvement-proposal` to draft package improvements (Harness2 loop).

All bundle text is English — see [English Language](/okf/harness-rules/english-language.md).

## Spec

https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md
