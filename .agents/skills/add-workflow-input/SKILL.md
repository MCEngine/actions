---
name: add-workflow-input
description: Steps for adding an input to publish.yml or release.yml without changing the behavior of existing callers. Use when a caller needs a new option.
metadata:
  tags: agents/skill area/workflows
  related: "caller-contract publish-workflow release-workflow"
  updated: "2026-12-24"
---

# Add a Workflow Input

Outcome: a new `workflow_call` input that existing callers do not need to pass.

## When to Use

- Adding an input to `.github/workflows/publish.yml` or `.github/workflows/release.yml`.

## Prerequisites

- A change on `master` is live for every caller at once. Callers use `@master`; there is no tag to stage behind.
- Never rename or remove an input or output, and never widen the permissions a caller must grant, without first updating every caller.
- Both workflows assume `project-version` in `gradle.properties`, default branch `master`, `release/{version}` branches, `v{version}` tags and `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md`. Keep that.
- Pass event and input values through `env:`, never as `${{ }}` inside a `run:` script.

## Steps

1. **Declare it.** Add the input under `on.workflow_call.inputs` in `.github/workflows/publish.yml` or `release.yml`, with a `description`, a `type`, `required: false` and a `default` that keeps today's behavior.
2. **Read it through `env:`.** In the step that uses it, map `${{ inputs.{name} }}` to an environment variable and use the variable in `run:`, as `BUILD_TASK` and `ASSEMBLE_TASK` do. A boolean that gates a step goes in the step's `if:` instead, as `publish-packages` and `publish-plugin-portal` do.
3. **Respect the skip gates.** Keep the step behind the same `if:` condition as its neighbours (`steps.release.outputs.publish == 'true'` in Publish, `steps.release.outputs.release == 'true'` in Release), so a run that has nothing to publish or release still stops early.
4. **Update the agent doc.** Add the input to `.agents/workflows/publish-workflow.md` or `release-workflow.md`.
5. **Update the README.** Add a row to the matching input table in `README.md` and in `skills/actions-call-publish-workflow/SKILL.md` or `skills/actions-call-release-workflow/SKILL.md` in the same commit, and change the caller snippets only if callers must pass it.

## Verification

- Run the workflow from one caller before relying on it everywhere, for example by pointing its `uses:` at your branch instead of `@master`. There is no local build or test.

## Related

- [Add a Caller Secret](../add-caller-secret/SKILL.md): when the new input gates a step that needs a secret.
