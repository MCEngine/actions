---
name: add-caller-secret
description: Steps for making a reusable workflow read a new secret from the caller repository. Use when a new step needs a credential the caller holds.
metadata:
  tags: agents/skill area/workflows
  related: "caller-contract publish-workflow release-workflow"
  updated: "2026-12-24"
---

# Add a Caller Secret

Outcome: one step reads a caller secret, and callers without that secret are unaffected.

## When to Use

- A step in `.github/workflows/publish.yml` or `.github/workflows/release.yml` needs a secret from the caller repository.

## Prerequisites

- `publish.yml` declares its secrets under `on.workflow_call.secrets`, all with `required: false`. `release.yml` declares none. A caller passes a secret by name in its job.

- `GITHUB_TOKEN` and every `github.*` value belong to the caller repository.
- A change on `master` is live for every caller at once, so callers without the secret must keep working.

## Steps

1. **Read it in one step.** Map `${{ secrets.{NAME} }}` into that step's `env:` only, as the Gradle Plugin Portal step in `publish.yml` does with `GRADLE_PUBLISH_KEY` and `GRADLE_PUBLISH_SECRET`. Never set it on the whole job.
2. **Gate the step.** Put the step behind a boolean input that defaults to `false`, so a caller without the secret is unaffected. Declare it under `on.workflow_call.inputs` with `description`, `type: boolean`, `required: false`, `default: false`, and test it in the step's `if:` together with the neighbouring skip gate (the jobs of Publish already run only when a release is due, `steps.release.outputs.release == 'true'` in Release).
3. **Declare and pass it.** Add it under `on.workflow_call.secrets` with a `description` and `required: false`, or every caller that does not pass it fails. Then name it under `secrets:` in the callers that need it, after this repository merged. A caller that names an undeclared secret fails.
4. **Update the agent doc.** Name the secret in the invariants of `.agents/workflows/publish-workflow.md` or `release-workflow.md`.
5. **Update the README.** Say which input needs the secret and what the caller must set, in `README.md` and the matching `skills/actions-call-*-workflow/SKILL.md`, in the same commit.

## Verification

- Run the workflow from one caller that has the secret before relying on it everywhere.

## Related

- `.agents/workflows/caller-usage.md`: how callers pass secrets today.
