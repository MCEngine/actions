---
name: Repository Map
description: Orientation for agents in MCEngine/actions, covering what the repository holds, who calls it and how a change reaches callers.
---

# Repository Map

`MCEngine/actions` holds reusable GitHub Actions workflows for the MCEngine family of
Minecraft plugins and the MCEngine Gradle plugin. It has no build, no package and no version
of its own.

## Layout

| Path | What it is |
|---|---|
| `.github/workflows/publish.yml` | Reusable Publish workflow (`workflow_call`). Tests, publishes and tags a release. |
| `.github/workflows/release.yml` | Reusable Release workflow (`workflow_call`). Builds the jars from the tag and creates the GitHub release. |
| `README.md` | Human docs: caller snippets, the input tables and the conventions callers follow. |

## How callers use it

* Each caller keeps thin `.github/workflows/publish.yml` and `release.yml` files that call
  `MCEngine/actions/.github/workflows/{name}.yml@master`.
* Callers pin `@master`, so a push to `master` here changes every caller's next run. There is
  no tag or release to stage a change behind.
* The workflows run in the caller's repository. Every `github.*` value, the
  `GITHUB_TOKEN` and the secrets belong to the caller.

## Commands

There is no local build or test. Check a change by reading it against a caller run, and by
running it from one caller before relying on it everywhere.

## Topic files

Listed in [`../../index/agents-index.md`](../../index/agents-index.md).
