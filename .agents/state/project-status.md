---
name: Project Status
description: Current state of MCEngine/actions, including implemented workflows, check health and the versions the workflows pin, as last verified.
tags:
  - agents/state
updated: 2026-12-24
---

# Project Status

> [!abstract] Snapshot
> Two reusable workflows, Publish and Release, are live on `master` and called by MCEngine plugin repositories. Publish can also publish to the Gradle Plugin Portal behind the `publish-plugin-portal` input.

## Implemented Capabilities

- Publish a merged `release/{version}` pull request to GitHub Packages and tag `v{version}`: complete, see [[publish-workflow]].
- Publish to the Gradle Plugin Portal with `./gradlew publishPlugins`: complete, off by default, see [[publish-workflow]].
- Build jars from the tag and create the GitHub release with changelog notes: complete, see [[release-workflow]].

- Skills for callers in `skills/` and stand-alone maintainer skills in `.agents/skills/`.

## Build and Test Health

| Check | Command | Last Result | Verified |
|-------|---------|-------------|----------|
| Build or tests | none in this repository | not run | 2026-12-04 |
| Workflow run | from one caller repository | not run | 2026-12-04 |

## Versions and Environment

- Runners: `ubuntu-latest` in both workflows.
- JDK: Temurin, `java-version` input default `25`, in `.github/workflows/publish.yml` and `.github/workflows/release.yml`.
- Actions: `actions/checkout@v7`, `actions/setup-java@v6`, `actions/upload-artifact@v7`, `actions/download-artifact@v8`.
- The repository has no version, tags or releases of its own.

## Last Change

- [[2026-12-24-one-server-jar-path|2026-12-24 One Server Jar Path]]
