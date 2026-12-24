---
name: Agent Skills
description: Added published caller skills and made the maintainer skills stand alone.
tags:
  - agents/history
date: 2026-12-24
---

# Agent Skills

## Changes

- Added `skills/actions-call-publish-workflow` and `skills/actions-call-release-workflow`.
- Every skill in `.agents/skills/` can be followed on its own.
- `README.md` lists the skills and the `publish-plugin-portal` input, which closes the one known issue.
- The file name check in `maintain-agent-docs` now ignores `SKILL.md`.
