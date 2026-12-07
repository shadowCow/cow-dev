---
name: init
description: Set up a repo for the cow-dev workflow — backlog/, root spec (via interview), docs/ build/test instructions, CLAUDE.md pointer — with user approval.
disable-model-invocation: true
---

# init

Follow `${CLAUDE_PLUGIN_ROOT}/references/backlog-process.md` and `${CLAUDE_PLUGIN_ROOT}/references/specs-format.md`. Never pass the gate without the user's explicit choice.

Only add what's missing. Never move, rename, or restructure existing files. If everything is already set up, say so and stop.

## Steps
1. Check what exists: `backlog/`, `specs/spec.md`, `docs/` build/lint/test instructions, the cow-dev section in `CLAUDE.md`. Report what's missing.
2. **Backlog**: create `backlog/README.md` and `backlog/backlog.md` per the backlog process.
3. **Root spec**: read the README and code, then interview the user (AskUserQuestion, propose answers where you can) for purpose, goals, top-level decisions (with Why and Trade-off), and constraints. Write `specs/spec.md`. Don't create child specs.
4. **Docs**: find build/lint/test commands (README, build files, CI config). If `docs/` doesn't already document them, propose `docs/README.md` with them; confirm commands with the user rather than guessing.
5. **CLAUDE.md**: append (create the file if needed):

   ```md
   ## Workflow

   This repo uses the [cow-dev](https://github.com/shadowCow/cow-dev) workflow:
   - `specs/`: product behavior, from the user's point of view. Behavior changes start here; code and tests must fit the relevant specs, including ancestor decisions and constraints.
   - `backlog/`: pending and in-progress work.
   - `docs/`: developer docs, including how to build, lint, and test.

   Refine backlog items with `/cow-dev:refine`; implement them with `/cow-dev:dev`.
   ```

6. Review the root spec with `cow-dev:spec-reviewer` (give it the work, not your conclusions). Incorporate findings.
7. **Gate**.

## Gate
End your response with the choices as plain text (not AskUserQuestion), then wait for the user's reply; it may add details. Before the choices, summarize: what was created, what changed due to review, any significant finding you declined and why.

| Choice  | Action |
|---------|--------|
| approve | Commit, push. Done. |
| revise  | Commit, push current work. Apply requested changes, review, re-gate. |
| discuss | Talk through what the user asks. Change nothing. Re-gate. |

## Git
- Straight to `main`. Message: `init: cow-dev workflow`.
- No Claude attribution in commits (no `Co-Authored-By: Claude` trailer, no "Generated with Claude Code").
