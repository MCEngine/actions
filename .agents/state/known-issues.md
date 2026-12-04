---
name: Known Issues
description: Known bugs, limitations, and documentation drift currently present in MCEngine/actions.
tags:
  - agents/state
updated: 2026-12-04
---

# Known Issues

## README Omits the Plugin Portal Input ^readme-plugin-portal-input

- **Where:** `README.md` ("Inputs", `publish.yml` table)
- **Symptom:** The table lists `java-version`, `publish-packages`, `build-task` and `publish-task`, but not `publish-plugin-portal`, which `.github/workflows/publish.yml` declares. It also does not name the `GRADLE_PUBLISH_KEY` and `GRADLE_PUBLISH_SECRET` secrets that input needs.
- **Workaround:** Read the inputs from `.github/workflows/publish.yml` or [[publish-workflow]].
- **Evidence:** commit `5bd404c` added the input without a README change.
