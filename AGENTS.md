---
name: Agent Entry File
description: Summary of MCEngine/actions for agents, with its two reusable workflows, their boundaries and links to the detailed agent docs.
---

# actions

`MCEngine/actions` holds the reusable GitHub Actions workflows that MCEngine plugin
repositories call to release. It has no build, package or version of its own.

## Contents

* `.github/workflows/publish.yml`: on a merged `release/{version}` pull request, builds,
  publishes to GitHub Packages (and optionally the Gradle Plugin Portal), then tags
  `v{version}`.
* `.github/workflows/release.yml`: after Publish, builds the jars from the tag and creates
  the GitHub release with the version's changelog as notes.
* `README.md`: caller snippets and input tables for people.

## Key boundaries

* Callers pin `@master`, so every change here is live for all callers at once.
* The workflows run in the caller's repository with the caller's token and secrets.
* Inputs, outputs, permissions and caller conventions are a contract with every caller.

## Where to read next

| Need | File |
|---|---|
| Layout and how callers use the workflows | [`.agents/wiki/context/repository-map.md`](.agents/wiki/context/repository-map.md) |
| Changing `publish.yml` | [`.agents/workflows/publish-workflow.md`](.agents/workflows/publish-workflow.md) |
| Changing `release.yml` | [`.agents/workflows/release-workflow.md`](.agents/workflows/release-workflow.md) |
| Changing an input, output or permission | [`.agents/rules/caller-contract.md`](.agents/rules/caller-contract.md) |
| Step-by-step procedures for repeatable tasks | [`.agents/index/skills-index.md`](.agents/index/skills-index.md) |
| Every index | [`.agents/index/root-index.md`](.agents/index/root-index.md) |

Branching, commits, pull requests and the plan workflow follow the owner's shared
conventions and are not restated in this repository.
