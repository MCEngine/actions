---
name: Add a Workflow Output
description: Steps for exposing a new output from publish.yml or release.yml to the calling workflow. Use when a caller must read a value a run produces.
tags:
  - agents/skill
  - area/workflows
related:
  - "[[caller-contract]]"
  - "[[publish-workflow]]"
  - "[[release-workflow]]"
updated: 2026-12-04
---

# Add a Workflow Output

Outcome: a new `workflow_call` output that is set on every path a run takes.

## When to Use

- Exposing a value from `.github/workflows/publish.yml` or `.github/workflows/release.yml` to the calling workflow.

## Prerequisites

- Read [[caller-contract#^contract-rules|the caller contract rules]].

## Steps

1. **Write it from a step.** In a step with an `id`, append `{name}={value}` to `"$GITHUB_OUTPUT"` on every path the step takes, including the early-stop paths, so the output is never missing.
2. **Lift it to the job.** Add it under the job's `outputs:` as `${{ steps.{id}.outputs.{name} }}` (`jobs.release` in Publish, `jobs.build` in Release, which already lifts `tag` and `release`).
3. **Lift it to the workflow.** Add it under `on.workflow_call.outputs` with a `description` and `value: ${{ jobs.{job}.outputs.{name} }}`.
4. **Update the agent doc.** Add it to the outputs invariant in [[publish-workflow]] or [[release-workflow]].
5. **Update the README.** `README.md` documents no outputs today. When callers are meant to read the new one, document it there in the same commit.

## Verification

- Read the output from one caller's run before relying on it everywhere.

## Related

- [[add-workflow-input|Add a Workflow Input]]
