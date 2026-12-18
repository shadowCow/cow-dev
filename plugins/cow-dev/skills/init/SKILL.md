---
name: init
description: Set up a repo for the cow-dev workflow — backlog/, root spec (via interview), docs/ build/test instructions, CLAUDE.md pointer — with user approval.
disable-model-invocation: true
---

# init

Follow `${CLAUDE_PLUGIN_ROOT}/references/backlog-process.md`, `${CLAUDE_PLUGIN_ROOT}/references/specs-format.md`, and `${CLAUDE_PLUGIN_ROOT}/references/writing-style.md` (for everything you write, including `docs/`). Never pass the gate without the user's explicit choice.

Only add what's missing. Never move, rename, or restructure existing files. If everything is already set up, say so and stop.

## Steps
1. Check what exists: `backlog/`, `specs/spec.md`, `specs/objects.md` (optional), `docs/` build/lint/test/install instructions, `.claude/worktrees/` in `.gitignore`, the cow-dev section in `CLAUDE.md`. Report what's missing.
2. **Backlog**: create `backlog/README.md` and `backlog/backlog.md` per the backlog process.
3. **Root spec**: read the README and code, then interview the user (AskUserQuestion, propose answers where you can) for purpose, goals, top-level decisions (with Why and Trade-off), and constraints. Write `specs/spec.md`. Don't create child specs.
   - **Object map**: if `specs/objects.md` doesn't exist, ask whether to adopt one (see **Object map** in the specs format); recommend it for products with user-facing domain objects, not for libraries or small tools. If yes, in the same interview, draft `specs/objects.md` from the README and code and link it from the root spec. A repo already set up can adopt it by re-running init.
4. **Docs**: find install, build, lint, and test commands (README, build files, CI config). Install = dependencies a fresh checkout needs (e.g. `npm ci`); "none" is a valid answer. If `docs/` doesn't already document them, propose `docs/README.md` with them; confirm commands with the user rather than guessing. dev runs the install command in each new worktree.
5. **Gitignore**: add `.claude/worktrees/` to `.gitignore` (create it if needed). dev keeps per-item worktrees there.
6. **CLAUDE.md**: append (create the file if needed):

   ```md
   ## Workflow

   This repo uses the [cow-dev](https://github.com/shadowCow/cow-dev) workflow:
   - `specs/`: product behavior, from the user's point of view. Behavior changes start here; code and tests must fit the relevant specs, including ancestor decisions and constraints.
   - `backlog/`: pending and in-progress work.
   - `docs/`: developer docs, including how to build, lint, and test.

   Refine backlog items with `/cow-dev:refine`; implement them with `/cow-dev:dev` (each in its own worktree under `.claude/worktrees/`); find items to run in parallel with `/cow-dev:parallel`. When writing production code, use the `cow-dev:architecture` skill; when writing tests, the `cow-dev:test-guidelines` skill.
   ```

7. Review the root spec (and `specs/objects.md`, if drafted) with `cow-dev:spec-reviewer` (give it the work, not your conclusions). Incorporate findings.
8. **Gate**.

## Gate
Present per `${CLAUDE_PLUGIN_ROOT}/references/gates.md`.

| Choice  | Action |
|---------|--------|
| approve | Commit, push. Done. |
| revise  | Commit, push current work. Apply requested changes, review, re-gate. |
| discuss | Talk through what the user asks. Change nothing. Re-gate. |

## Git
- Straight to `main`. Message: `init: cow-dev workflow`.
- No Claude attribution in commits (no `Co-Authored-By: Claude` trailer, no "Generated with Claude Code").
