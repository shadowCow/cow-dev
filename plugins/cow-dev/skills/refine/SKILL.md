---
name: refine
description: Gated refinement of a backlog item — size it, add detail, break it down or split off follow-ups, with user approval.
argument-hint: <item-id>
disable-model-invocation: true
---

# refine

Item: $ARGUMENTS

Follow the backlog process in `${CLAUDE_PLUGIN_ROOT}/references/backlog-process.md` and the writing style in `${CLAUDE_PLUGIN_ROOT}/references/writing-style.md`. Never pass the gate without the user's explicit choice.

**Setup check** first: if `backlog/backlog.md`, `specs/spec.md`, or `docs/` is missing, stop and suggest `/cow-dev:init`.

## Steps
1. Read the item (its `backlog/backlog.md` entry and `backlog/items/<item-id>.md`), plus relevant `specs/`, `docs/`, and code.
2. Ask clarifying questions until nothing important is ambiguous.
3. Gauge effort against **Sizing**. Small: add any missing detail only. Too big: propose children and/or follow-ups, each small and sliced per **Slicing**. If `specs/objects.md` exists, use it as a guide: a new object is often its own piece, and an object's CTAs are natural split points.
4. Write the refinement into `backlog/`.
5. Review (below), then **gate**.

## Review
Spawn `cow-dev:plan-reviewer`. Give it the item and the refinement, not your conclusions. It also checks the refinement's wording against the writing style.

Incorporate findings before the gate.

## Gate
Present per `${CLAUDE_PLUGIN_ROOT}/references/gates.md`.

| Choice  | Action |
|---------|--------|
| approve | Commit, push. Done. |
| revise  | Commit, push current work. Apply requested changes, review, re-gate. |
| discuss | Talk through what the user asks. Change nothing. Re-gate. |

## Git
- Straight to `main`. Message: `backlog: refine <item-id>`.
- No Claude attribution in commits (no `Co-Authored-By: Claude` trailer, no "Generated with Claude Code").
