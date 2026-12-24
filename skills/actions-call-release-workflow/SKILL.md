---
name: actions-call-release-workflow
description: Lets a Gradle repository create a GitHub release with its built jars and changelog through the reusable Release workflow of MCEngine/actions. Use it when setting up or fixing .github/workflows/release.yml.
metadata:
  tags: agents/skill plugin/actions
  updated: "2026-12-24"
---

# Call the Release Workflow

Outcome: after Publish tags `v{version}`, a GitHub release for that tag holds the jars and the changelog.

## When to Use

- A repository already tags releases as `v{version}` from a workflow named `Publish` and needs a GitHub release.

Not for publishing packages or creating the tag. The Publish workflow does that.

## Prerequisites

- `gradle.properties` at the root has `project-version=Major.Minor.Patch`, and `gradlew` is executable.
- The default branch is `master`, and release pull requests come from `release/{version}`.
- A workflow named exactly `Publish` creates the tag `v{version}`.
- `release.yml` is on the default branch, or `workflow_run` never fires.
- Optional: `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md` in the tagged commit. It becomes the release notes and
  its relative links point at the tagged files. Without it GitHub lists the merged pull requests.

## Steps

1. Add `.github/workflows/release.yml`:

```yaml
name: Release

on:
  workflow_run:
    workflows: [Publish]
    types: [completed]
    branches: ['release/**', master]
  workflow_dispatch:
    inputs:
      tag:
        description: Tag to release, such as v1.2.0. Leave it empty for the version in gradle.properties.
        required: false
        type: string

concurrency:
  group: github-release
  cancel-in-progress: false

permissions: {}

jobs:
  release:
    if: github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success'
    permissions:
      contents: write
      actions: write
      packages: read
    uses: MCEngine/actions/.github/workflows/release.yml@master
    with:
      tag: ${{ inputs.tag }}
```

2. All three permissions are required: `contents: write` creates the release, `actions: write` deletes the temporary
   artifact, `packages: read` resolves libraries of other plugins.

3. Set `jars` when your jar is not at the default path. Each line is a glob from the repository root that must match
   exactly one jar. Sources and javadoc jars are ignored.

```yaml
    with:
      tag: ${{ inputs.tag }}
      jars: build/libs/*-{version}.jar
```

| Input | Type | Default | Meaning |
|---|---|---|---|
| `tag` | string | empty | Tag to release. Empty means `v{project-version}`. |
| `jars` | string | empty | Empty means `build/libs/*-{version}.jar`, or the same folder below `platforms/engine` when the tag has that module. Otherwise one glob per line. `{version}` is replaced. |
| `java-version` | string | `25` | Temurin JDK for the build. |
| `assemble-task` | string | `assemble` | One Gradle task that builds the jars. No tests run here. |

4. Outputs for a later job: `needs.release.outputs.tag` and `needs.release.outputs.released` (`true` when this run
   created the release).

## How It Behaves

- It does nothing when the tag does not exist, already has a release, or Publish ran for another event or branch.
- The jars are built from the tagged commit. That commit's `project-version` must equal the tag.
- The release is marked latest only when the tag matches the version of the commit that started the run.
- To retry a failed release, run Release by hand with the tag.
- `@master` is deliberate: a change to the shared workflow reaches your next run.

## Verification

1. After a successful Publish run, the Release run succeeds.
2. `gh release view v{version}` shows the jars and the changelog text.
