---
name: 2026-12-04 Update Agent Docs
description: Rebuilt AGENTS.md and .agents/ to the agent docs rules, replacing the index folder with AGENTS.md and adding state, decisions and history.
tags:
  - agents/history
  - area/agent-docs
date: 2026-12-04
related:
  - "[Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md)"
---

# 2026-12-04 Update Agent Docs

## Summary

Reorganized the agent docs into one `workflows` domain folder, brought every file to the required frontmatter and wikilinks, and added the maintenance skill, state files, decisions and history. No workflow, README or code changed.

## Changes

- `.gitignore`: created, ignores `.agents/plans/`.
- `AGENTS.md`: rewritten as the entry index with relative links.
- `.claude/CLAUDE.md`: unchanged, still imports `AGENTS.md`.

## Agent Docs Updated

- Moved: `.agents/rules/caller-contract.md` to [[caller-contract]].
- Moved: `.agents/wiki/context/repository-map.md` to [[caller-usage]] (layout table dropped, `AGENTS.md` owns the map).
- Updated: [[publish-workflow]], [[release-workflow]] (frontmatter, wikilinks, full input list).
- Updated: [Add a Workflow Input](../../../skills/add-workflow-input/SKILL.md), [Add a Workflow Output](../../../skills/add-workflow-output/SKILL.md), [Add a Caller Secret](../../../skills/add-caller-secret/SKILL.md) (skill template).
- Created: [Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md).
- Created: [[project-status]], [[open-work]], [[known-issues]].
- Created: [[decisions-index]], [[0001-release-branch-merge-gates-publish]], [[0002-release-runs-after-publish]], [[0003-callers-pin-master]].
- Created: [[history-index]], [[2026-12-04-repository-baseline]], this entry.
- Removed: `.agents/index/root-index.md`, `.agents/index/agents-index.md`, `.agents/index/agent-wiki-index.md`, `.agents/index/skills-index.md` (replaced by `AGENTS.md`).

## Verification

- Duplicate file name, frontmatter and wikilink checks from [Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md): pass.

