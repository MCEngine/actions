---
name: Publish Workflow
description: How the reusable publish.yml gates, versions, publishes and tags a release, and the invariants a change must keep.
---

# Publish Workflow

File: `.github/workflows/publish.yml`. Inputs are listed in the `README.md` input table.

## Flow

1. **Gate.** A `pull_request` event runs only when the pull request merged from a branch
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

* **The tag is created last.** A failed build or publish leaves no tag, so the next run
  tries again.
* **`GITHUB_ACTOR` and `GITHUB_TOKEN` are set on the whole job**, because a caller's build
  resolves other plugins' libraries from GitHub Packages, not only when publishing.
* **The Gradle Plugin Portal step reads the caller secrets `GRADLE_PUBLISH_KEY` and
  `GRADLE_PUBLISH_SECRET`.** Callers pass them with `secrets: inherit`.
* **The caller grants the permissions:** `contents: write` for the tag and
  `packages: write` for the publish.
* **Outputs** are `tag` and `published`. Changing either is a contract change, see
  [`../rules/caller-contract.md`](../rules/caller-contract.md).
