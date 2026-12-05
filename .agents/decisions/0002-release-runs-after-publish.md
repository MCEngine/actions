---
name: 0002 Release Runs After Publish
description: Release is a separate workflow that callers start on workflow_run when Publish completes, because a tag pushed with the workflow token starts no other workflow.
tags:
  - agents/decision
date: 2026-10-25
status: accepted
related:
  - "[[release-workflow]]"
---

# 0002 Release Runs After Publish

## Context

Publish pushes the `v{version}` tag with the caller's `GITHUB_TOKEN`. A tag pushed with that token does not trigger other workflows, so a `push: tags` trigger would never fire.

## Decision

Release is a separate reusable workflow, `.github/workflows/release.yml`. Callers run it on `workflow_run` of `Publish` (types `completed`) or by hand with `workflow_dispatch`. It builds the jars from the tagged commit, not from the commit that started the run.

## Consequences

- Release must find the tag itself (`tag` input or `v{project-version}`) and skip when the tag is missing or already released.
- A failed release is retried by the next run, since it checks for an existing release first.

## Evidence

- Header comment of `.github/workflows/release.yml`.
- The Release caller snippet in `README.md`.
- Commit `f95d8e7` ("ci: add reusable publish and release workflows").
