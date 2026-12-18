---
name: parallel
description: Find pairs of backlog items that can be worked on in parallel with minimal overlap — report only, changes nothing.
disable-model-invocation: true
---

# parallel

Follow the backlog process in `${CLAUDE_PLUGIN_ROOT}/references/backlog-process.md` and the writing style in `${CLAUDE_PLUGIN_ROOT}/references/writing-style.md`. Read-only: never edit, commit, or claim anything.

**Setup check** first: if `backlog/backlog.md`, `specs/spec.md`, or `docs/` is missing, stop and suggest `/cow-dev:init`.

## Steps
1. `git pull --ff-only` in the main checkout, so **In progress** is current. Dirty or not on `main`: skip the pull and say so.
2. **Candidates**: every whole item in **Backlog** (ignore breakdowns and sub-items).
   - **Anchor**: if any item is **In progress**, every pair must include one of them.
     If more than one is in progress, the user is already at two: say so and stop.
   - **Refine first**: candidates too big per **Sizing**. Drop them from pairing.
3. **Predict** what each remaining candidate (and the anchor) will touch: read its entry, item file, relevant `specs/` and
   `specs/objects.md`, and search the code. Don't plan in depth. Per item, list:
   - source files (and new files' likely dirs),
   - spec files,
   - modules or dirs,
   - dependencies: other candidates whose result it needs, or that need its result.

   More than ~6 items: predict in parallel with `Explore` subagents, a few items each. Give them this step, not your guesses.
4. **Pair**: every pair of candidates (or anchor + candidate).
   - **Ruled out**: a dependency either way, or any shared source file.
   - **Rank** the rest: fewer shared spec files, then fewer shared modules, then higher combined priority (sum of positions).
   - Shared `backlog/` files never count.
5. **Report** (below).

## Report
Per `${CLAUDE_PLUGIN_ROOT}/references/writing-style.md`. Top 3 pairs, best first:

```md
### 1. `0042-stable-user-ids` + `0047-export-csv`
- `0042` touches: `src/auth/ids.ts`, `src/auth/signup.ts`; `specs/accounts/spec.md`
- `0047` touches: `src/export/csv.ts` (new); `specs/reports/export/spec.md`
- Overlap: none / shared spec `specs/spec.md` / shared module `src/core/`
- Why here: one line
```

Then, each omitted if empty:
- **Refine first**: too-big items, one line each, suggesting `/cow-dev:refine <id>`.
- **Ruled out**: notable pairs near the top of the priority order that were ruled out, with the reason.
- Fewer than 3 viable pairs: say so.

End by suggesting `/cow-dev:dev <id>` in two terminals, each started from the main checkout.
