---
name: Security Audit
description: Publish builds with a read-only token, and Release ignores runs from forks.
tags:
  - agents/history
date: 2026-12-25
---

# Security Audit

- Publish ran the build, the tests and the tag push in one job, so every test dependency saw a token that could push. It now has four jobs with their own permissions, see [[publish-workflow]]. Inputs, outputs and the permissions of the callers are the same.
- The two Gradle Plugin Portal secrets are declared, so a caller can pass them by name instead of `secrets: inherit`.
- Release read the version from the commit of the pull request that started Publish, which could come from a fork. It now reads the default branch and skips a run of another repository.
- Checked: YAML parse and `bash -n` of every step, and the first step of Release for an own run and a fork run. No workflow run yet.
