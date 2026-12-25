---
name: actions-call-publish-workflow
description: Lets a Gradle repository publish a merged release branch and tag it with the reusable Publish workflow of MCEngine/actions. Use it when setting up or fixing .github/workflows/publish.yml in a repository that should publish to GitHub Packages or the Gradle Plugin Portal.
metadata:
  tags: agents/skill plugin/actions
  updated: "2026-12-25"
---

# Call the Publish Workflow

Outcome: merging a pull request from `release/{version}` builds, tests, publishes and tags `v{version}`.

## When to Use

- A Gradle repository needs to publish its release from GitHub Actions.

Not for creating the GitHub release with jar files. That is the separate Release workflow of the same repository.

## Prerequisites

- The repository has `gradlew` (executable) at its root and `gradle.properties` with a line `project-version=Major.Minor.Patch`.
  `0.0.0` means never released: nothing is published or tagged.
- The default branch is `master`.
- The build reads the environment variables `GITHUB_ACTOR` and `GITHUB_TOKEN` for GitHub Packages. The workflow sets both.
- A library of another repository resolves only when that package grants this repository access (package settings, *Manage Actions access*).

## Steps

1. Add `.github/workflows/publish.yml`:

```yaml
name: Publish

on:
  pull_request:
    types: [closed]
    branches: [master]
  workflow_dispatch:

concurrency:
  group: release
  cancel-in-progress: false

permissions: {}

jobs:
  publish:
    # Only a merged release/{version} pull request, or a retry by hand.
    if: >-
      github.event_name == 'workflow_dispatch' ||
      (github.event.pull_request.merged &&
       startsWith(github.event.pull_request.head.ref, 'release/'))
    permissions:
      contents: write
      packages: write
    uses: MCEngine/actions/.github/workflows/publish.yml@master
```

2. Both permissions are required: `contents: write` pushes the tag, `packages: write` publishes.
   The workflow builds and tests with a token that can only read.

3. Pass inputs under `with:` only when a default does not fit. All are optional.

| Input | Type | Default | Meaning |
|---|---|---|---|
| `java-version` | string | `25` | Temurin JDK for the build. |
| `build-task` | string | `build` | One Gradle task that builds and tests. |
| `publish-packages` | boolean | `true` | Run `publish-task`. `false` still tests and tags. |
| `publish-task` | string | `publish` | One Gradle task that publishes to GitHub Packages. |
| `publish-plugin-portal` | boolean | `false` | Run `./gradlew publishPlugins`. |

4. For `publish-plugin-portal: true`, add the repository or organisation secrets `GRADLE_PUBLISH_KEY` and
   `GRADLE_PUBLISH_SECRET`. Hand them over by name in the job, so no other secret leaves the repository:

```yaml
    secrets:
      GRADLE_PUBLISH_KEY: ${{ secrets.GRADLE_PUBLISH_KEY }}
      GRADLE_PUBLISH_SECRET: ${{ secrets.GRADLE_PUBLISH_SECRET }}
```

5. Release: on a branch `release/{version}` (no `v`), set `project-version={version}`, add
   `wiki/logs/{Major}/{Minor}/{Patch}/CHANGELOG.md` (the Release workflow uses it as notes), and merge the pull
   request into `master`.

6. Read the outputs from a later job when you need them: `needs.publish.outputs.tag` (`v{version}`) and
   `needs.publish.outputs.published` (`true` when this run published and tagged).

## How It Behaves

- A closed but unmerged pull request, another branch name, or another event publishes nothing.
- The run fails when the branch version and `project-version` differ, or the version is not `Major.Minor.Patch`.
- When the tag `v{version}` already exists, the run stops and publishes nothing.
- The tag is created last. After a failure, fix the cause and run Publish by hand from `master`.
- `@master` is deliberate: a change to the shared workflow reaches your next run.

## Verification

1. Merge a `release/{version}` pull request.
2. The Publish run succeeds, the tag `v{version}` exists, and the packages of that version are listed.
