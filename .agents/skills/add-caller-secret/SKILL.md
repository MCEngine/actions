---
name: add-caller-secret
description: Steps for making a reusable workflow read a new secret from the caller repository. Use when a new step needs a credential the caller holds.
metadata:
  tags: agents/skill area/workflows
  related: "caller-contract publish-workflow release-workflow"
  updated: "2026-12-14"
---

# Add a Caller Secret

Outcome: one step reads a caller secret, and callers without that secret are unaffected.

## When to Use

- A step in `.github/workflows/publish.yml` or `.github/workflows/release.yml` needs a secret from the caller repository.

## Prerequisites

- The workflows declare no `secrets:` block. They read the caller's secrets through `secrets: inherit` in the caller's job.

## Steps

1. **Read it in one step.** Map `${{ secrets.{NAME} }}` into that step's `env:` only, as the Gradle Plugin Portal step in `publish.yml` does with `GRADLE_PUBLISH_KEY` and `GRADLE_PUBLISH_SECRET`. Never set it on the whole job.
2. **Gate the step.** Put the step behind a boolean input that defaults to `false`, so a caller without the secret is unaffected. Follow [Add a Workflow Input](../add-workflow-input/SKILL.md).
3. **Make sure callers inherit.** The caller's job must have `secrets: inherit`. The Publish caller snippet in `README.md` already has it. The Release snippet does not, so add it there and in every Release caller before relying on a secret in `release.yml`.
4. **Update the agent doc.** Name the secret in the invariants of [[publish-workflow]] or [[release-workflow]].
5. **Update the README.** Say which input needs the secret and what the caller must set, in the same commit.

## Verification

- Run the workflow from one caller that has the secret before relying on it everywhere.

## Related

- [[caller-usage|Caller Usage]]: how callers pass secrets today.
