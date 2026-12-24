---
name: maintain-agent-docs
description: How the agent docs of MCEngine/actions are organized and kept current. Use at the start and end of every task that changes this repository.
metadata:
  tags: agents/skill area/agent-docs
  related: "project-status history-index"
  updated: "2026-12-24"
---

# Maintain Agent Docs

Outcome: `AGENTS.md` and `.agents/**` stay accurate after every change to this repository.

## Audience and Scope

- `AGENTS.md` and everything under `.agents/` are written for AI agents. Human documentation is `README.md` (caller snippets, input tables, caller conventions). Reference it by path. Do not copy it.
- These docs cover only `MCEngine/actions`. Caller repositories are described only at the contract level (the `workflow_call` inputs, outputs, permissions, secrets and conventions), never with links into them.

## Folder Map

| Folder | Holds |
|--------|-------|
| `.agents/workflows/` | Domain docs for `.github/workflows/` and the caller contract |
| `.agents/skills/{skill-name}/SKILL.md` | Procedures for changing this repository, one folder per skill. |
| `skills/{skill-id}/SKILL.md` | Skills for users of the workflows, published on the website. Public contract only. |
| `.agents/state/` | `project-status.md`, `open-work.md`, `known-issues.md` |
| `.agents/history/` | `history-index.md` and `{YYYY}/{MM}/{YYYY-MM-DD}-{slug}.md` entries |
| `.agents/decisions/` | `decisions-index.md` and `{NNNN}-{slug}.md` records |
| `.agents/plans/` | Untracked working plans, ignored by `.gitignore` |

## Skills Stand Alone

An agent must be able to follow a skill, in `.agents/skills/` or in `skills/`, with only that `SKILL.md`: inline the facts it needs, one job each. Links are optional "Related" only. When a workflow input, output, permission, secret or caller convention changes, change the `skills/` file that shows it in the same commit.

## Naming and Links

- File names are lowercase kebab-case `.md` and unique across all of `.agents/`, except each `SKILL.md`.
- History entries: `.agents/history/{YYYY}/{MM}/{YYYY-MM-DD}-{slug}.md`. Decisions: `.agents/decisions/{NNNN}-{slug}.md`, numbered in sequence, never reused.
- Inside `.agents/`, link with wikilinks by file name: `[[publish-workflow]]`. In YAML, quote them: `related: ["[[publish-workflow]]"]`.
- `AGENTS.md` uses relative Markdown links only, such as `[Publish Workflow](.agents/workflows/publish-workflow.md)`.

## Frontmatter

- Every file starts on line 1 with YAML frontmatter. `name` (Title Case) and `description` (one or two sentences) are the first two keys.
- Optional keys: `tags`, `aliases`, `related`, `updated`, `date`, `status`, `source-paths`.
- Exactly one type tag: `agents/entry`, `agents/overview`, `agents/domain`, `agents/skill`, `agents/state`, `agents/history` or `agents/decision`. Area tags use `area/{name}`.

## Steps

1. Before the task, read `AGENTS.md`, [[project-status]], [[open-work]] and [[known-issues]], then the docs whose `source-paths` cover the files you will touch.
2. When you change a workflow input, output, permission, secret or step, update [[publish-workflow]] or [[release-workflow]], `README.md`, and the matching file in `skills/`.
3. When you add, move or remove a file, update the Repository Map in `AGENTS.md`, `source-paths`, and every link to it.
4. Record unfinished work in [[open-work]] and new bugs or limitations in [[known-issues]]. Remove items that the task finished or fixed.
5. Record a significant technical choice as a new decision record and add it to [[decisions-index]].
6. Write a history entry for the change set and add it to the top of [[history-index]].
7. Update [[project-status]]: snapshot, capabilities, health and the Last Change link.
8. Set `updated` to today's date (`date +%F`) on every file you changed or re-verified.
9. From the repository root, check that file names are unique, every file starts with `---`, and every wikilink resolves:
   ```bash
   find .agents -name '*.md' ! -name SKILL.md -exec basename {} \; | sort | uniq -d
   for f in AGENTS.md $(find .agents -name '*.md' -not -path '.agents/plans/*'); do head -n1 "$f" | grep -qx -- '---' || echo "$f"; done
   grep -rhoE '\[\[[^]|#]+' .agents | sed 's/\[\[//' | sort -u
   ```
