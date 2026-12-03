---
name: Add a Workflow Output
description: Steps for exposing a new output from publish.yml or release.yml to the calling workflow.
---

# Add a Workflow Output

Rules this follows: [Caller Contract](../../rules/caller-contract.md).

## Steps

1. **Write it from a step.** In a step with an `id`, append `{name}={value}` to
   `"$GITHUB_OUTPUT"` on every path the step takes, including the early-stop paths, so the
   output is never missing.
2. **Lift it to the job.** Add it under the job's `outputs:` as
   `${{ steps.{id}.outputs.{name} }}` (`jobs.release` in Publish, `jobs.build` or
   `jobs.release` in Release).
3. **Lift it to the workflow.** Add it under `on.workflow_call.outputs` with a
   `description` and `value: ${{ jobs.{job}.outputs.{name} }}`.
4. **Update the agent doc.** Add it to the outputs invariant in
   [Publish Workflow](../../workflows/publish-workflow.md) or
   [Release Workflow](../../workflows/release-workflow.md).
5. **Update the README.** `README.md` documents no outputs today; when callers are meant to
   read the new one, document it there in the same commit.
6. **Check it.** Read it from one caller's run before relying on it everywhere.
