---
name: dev
description: Gated workflow for implementing a backlog item — plan, specs (if behavior changes), code, docs, cleanup — with user approval at each gate.
argument-hint: <item-id | item-id/sub-item-name>
disable-model-invocation: true
---

# dev

Item: $ARGUMENTS

Follow the backlog process in `${CLAUDE_PLUGIN_ROOT}/references/backlog-process.md`, the git workflow in `${CLAUDE_PLUGIN_ROOT}/references/git-workflow.md`, the specs format in `${CLAUDE_PLUGIN_ROOT}/references/specs-format.md`, and the writing style in `${CLAUDE_PLUGIN_ROOT}/references/writing-style.md` (for backlog, specs, docs, and the plan). Run the phases in order. Never pass a gate without the user's explicit choice.

**Setup check** first: if `backlog/backlog.md`, `specs/spec.md`, or `docs/` is missing, stop and suggest `/cow-dev:init`.

**Start check**: run from the main checkout, on a clean `main`. Item already **In progress**: follow **Resuming** in the git
workflow instead of phase 1.

## Phases

### 1. Plan — read-only, in the main checkout
1. Read the item, plus relevant `specs/`, `docs/`, and code.
2. Ask clarifying questions until nothing important is ambiguous.
3. If the item is too big per **Sizing**: say so, and on agreement follow `${CLAUDE_PLUGIN_ROOT}/skills/refine/SKILL.md` for the item, then stop.
4. Write the plan in chat, all bullets:
   - **Files**: path — what changes, one line each.
   - **Approach**: key steps and choices.
   - **Deferred**: non-essential scope found while planning, proposed as follow-ups per **Slicing** rather than added to this item. Omit if none.
   - **Overlap**: for each item **In progress**, likely shared files or a dependency on it, one line each. Omit if none.
   - **Behavior change**: yes/no, one line why (decides if phase 2 runs). If `specs/objects.md` exists, say whether the object map changes; any change to it counts as a behavior change.
5. Review with `cow-dev:plan-reviewer`, then **gate: approve | revise | discuss**.
6. On approve: **Claim** the item, then **Create the worktree** (git workflow). Keep the approved **Deferred** list; it is added at cleanup.

### 2. Specs — only if the plan changes behavior
1. Edit `specs/` to describe the exact behavior change. If `specs/objects.md` exists, update it first, then the leaves, keeping them consistent.
2. Review with `cow-dev:spec-reviewer`, then **gate: approve | revise | redo | discuss**.

### 3. Code
1. Edit code per `${CLAUDE_PLUGIN_ROOT}/skills/architecture/SKILL.md`. Write tests per `${CLAUDE_PLUGIN_ROOT}/skills/test-guidelines/SKILL.md`.
2. Verify using the build/lint/test commands in `docs/`: no warnings, tests pass.
3. Review with `cow-dev:spec-conformance-reviewer`, `cow-dev:test-reviewer`, `cow-dev:architecture-reviewer`, and a general-purpose reviewer (correctness, conventions in `docs/`), then **gate: approve | revise | redo | discuss**.
4. If behavior must change mid-phase: stop, tell the user, and on agreement run phase 2 while keeping uncommitted code changes, then resume phase 3. Mention any resulting plan change at the next gate.

### 4. Docs
1. Update `docs/` to match the changes. If nothing needs updating, say so at the gate.
2. Review with a general-purpose reviewer (accurate against code and specs; nothing stale or missing; concise per the writing style), then **gate: approve | revise | redo | discuss**.

### 5. Cleanup
**Land** per the git workflow: sync, verify, **Add** the approved **Deferred** follow-ups and **Complete** the item (or sub-item),
fast-forward `main`, push, remove the worktree.

## Reviews
Run only the reviewers named in the current phase, in parallel. Give them the work, not your conclusions. Incorporate findings before presenting the gate.

## Gates
Present per `${CLAUDE_PLUGIN_ROOT}/references/gates.md`.

| Choice  | Action |
|---------|--------|
| approve | Phase 1: claim, create the worktree. Phases 2–4: commit, **Sync**. Next phase. |
| revise  | Phases 2–4: commit current work first. Apply requested changes, review, re-gate. Phase 1: update plan, re-gate. |
| redo    | Discard uncommitted changes in this item's worktree only. Redo the work, review, re-gate. |
| discuss | Talk through what the user asks. Change nothing. Re-gate. |

## Git
- Per `${CLAUDE_PLUGIN_ROOT}/references/git-workflow.md`. Commit only at gates and in cleanup.
- `backlog: start <id>` goes on `main`, pushed at once. Everything else goes on the item's branch, landing at cleanup.
- Messages: short subject with prefix: `backlog: start <id>`, `spec: ...`, `code: ...`, `docs: ...`, `backlog: complete <id>`.
- No Claude attribution in commits (no `Co-Authored-By: Claude` trailer, no "Generated with Claude Code").
