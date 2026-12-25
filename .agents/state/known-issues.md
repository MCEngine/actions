---
name: Known Issues
description: Known bugs, limitations, and documentation drift currently present in MCEngine/actions.
tags:
  - agents/state
updated: 2026-12-25
---

# Known Issues

## Actions pinned by version tag ^actions-by-tag

- **Where:** every `uses: actions/...@v{n}` in `.github/workflows/`
- **Symptom:** A moved tag of an action changes every release. The commit SHAs could not be read when this was found.
- **Workaround:** Pin each one: `gh api repos/actions/checkout/git/ref/tags/v7 --jq .object.sha`, then `uses: actions/checkout@{sha} # v7`.

## Callers use @master ^callers-use-master

- **Where:** the workflows of every caller, see [[0003-callers-pin-master]]
- **Symptom:** Whoever can push to `master` here controls every release.
- **Workaround:** Protect `master` of this repository with a required review.
