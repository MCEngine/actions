---
name: Agent Entry File
description: Entry point for AI agents working in MCEngine/actions. Summarizes the repository and links to detailed docs, skills, current state, and history.
tags:
  - agents/entry
updated: 2026-12-04
---

# Agent Entry File

> [!info] Audience
> This file and everything under `.agents/` are written for AI agents working in this repository. Human-facing documentation lives in `README.md`.

`MCEngine/actions` holds the reusable GitHub Actions workflows that MCEngine plugin repositories call to publish and release. It has no build, package, version or tags of its own. Callers reference the workflows at `@master`.

## Tech Stack

- GitHub Actions reusable workflows (`on: workflow_call`) with Bash `run:` steps, in `.github/workflows/`.
- The workflows build the caller's Gradle project with Temurin JDK (`java-version` input, default `25`) and use the `gh` CLI for releases.

## Repository Map

| Path | Purpose |
|------|---------|
| `.github/workflows/publish.yml` | Reusable Publish: on a merged `release/{version}` pull request, builds, publishes to GitHub Packages (and optionally the Gradle Plugin Portal), then tags `v{version}`. |
| `.github/workflows/release.yml` | Reusable Release: after Publish, builds the jars from the tag and creates the GitHub release with the version's changelog as notes. |
| `skills/` | Published skills for repositories that call the workflows, one job per file. |
| `README.md` | Human docs: caller snippets, input tables, caller conventions. |
| `.claude/CLAUDE.md` | Imports this file. |

## Key Boundaries

- Callers pin `@master`, so every change here is live for all callers at once. See [Caller Usage](.agents/workflows/caller-usage.md).
- The workflows run in the caller's repository with the caller's token, permissions and secrets.
- Inputs, outputs, permissions, secrets and caller conventions are a contract with every caller. See [Caller Contract](.agents/workflows/caller-contract.md).

## External Integrations

- MCEngine plugin repositories call `publish.yml` and `release.yml` through thin caller workflows. See [Caller Usage](.agents/workflows/caller-usage.md).
- GitHub Packages and the Gradle Plugin Portal receive what the caller's Gradle tasks publish (`GITHUB_ACTOR`, `GITHUB_TOKEN`, `GRADLE_PUBLISH_KEY`, `GRADLE_PUBLISH_SECRET`). See [Publish Workflow](.agents/workflows/publish-workflow.md).

## Documentation

- [Publish Workflow](.agents/workflows/publish-workflow.md): how `publish.yml` gates, versions, publishes and tags.
- [Release Workflow](.agents/workflows/release-workflow.md): how `release.yml` builds jars from the tag and creates the release.
- [Caller Contract](.agents/workflows/caller-contract.md): rules for changing inputs, outputs, permissions and conventions.
- [Caller Usage](.agents/workflows/caller-usage.md): how callers reach the workflows and how to check a change.

## Skills

For changing this repository:

- [Add a Workflow Input](.agents/skills/add-workflow-input/SKILL.md): adding an input to `publish.yml` or `release.yml`.
- [Add a Workflow Output](.agents/skills/add-workflow-output/SKILL.md): exposing a new output to the calling workflow.
- [Add a Caller Secret](.agents/skills/add-caller-secret/SKILL.md): making a workflow read a new secret from the caller.
- [Maintain Agent Docs](.agents/skills/maintain-agent-docs/SKILL.md): keeping `AGENTS.md` and `.agents/` current during every task.

For calling the workflows from another repository (published, public contract only):

- [actions-call-publish-workflow](skills/actions-call-publish-workflow/SKILL.md): publish and tag a merged release branch.
- [actions-call-release-workflow](skills/actions-call-release-workflow/SKILL.md): create the GitHub release with jars and changelog.

## State and History

- [Project Status](.agents/state/project-status.md): current state of the repository
- [Open Work](.agents/state/open-work.md): in-progress and planned work
- [Known Issues](.agents/state/known-issues.md): known bugs and limitations
- [History Index](.agents/history/history-index.md): chronological record of changes
- [Decisions Index](.agents/decisions/decisions-index.md): significant technical decisions

## Working Rules

- Before starting a task, read Project Status and Open Work.
- After changing the repository, update the affected `.agents/` files and add a history entry, as described in [Maintain Agent Docs](.agents/skills/maintain-agent-docs/SKILL.md).
