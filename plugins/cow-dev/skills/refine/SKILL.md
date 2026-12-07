---
name: refine
description: Gated refinement of a backlog item — size it, add detail, break it down or split off follow-ups, with user approval.
argument-hint: <item-id>
disable-model-invocation: true
---

# refine

Item: $ARGUMENTS

Follow the backlog process in `${CLAUDE_PLUGIN_ROOT}/references/backlog-process.md`. Never pass the gate without the user's explicit choice.

**Setup check** first: if `backlog/backlog.md`, `specs/spec.md`, or `docs/` is missing, stop and suggest `/cow-dev:init`.

## Steps
1. Read the item (its `backlog/backlog.md` entry and `backlog/items/<item-id>.md`), plus relevant `specs/`, `docs/`, and code.
2. Ask clarifying questions until nothing important is ambiguous.
3. Gauge effort against **Sizing**. Small: add any missing detail only. Too big: propose children and/or follow-ups, each small.
4. Write the refinement into `backlog/`.
5. Review (below), then **gate**.

## Review
Spawn `cow-dev:plan-reviewer`. Give it the item and the refinement, not your conclusions.

Incorporate findings before the gate.

## Gate
End your response with the choices as plain text (not AskUserQuestion), then wait for the user's reply; it may add details. Before the choices, summarize: the refinement, what changed due to review, any significant finding you declined and why.

| Choice  | Action |
|---------|--------|
| approve | Commit, push. Done. |
| revise  | Commit, push current work. Apply requested changes, review, re-gate. |
| discuss | Talk through what the user asks. Change nothing. Re-gate. |

## Git
- Straight to `main`. Message: `backlog: refine <item-id>`.
- No Claude attribution in commits (no `Co-Authored-By: Claude` trailer, no "Generated with Claude Code").
