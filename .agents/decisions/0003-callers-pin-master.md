---
name: 0003 Callers Pin Master
description: Callers reference the reusable workflows at @master, so this repository has no versions and every change on master is live for all callers.
tags:
  - agents/decision
date: 2026-10-25
status: accepted
related:
  - "[[caller-usage]]"
  - "[[caller-contract]]"
---

# 0003 Callers Pin Master

## Context

Every MCEngine plugin repository calls the same Publish and Release logic.

## Decision

The caller snippets in `README.md` reference `MCEngine/actions/.github/workflows/{name}.yml@master`. This repository has no tags or releases.

## Consequences

- A push to `master` changes every caller's next run.
- Changes must be additive and backward compatible, per [[caller-contract#^additive-rule]].

## Evidence

- `uses: MCEngine/actions/.github/workflows/publish.yml@master` and `release.yml@master` in `README.md`.
- `git tag` lists no tags.
