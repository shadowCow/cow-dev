# Backlog Process

`backlog/` holds **only pending and in-progress work**. Finished work is deleted, not archived; git history is the record.

## Repo layout

```
backlog/
├── items/<item-id>.md   # optional per-item file: extra context and/or a breakdown
├── README.md            # short pointer to this process
└── backlog.md           # "In progress" + "Backlog" (priority-ordered)
docs/                    # developer docs: conventions, how to build/test/run tooling
specs/                   # living description of product behavior
```

`/cow-dev:init` creates this layout: `backlog.md` with `Next id: 0001` and empty sections, and `backlog/README.md`:

```md
# Backlog

Pending and in-progress work. The list is in [`backlog.md`](backlog.md); `items/<item-id>.md` files hold
extra context or a breakdown for a single item. Process: managed by the
[cow-dev plugin](https://github.com/shadowCow/cow-dev/blob/main/plugins/cow-dev/references/backlog-process.md).
```

## Items

- Every item id is `NNNN-short-name`: a 4-digit, zero-padded number plus a short kebab-case name, e.g. `0042-stable-user-ids`. The number alone (`#0042`) also identifies the item.
- Numbers come from the `Next id` counter in `backlog.md`, starting at `0001`. They are **never reused** for the life of the project, even after an item is deleted.
- A `backlog.md` entry is the id plus one line. More context goes in `items/<item-id>.md`, linked from the entry:

  ```md
  1. `0042-stable-user-ids` — Derive user ids from normalized usernames so history survives a restart.
     [details](items/0042-stable-user-ids.md)
  ```

- Write entries and item files per `${CLAUDE_PLUGIN_ROOT}/references/writing-style.md`.

## Item files

`items/<item-id>.md` has these sections, in order, all bullets. Omit empty sections.

- **Context**: the problem, goal, and relevant facts not in the entry.
- **Notes**: decisions, constraints, open questions, links.
- **Breakdown**: see **Breakdowns**.

```md
# 0042-stable-user-ids

## Context
- User ids are random per session; a server restart orphans history.
- Usernames are unique, case-insensitive.

## Notes
- Normalize: lowercase + NFC. Decided with user 2026-11-02.
- Open: migrate existing history, or drop it?

## Breakdown
- [ ] `normalize-usernames` — one normalization fn, used at sign-up and sign-in
- [ ] `derive-ids` — id = hash of normalized username
```

## `backlog.md`

Starts with the counter line, then two sections:

```md
# Backlog

Next id: 0043
```


1. **In progress**: items being worked on now. Order doesn't matter.
2. **Backlog**: everything not started, in **priority order** (top = next). Use `1.` for every entry.

## Sizing

An item (or sub-item) is **small** — a good size for one unit of dev work — if it is any of:

- a single behavior change,
- 10 or fewer files affected,
- a purely mechanical change.

Anything bigger should be refined into smaller pieces.

## Slicing

Working software over complete software.

- Split by working slice, not by layer: each piece leaves the product working and deployable.
- First piece: the thinnest version that works end to end.
- Polish, edge cases, nice-to-haves: later sub-items or follow-ups.
- Order a breakdown so something works as early as possible.

## Lifecycle

- **Add**: take the `Next id` number and increment the counter. Take ids as late as possible from an up-to-date `main` (dev: at cleanup, after rebasing); a collision is a sync conflict, resolved by renumbering (git workflow). Insert the entry at its priority position in **Backlog**. Add `items/<item-id>.md` only if needed.
- **Refine**: break an item down by either or both:
  - **children**: a `## Breakdown` section in the item's file (create the file if needed);
  - **follow-ups**: independent new top-level items with their own entries/files.

  The original item is kept. Refining does **not** start an item.
- **Start**: move the entry from **Backlog** to **In progress**. Starting a sub-item marks it `[~]` and moves the parent to **In progress** if it isn't there.
  - Start is the claim: dev commits and pushes it on `main` at once, so other sessions see it.
  - Don't start an item already **In progress**.
- **Complete**:
  - a sub-item: mark it `[x]`;
  - an item (all sub-items `[x]`, or no breakdown): delete its entry from `backlog.md` and its `items/<item-id>.md`.

## Breakdowns

One ordered, **flat** checklist in the item's file. Each sub-item has a short kebab-case name, unique within the file (no number):

| Box   | Status      |
| ----- | ----------- |
| `[ ]` | not started |
| `[~]` | in progress |
| `[x]` | done        |

```md
## Breakdown

- [x] `persist-game-id` — client remembers which game it was in
- [~] `rejoin-command` — server re-auths and replays the seat's view
- [ ] `rejoin-ui` — resume prompt on load
```

- Sub-items run top to bottom unless a note says otherwise.
- Done sub-items stay `[x]` until the whole item is complete.
- A sub-item that is too big becomes a new top-level item (new id), linked from the sub-item — no nested breakdowns.
- Refer to a sub-item as `<item-id>/<sub-item-name>`, e.g. `0042-stable-user-ids/rejoin-ui` or `#0042/rejoin-ui`.
