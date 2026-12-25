---
name: Caller Usage
description: How MCEngine plugin repositories call the reusable workflows in this repository and how a change on master reaches them.
tags:
  - agents/domain
  - area/workflows
related:
  - "[[caller-contract]]"
  - "[[0003-callers-pin-master]]"
source-paths:
  - .github/workflows/
  - README.md
updated: 2026-12-25
---

# Caller Usage

`MCEngine/actions` holds reusable GitHub Actions workflows for the MCEngine family of Minecraft plugins and the MCEngine Gradle plugin. It has no build, no package and no version of its own.

## How Callers Use It

- Each caller keeps thin `.github/workflows/publish.yml` and `release.yml` files that call `MCEngine/actions/.github/workflows/{name}.yml@master`. The caller snippets are in `README.md` ("Using them from a plugin").
- Callers pin `@master`, so a push to `master` here changes every caller's next run. There is no tag or release to stage a change behind. See [[0003-callers-pin-master]].
- The workflows run in the caller's repository. Every `github.*` value, the `GITHUB_TOKEN` and the secrets belong to the caller.
- A caller passes no secret, except one that publishes to the Gradle Plugin Portal: it names `GRADLE_PUBLISH_KEY` and `GRADLE_PUBLISH_SECRET`. A caller that still has `secrets: inherit` keeps working.

## Checking a Change

There is no local build or test. Check a change by reading it against a caller run, and by running it from one caller before relying on it everywhere.

## Related

- [[caller-contract|Caller Contract]]: rules for changing anything a caller depends on.
- [[publish-workflow|Publish Workflow]] and [[release-workflow|Release Workflow]]: the two workflows.
