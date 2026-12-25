---
name: Release Workflow
description: How the reusable release.yml finds a tag, builds its jars and creates the GitHub release with changelog notes, and the invariants a change must keep.
tags:
  - agents/domain
  - area/workflows
related:
  - "[[caller-contract]]"
  - "[[0002-release-runs-after-publish]]"
source-paths:
  - .github/workflows/release.yml
updated: 2026-12-25
---

# Release Workflow

File: `.github/workflows/release.yml`. Inputs are declared under `on.workflow_call.inputs` (`tag`, `jars`, `java-version`, `assemble-task`) and listed in the `README.md` input table.

## Why it runs after Publish

A tag pushed with the workflow token starts no other workflow. The caller therefore runs
Release on `workflow_run` when Publish completes, or by hand with `workflow_dispatch`. See [[0002-release-runs-after-publish]].

## Flow

1. **Find the tag.** Skips a `workflow_run` that did not come from a `release/{version}`
   pull request or a manual Publish of this repository. A run started from a fork is skipped.
   The version is read from the default branch, never from the commit of a pull request. The tag is the `tag` input, or `v{project-version}`.
2. **Skip.** Stops when the tag does not exist or already has a release.
3. **Build job.** Checks out the tag, runs `assemble-task`, and collects one jar per glob in
   `jars` (default `build/libs/*-{version}.jar`), ignoring sources and javadoc jars. The jars travel to the release job as a one-day workflow artifact.
4. **Release job.** Writes the notes from `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md` in
   the tagged commit, rewriting relative links to absolute links at the tag. Without a
   changelog it falls back to `--generate-notes`. Creates the release with the jars, then
   deletes the artifact.

## Invariants

- **A release starts for the version on `master`.** When a newer version merged before the run started, release the older tag by hand with the `tag` input.
- **Jars are built from the tagged commit**, never from the commit that started the run.
- **The tagged `project-version` must match the tag**, or the collect step fails.
- **Each `jars` glob must match exactly one jar.**
- **Only the version on `master` is marked latest.** A release of an older tag by hand is not.
- **The caller grants the permissions:** `contents: write`, `actions: write` to delete the
  artifact, and `packages: read` to resolve libraries.
- **Outputs** are `tag` and `released`. See [[caller-contract]].

## Related

- [[publish-workflow|Publish Workflow]]: creates the tag this workflow releases.
- [[caller-contract|Caller Contract]]: rules for changing inputs, outputs and permissions.
