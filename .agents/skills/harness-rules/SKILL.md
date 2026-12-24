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

To **add this package to another repo**, use skill `integrating-development-harness` and playbook [Consumer Integration](references/consumer-integration.md).

## Do Not

- Do **not** maintain harness rules directly in `.cursor/rules/` — those are generated targets
- Do **not** put project-specific rules in the harness package

## Model

1. **Source:** `okf/harness-rules/*.md` (`type: Harness Rule`)
2. **APM:** `.apm/instructions/*.instructions.md`
3. **Targets:** `.cursor/rules/`, `.github/instructions/` (generated via `apm install`)

## Portable skill references

Do not markdown-link `/okf/...` or bare harness-package paths such as `okf/guides/...` from `SKILL.md`; those targets do not necessarily exist at the consumer repository root. When a skill needs a package guide or reference document, add a relative symlink under that skill's `references/` directory pointing at the canonical `okf/` file and link to the symlink target relatively. APM dereferences these symlinks when deploying, so consumers receive regular files. References to the consumer's own `okf/` knowledge bundle remain valid. `python3 scripts/validate-okf.py` checks this pattern.

## Producer release checklist

When bumping `version:` in `apm.yml` and consumer docs (`#vX.Y.Z`):

1. Merge release PR to `main`
2. `git tag -a vX.Y.Z <merge-commit> -m "vX.Y.Z: …"` and `git push origin vX.Y.Z`
3. Confirm `git ls-remote --tags origin refs/tags/vX.Y.Z`

A version bump **without** the tag breaks consumer `apm install`. See [Harness Deployment](references/harness-deployment.md#producer-release-semver-tag).

See [Harness Rules — Model](references/harness-rules-model.md) for tiers (meta → engineering → UI patterns → process).

v0.7 adds: view navigation/drilldowns, CRUD completeness, user feedback, integration path verification, CLI agent friendly.

v0.8 adds: OKF skills (baseline, update, validate) and `maintaining-living-project-summary`; guide [OKF Bundle Operations](references/okf-bundle-operations.md).

v0.8.1 adds: rule `list-catalog-ux`, guide form overlays on lists, skill `building-skills-from-patterns`, ops IA in view navigation.

v0.9.0 adds: agent engineering skill bundle — see [Agent Engineering Skills](references/agent-engineering-skills.md).

v0.9.1 sharpens `mobile-web-shell`; dedupe checklist in `authoring-project-rules` / `integrating-development-harness`.

v0.10.0 adds: rule `secrets-and-crypto-hygiene`, guides `post-quantum-readiness`, `crypto-inventory-template`; PQC checklist in skill `auditing-security`.

v0.11.0 adds: deployed `agent-principles`, portable skill references, producer OKF/APM validation, automated `latest`, and producer lockfile hygiene.

v0.12.0 adds: behavioral eval scenarios, context budgets, enforcement classification, normalized trace evaluation, and skill `evaluating-harness-behavior`.

v0.12.1 makes `evaluating-harness-behavior` consumer-aware: trace replay uses the materialized `apm_modules` evaluator path, while scenario authoring stays in the producer checkout.

v0.13.0 adds: hard invariants and enforcement authoring, planning/specification for non-trivial changes, data migration safety, and loop/cost budgets.

After substantial work in a **consumer** repo, use skill `harness2-improvement-proposal` to draft package improvements (Harness2 loop).

All bundle text is English — see [English Language](references/english-language.md).

## Spec

https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md
