---
name: Add a Caller Secret
description: Steps for making a reusable workflow read a new secret from the caller repository.
---

# Add a Caller Secret

Rules this follows: [Caller Contract](../../rules/caller-contract.md). The workflows declare
no `secrets:` block; they read the caller's secrets through `secrets: inherit`.

## Steps

1. **Read it in one step.** Map `${{ secrets.{NAME} }}` into that step's `env:` only, as the
   Gradle Plugin Portal step in `publish.yml` does with `GRADLE_PUBLISH_KEY` and
   `GRADLE_PUBLISH_SECRET`. Never set it on the whole job.
2. **Gate the step.** Put the step behind a boolean input that defaults to `false`, so a
   caller without the secret is unaffected. See
   [Add a Workflow Input](add-workflow-input.md).
3. **Make sure callers inherit.** The caller's job must have `secrets: inherit`. The Publish
   caller snippet in `README.md` already has it; the Release snippet does not, so add it there
   and in every Release caller before relying on a secret in `release.yml`.
4. **Update the agent doc.** Name the secret in the invariants of
   [Publish Workflow](../../workflows/publish-workflow.md) or
   [Release Workflow](../../workflows/release-workflow.md).
5. **Update the README.** Say which input needs the secret and what the caller must set, in
   the same commit.
6. **Check it.** Run it from one caller that has the secret before relying on it everywhere.
