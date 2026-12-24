---
name: add-workflow-output
description: Steps for exposing a new output from publish.yml or release.yml to the calling workflow. Use when a caller must read a value a run produces.
metadata:
  tags: agents/skill area/workflows
  related: "caller-contract publish-workflow release-workflow"
  updated: "2026-12-24"
---

# Add a Workflow Output

Outcome: a new `workflow_call` output that is set on every path a run takes.

## When to Use

- Exposing a value from `.github/workflows/publish.yml` or `.github/workflows/release.yml` to the calling workflow.

## Prerequisites

- A change on `master` is live for every caller at once. Callers use `@master`; there is no tag to stage behind.
- Never rename or remove an existing input or output without first updating every caller.
- Pass event and input values through `env:`, never as `${{ }}` inside a `run:` script.

## Steps

1. **Write it from a step.** In a step with an `id`, append `{name}={value}` to `"$GITHUB_OUTPUT"` on every path the step takes, including the early-stop paths, so the output is never missing.
2. **Lift it to the job.** Add it under the job's `outputs:` as `${{ steps.{id}.outputs.{name} }}` (`jobs.release` in Publish, `jobs.build` in Release, which already lifts `tag` and `release`).
3. **Lift it to the workflow.** Add it under `on.workflow_call.outputs` with a `description` and `value: ${{ jobs.{job}.outputs.{name} }}`.
4. **Update the agent doc.** Add it to the outputs invariant in `.agents/workflows/publish-workflow.md` or `release-workflow.md`.
5. **Update the README.** `README.md` documents no outputs today. When callers are meant to read the new one, document it there and in the matching `skills/actions-call-*-workflow/SKILL.md`, which list the outputs, in the same commit.

## Verification

- Read the output from one caller's run before relying on it everywhere.

## Related

- [Add a Workflow Input](../add-workflow-input/SKILL.md)
