---
name: Publish Workflow
description: How the reusable publish.yml gates, versions, publishes and tags a release, and the invariants a change must keep.
tags:
  - agents/domain
  - area/workflows
related:
  - "[[caller-contract]]"
  - "[[0001-release-branch-merge-gates-publish]]"
source-paths:
  - .github/workflows/publish.yml
updated: 2026-12-25
---

# Publish Workflow

File: `.github/workflows/publish.yml`. Inputs are declared under `on.workflow_call.inputs`: `java-version`, `publish-packages`, `publish-plugin-portal`, `build-task`, `publish-task`. The `README.md` input table lists them.

## Jobs

| Job | Permissions | Does |
|---|---|---|
| `check` | `contents: read` | Steps 1 to 3. Holds the outputs of the workflow. |
| `build` | `contents: read`, `packages: read` | Step 4. |
| `publish` | `contents: read`, `packages: write` | Step 5. |
| `release` | `contents: write` | Step 6. Runs no Gradle. |

## Flow

1. **Gate.** See [[0001-release-branch-merge-gates-publish]]. A `pull_request` event runs only when the pull request merged from a branch
   matching `release/{Major}.{Minor}.{Patch}`. `workflow_dispatch` runs only from the default
   branch and is the retry path. Every other event stops with a notice.
2. **Version.** Reads `project-version` from the caller's `gradle.properties`. It must be
   `Major.Minor.Patch` and must equal the release branch's version.
3. **Skip.** Stops without publishing when the version is `0.0.0` or the `v{version}` tag
   already exists on the remote.
4. **Build.** Sets up Temurin `java-version` (default `25`) and runs `build-task`.
5. **Publish.** Runs `publish-task` when `publish-packages` is true, and
   `./gradlew publishPlugins` when `publish-plugin-portal` is true.
6. **Tag.** Creates the annotated `v{version}` tag on the merged commit and pushes it.

## Invariants

- **The tag is created last.** A failed build or publish leaves no tag, so the next run
  tries again.
- **Build and test code never sees a write token.** The checkouts of `build` and `publish` keep no
  credentials, and `publish` uses no Gradle cache, because `build` writes that cache.
- **`GITHUB_ACTOR` and `GITHUB_TOKEN` are set for every Gradle step**, because a caller's build
  resolves other plugins' libraries from GitHub Packages, not only when publishing.
- **The secrets `GRADLE_PUBLISH_KEY` and `GRADLE_PUBLISH_SECRET`** are declared under
  `workflow_call.secrets`, optional, and read only by the Gradle Plugin Portal step.
- **The caller grants the permissions:** `contents: write` for the tag and
  `packages: write` for the publish.
- **Outputs** are `tag` and `published`. Changing either is a contract change, see
  [[caller-contract]].

## Related

- [[release-workflow|Release Workflow]]: runs after this workflow completes.
- [[caller-contract|Caller Contract]]: rules for changing inputs, outputs and permissions.
