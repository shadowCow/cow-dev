---
name: refine
description: Gated refinement of a backlog item — size it, add detail, break it down or split off follow-ups, with user approval.
argument-hint: <item-id>
disable-model-invocation: true
---

# refine

Item: $ARGUMENTS

Follow the backlog process in `${CLAUDE_PLUGIN_ROOT}/references/backlog-process.md`. Never pass the gate without the user's explicit choice.

## Steps
1. Read the item (its `backlog/backlog.md` entry and `backlog/items/<item-id>.md`), plus relevant `specs/`, `docs/`, and code.
2. Ask clarifying questions until nothing important is ambiguous.
3. Gauge effort against **Sizing**. Small: add any missing detail only. Too big: propose children and/or follow-ups, each small.
4. Write the refinement into `backlog/`.
5. Review (below), then **gate**.

## Review
Spawn a general-purpose subagent. Give it the backlog files, not your conclusions. Focus: each piece is small per **Sizing**; gaps, overlaps, ordering; children vs. follow-ups chosen sensibly.

Incorporate findings before the gate.

## Gate
Present with AskUserQuestion. Before it, summarize: the refinement, what changed due to review, any significant finding you declined and why.

| Choice  | Action |
|---------|--------|
| approve | Commit, push. Done. |
| revise  | Commit, push current work. Apply requested changes, review, re-gate. |
| discuss | Talk through what the user asks. Change nothing. Re-gate. |

## Git
- Straight to `main`. Message: `backlog: refine <item-id>`.
- No Claude attribution in commits (no `Co-Authored-By: Claude` trailer, no "Generated with Claude Code").
