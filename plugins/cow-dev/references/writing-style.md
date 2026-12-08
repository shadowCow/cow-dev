# Writing Style

Applies to everything written into `backlog/`, `specs/`, and `docs/`, and to plans and gates in chat.

- Bullets, not paragraphs. One fact per bullet.
- A bullet fits on one line (~120 chars). Longer → split it or nest sub-bullets.
- Fragments are fine. Drop filler, hedging, and preamble ("This item aims to…", "It's worth noting…").
- Don't restate what the title, an ancestor spec, the item entry, or the code already says.
- Prose only where a list can't carry it (e.g. a `docs/` how-to step needing a sentence of explanation) — still short.

Bad:

```md
This item is about making sure that when a player loses their connection, they are able to get back into
the game they were playing. Currently, if the page reloads, the client forgets which game it was in.
```

Good:

```md
- Reload loses the player's game; client forgets the game id.
- Goal: rejoin the same seat after reload or disconnect.
```
