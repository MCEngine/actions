---
name: Add a Workflow Input
description: Steps for adding an input to publish.yml or release.yml without changing the behavior of existing callers.
---

# Add a Workflow Input

Rules this follows: [Caller Contract](../../rules/caller-contract.md).

## Steps

1. **Declare it.** Add the input under `on.workflow_call.inputs` in
   `.github/workflows/publish.yml` or `release.yml`, with a `description`, a `type`,
   `required: false` and a `default` that keeps today's behavior.
2. **Read it through `env:`.** In the step that uses it, map `${{ inputs.{name} }}` to an
   environment variable and use the variable in `run:`, as `BUILD_TASK` and `ASSEMBLE_TASK`
   do. A boolean that gates a step goes in the step's `if:` instead, as `publish-packages`
   does.
3. **Respect the skip gates.** Keep the step behind the same `if:` condition as its
   neighbours (`steps.release.outputs.publish == 'true'` in Publish,
   `steps.release.outputs.release == 'true'` in Release), so a run that has nothing to
   publish or release still stops early.
4. **Update the agent doc.** Add the input to the flow in
   [Publish Workflow](../../workflows/publish-workflow.md) or
   [Release Workflow](../../workflows/release-workflow.md) when it changes a step.
5. **Update the README.** Add a row to the matching input table in `README.md` in the same
   commit, and change the caller snippets only if callers must pass it.
6. **Check it.** Run it from one caller before relying on it everywhere, as the
   [Repository Map](../../wiki/context/repository-map.md) describes.
