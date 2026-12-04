---
name: 2026-12-04 Repository Baseline
description: Baseline of MCEngine/actions milestones taken from the commit log up to the agent docs rebuild, since no history existed before.
tags:
  - agents/history
  - area/workflows
date: 2026-12-04
related:
  - "[[publish-workflow]]"
  - "[[release-workflow]]"
---

# 2026-12-04 Repository Baseline

## Summary

Milestones from `git log` on `master`. The repository has no tags.

## Changes

- 2026-10-25 `f95d8e7`: add the reusable Publish and Release workflows (pull request #1).
- 2026-10-25 `86fb671`: pass package credentials to every Gradle step (pull request #2).
- 2026-10-25 `c14ea03`: publish and release only after a release branch merges (pull request #3).
- 2026-11-27 `5bd404c`: add the `publish-plugin-portal` option to publish to the Gradle Plugin Portal.
- 2026-11-27 `5c10417`: rename the Gradle Plugin Portal secrets to `GRADLE_PUBLISH_KEY` and `GRADLE_PUBLISH_SECRET`.
- 2026-12-02 to 2026-12-03 `20e91bb`, `ab98327`, `dcdf44d`, `6695634`: add the first agent docs, `AGENTS.md`, `.claude/CLAUDE.md` and the workflow skills.

## Verification

- `git log --oneline -n 50` and `git tag`: read on 2026-12-04.
