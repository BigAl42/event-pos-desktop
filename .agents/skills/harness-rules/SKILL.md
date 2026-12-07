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

## Producer release checklist

When bumping `version:` in `apm.yml` and consumer docs (`#vX.Y.Z`):

1. Merge release PR to `main`
2. `git tag -a vX.Y.Z <merge-commit> -m "vX.Y.Z: …"` and `git push origin vX.Y.Z`
3. Confirm `git ls-remote --tags origin refs/tags/vX.Y.Z`

A version bump **without** the tag breaks consumer `apm install`. See [Harness Deployment](/okf/reference/harness-deployment.md#producer-release-semver-tag).

See [Harness Rules — Model](/okf/concepts/harness-rules-model.md) for tiers (meta → engineering → UI patterns → process).

v0.7 adds: view navigation/drilldowns, CRUD completeness, user feedback, integration path verification, CLI agent friendly.

v0.8 adds: OKF skills (baseline, update, validate) and `maintaining-living-project-summary`; guide [OKF Bundle Operations](/okf/guides/okf-bundle-operations.md).

v0.8.1 adds: rule `list-catalog-ux`, guide form overlays on lists, skill `building-skills-from-patterns`, ops IA in view navigation.

v0.9.0 adds: agent engineering skill bundle — see [Agent Engineering Skills](/okf/guides/agent-engineering-skills.md).

v0.9.1 sharpens `mobile-web-shell`; dedupe checklist in `authoring-project-rules` / `integrating-development-harness`.

v0.10.0 adds: rule `secrets-and-crypto-hygiene`, guides `post-quantum-readiness`, `crypto-inventory-template`; PQC checklist in skill `auditing-security`.

After substantial work in a **consumer** repo, use skill `harness2-improvement-proposal` to draft package improvements (Harness2 loop).

All bundle text is English — see [English Language](/okf/harness-rules/english-language.md).

## Spec

https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md
