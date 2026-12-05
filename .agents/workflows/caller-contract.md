---
name: Caller Contract
description: Rules for changing the reusable workflows in MCEngine/actions without breaking the plugin repositories that call them.
tags:
  - agents/domain
  - area/workflows
related:
  - "[[caller-usage]]"
source-paths:
  - .github/workflows/publish.yml
  - .github/workflows/release.yml
  - README.md
updated: 2026-12-04
---

# Caller Contract

The inputs, outputs, required permissions, secrets and caller conventions of both workflows are a contract with every caller. Facts about how callers reach this repository are in [[caller-usage]].

## Rules

- **A change on `master` is live for every caller at once.** Prefer additive changes: a new input gets a default that keeps today's behavior. ^additive-rule
- **Never rename or remove an input or output** without first updating every caller.
- **Never widen the permissions a caller must grant** without updating every caller's thin workflow, since a missing permission fails their run.
- **Keep `README.md` in step.** A new or changed input updates the README input table and, if callers must change, the caller snippets in the same commit.
- **Keep the caller conventions stable.** Both workflows assume `project-version` in `gradle.properties`, a `master` default branch, `release/{version}` branches with no `v`, `v{version}` tags, and changelogs at `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md`.
- **Pass event values through `env:`**, never by interpolating `${{ }}` into a `run:` script, as both workflows already do.

^contract-rules

## Related

- [[publish-workflow|Publish Workflow]]: Publish inputs, outputs and permissions.
- [[release-workflow|Release Workflow]]: Release inputs, outputs and permissions.
