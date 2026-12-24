---
name: Newest Actions
description: Both workflows use the newest major version of every GitHub action.
tags:
  - agents/history
date: 2026-12-24
---

# Newest Actions

## Changes

- `publish.yml` and `release.yml` use `actions/checkout@v7`, `actions/setup-java@v6`, `actions/upload-artifact@v7` and `actions/download-artifact@v8`. Inputs, outputs, permissions and secrets are unchanged.
- `actions/checkout@v7` refuses fork pull request code in `workflow_run` runs. Release checks out only tags of its own repository, so it is not affected.
