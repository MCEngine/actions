---
name: Add a Workflow Input
description: Steps for adding an input to publish.yml or release.yml without changing the behavior of existing callers. Use when a caller needs a new option.
tags:
  - agents/skill
  - area/workflows
related:
  - "[[caller-contract]]"
  - "[[publish-workflow]]"
  - "[[release-workflow]]"
updated: 2026-12-04
---

# Add a Workflow Input

Outcome: a new `workflow_call` input that existing callers do not need to pass.

## When to Use

- Adding an input to `.github/workflows/publish.yml` or `.github/workflows/release.yml`.

## Prerequisites

- Read [[caller-contract#^contract-rules|the caller contract rules]].

## Steps

1. **Declare it.** Add the input under `on.workflow_call.inputs` in `.github/workflows/publish.yml` or `release.yml`, with a `description`, a `type`, `required: false` and a `default` that keeps today's behavior.
2. **Read it through `env:`.** In the step that uses it, map `${{ inputs.{name} }}` to an environment variable and use the variable in `run:`, as `BUILD_TASK` and `ASSEMBLE_TASK` do. A boolean that gates a step goes in the step's `if:` instead, as `publish-packages` and `publish-plugin-portal` do.
3. **Respect the skip gates.** Keep the step behind the same `if:` condition as its neighbours (`steps.release.outputs.publish == 'true'` in Publish, `steps.release.outputs.release == 'true'` in Release), so a run that has nothing to publish or release still stops early.
4. **Update the agent doc.** Add the input to [[publish-workflow]] or [[release-workflow]].
5. **Update the README.** Add a row to the matching input table in `README.md` in the same commit, and change the caller snippets only if callers must pass it.

## Verification

- Run the workflow from one caller before relying on it everywhere, as [[caller-usage#Checking a Change]] describes.

## Related

- [[add-caller-secret|Add a Caller Secret]]: when the new input gates a step that needs a secret.
