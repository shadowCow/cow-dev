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

If `backlog/` is missing, create it with this layout. `backlog/README.md`:

```md
# Backlog

Pending and in-progress work. The list is in [`backlog.md`](backlog.md); `items/<item-id>.md` files hold
extra context or a breakdown for a single item. Process: managed by the
[cow-dev plugin](https://github.com/shadowCow/cow-dev/blob/main/plugins/cow-dev/references/backlog-process.md).
```

## Items

- Every item has a **unique kebab-case id** that is also a valid filename. Ids are never reused while the item exists.
- A `backlog.md` entry is the id plus one or two sentences. More context goes in `items/<item-id>.md`, linked from the entry:

  ```md
  1. **`stable-user-ids`** — Derive user ids from normalized usernames so history survives a restart.
     [details](items/stable-user-ids.md)
  ```

## `backlog.md`

Two sections, in order:

1. **In progress**: items being worked on now. Order doesn't matter.
2. **Backlog**: everything not started, in **priority order** (top = next). Use `1.` for every entry.

## Sizing

An item (or sub-item) is **small** — a good size for one unit of dev work — if it is any of:

- a single behavior change,
- 10 or fewer files affected,
- a purely mechanical change.

Anything bigger should be refined into smaller pieces.

## Lifecycle

- **Add**: insert the entry at its priority position in **Backlog**. Add `items/<item-id>.md` only if needed.
- **Refine**: break an item down by either or both:
  - **children**: a `## Breakdown` section in the item's file (create the file if needed);
  - **follow-ups**: independent new top-level items with their own entries/files.

  The original item is kept. Refining does **not** start an item.
- **Start**: move the entry from **Backlog** to **In progress**. Starting a sub-item marks it `[~]` and moves the parent to **In progress** if it isn't there.
- **Complete**:
  - a sub-item: mark it `[x]`;
  - an item (all sub-items `[x]`, or no breakdown): delete its entry from `backlog.md` and its `items/<item-id>.md`.

## Breakdowns

One ordered, **flat** checklist in the item's file. Each sub-item has a kebab-case id unique within the file:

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
- A sub-item that is too big becomes a new top-level item, linked from the sub-item — no nested breakdowns.
- Refer to a sub-item as `<item-id>/<sub-item-id>`.
