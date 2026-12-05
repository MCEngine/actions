---
name: 0001 Release Branch Merge Gates Publish
description: Publish runs only for a pull request merged from release/{version}, or by hand on the default branch, so ordinary merges publish nothing.
tags:
  - agents/decision
date: 2026-10-25
status: accepted
related:
  - "[[publish-workflow]]"
---

# 0001 Release Branch Merge Gates Publish

## Context

Callers run Publish when a pull request into `master` closes. Without a gate, every merge would try to publish and tag.

## Decision

The first step of `.github/workflows/publish.yml` continues only when the pull request merged from a branch matching `release/{Major}.{Minor}.{Patch}`, and the branch version must equal `project-version`. `workflow_dispatch` on the default branch is the retry path. Release skips a `workflow_run` that did not come from such a merge or a manual Publish.

## Consequences

- A release ships only by merging a `release/{version}` pull request.
- A `release/` branch whose name and `project-version` disagree fails the run.
- Callers' thin workflows must keep the matching `if:` condition shown in `README.md`.

## Evidence

- Commit `c14ea03` ("ci: publish and release only after a release branch merges").
- The `Check that a release branch merged` step in `.github/workflows/publish.yml`.
