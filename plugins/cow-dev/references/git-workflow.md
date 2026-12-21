# Git Workflow

How `/cow-dev:dev` and `/cow-dev:refine` use git so several sessions can work in one repo at once. Every run follows it,
parallel or not.

## Model

- **Main checkout**: the repo's root dir, always on `main`, always clean. Used only to read, plan, claim items, and land work.
- **Worktree**: one per dev or refine run, at `.claude/worktrees/<branch>`, on a local branch `<branch>`. All edits happen here.
- **Branch name**:
  - dev: `<item-id>`, or `<item-id>--<sub-item-name>` for a sub-item.
  - refine: `refine-<item-id>`.
- Branches stay local; never push them. Only `main` is pushed.
- History stays linear; every branch commit lands on `main` as-is. Never squash, never create merge commits.
  - Only one rebase is allowed: `git rebase origin/main`, run in the worktree. It runs only in **Sync**.
  - `main` only moves by `git pull --ff-only` or `git merge --ff-only <branch>`. Never rebase `main`.

## Steps

### Claim (dev only, on plan approval, in the main checkout)
1. `git pull --ff-only`.
2. If the item is now **In progress**, another session claimed it: stop and tell the user.
3. **Start** the item in `backlog/`. Commit `backlog: start <id>`, then `git push`.
4. Push rejected: `git reset --hard HEAD~1` to discard the unpushed start commit, repeat from step 1.

### Create the worktree
1. `git worktree add .claude/worktrees/<branch> -b <branch> main`.
2. Enter it with the `EnterWorktree` tool, passing `path` (not `name`).
3. dev only: install dependencies with the command in `docs/`, run inside the worktree. No command documented: skip, and say so.

### Sync
Runs only as the first step of **Land**, in both skills; never between gates. Entirely in the worktree. Branch work stays local until then.
1. `git fetch origin`.
2. `git rebase origin/main`.
3. On conflict: `git rebase --abort`, then see **Conflicts**.
- Never touch the main checkout here: no `git -C <main-checkout>`, no `cd` to it. Local `main` catches up at **Land**.

### Land
1. **Sync**.
2. dev only:
   - Re-run build, lint, test. Fix failures before going on.
   - On the branch: add approved follow-ups (ids from the current counter), **Complete** the item.
     Commit `backlog: complete <id>`.
3. `ExitWorktree` with `action: keep`; the session is back in the main checkout.
4. `git pull --ff-only`. Note `main`'s sha, then `git merge --ff-only <branch>`.
   Refused (`main` moved since the sync): re-enter the worktree, repeat from step 1.
5. `git push`. Rejected: `git reset --hard <noted sha>` to undo the fast-forward, re-enter the worktree, repeat from step 1.
6. Confirm the branch landed: `git fetch origin`, then `git merge-base --is-ancestor <branch> origin/main`.
   Non-zero exit: remove nothing; find which step failed and resume from there.
7. Only then, in a separate command: `git worktree remove .claude/worktrees/<branch>`, `git branch -d <branch>`.
   Never `--force` or `-D`; a refusal means something hasn't landed. Stop and tell the user.

## Conflicts
- Stop. Report the conflicting files and a proposed resolution for each, then **gate: approve | revise | discuss**.
- `Next id` conflict (another session added items): propose renumbering this branch's new items from the current counter,
  including every reference to them.
- On approve: rebase again and apply the resolution, then continue with **Land** (dev re-runs build, lint, test there).
- Never resolve a conflict without approval.

## Rules
- Inside a worktree, git runs only on that worktree. Never `git -C <other-path>` or `cd` out; the harness refuses it.
  Work that needs the main checkout (claim, land, worktree removal) happens only after `ExitWorktree` or before entering.
- In the main checkout, only the **Claim** and **Land** steps commit, reset, or move `main`.
- **Land** steps 4–7: run each step as its own command and check its result before the next. Never pipe `git merge` or
  `git push` (`| tail` hides the failure); use `-q` for less output.
- Main checkout dirty at any step: stop and tell the user; never stash, reset, or discard there.
- Never commit, reset, or discard in another session's worktree.
- `.claude/worktrees/` is gitignored.

## Resuming
- The run's worktree already exists: enter it (`EnterWorktree` with `path`), find where the run left off from its commits
  and uncommitted changes, and continue.
- Branch exists but its worktree doesn't: `git worktree add .claude/worktrees/<branch> <branch>`, enter it, and continue.
- dev, item **In progress** with no worktree or local branch: another session or machine has it. Stop and tell the user.
