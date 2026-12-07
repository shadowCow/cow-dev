# Specs Format

`specs/` is a living tree describing the product **from the user's point of view**. It guides implementation, test writing, and dev decisions.

## What belongs in `specs/`

Anything that shapes what users can observe or are guaranteed. Everything else (implementation, architecture that users can't observe) goes in `docs/` or the code.

## Tree

```
specs/
├── spec.md                  # root
├── accounts/
│   ├── spec.md              # interior
│   └── sign-in/spec.md      # leaf
└── play-a-game/
    ├── spec.md
    ├── game-state/spec.md
    └── winning/spec.md
```

- One `spec.md` per node; children are subfolders.
- Decompose by **capability** (what users can do), not by component.
- Upper levels hold intent and decisions; leaves hold concrete user interactions.
- `/cow-dev:init` creates the root `specs/spec.md`.

## Inheritance

Decisions and constraints at a node apply to every node below it. Lower levels must fit all ancestors. Don't repeat inherited entries.

## Sections

| Node     | Sections |
|----------|----------|
| Root     | Purpose, Goals, Decisions, Constraints, Children |
| Interior | Purpose, Decisions, Constraints, Children |
| Leaf     | Purpose, Constraints, Behaviors |

- **Behaviors appear only in leaves** (strict). A one-off rule that fits no existing leaf gets its own small leaf.
- Omit empty sections.

| Entry | Id | Form |
|-------|----|------|
| Goal       | `G1` | What the product promises users. |
| Decision   | `D1` | A choice or trade-off preference, with **Why** (the user-facing goal it serves) and **Trade-off** (what it costs). |
| Constraint | `C1` | A plain rule or quality attribute (incl. performance). |
| Behavior   | `B1` | What a user experiences in a concrete interaction. Prefer *When / While / If … then …* where it adds precision. |

## Examples

Interior (`specs/play-a-game/spec.md`):

```md
# Play a game

Purpose: Two players play a full match against each other online.

## Decisions
- D1: The server is authoritative over all game state.
  - Why: players can't gain an advantage by tampering with their client.
  - Trade-off: higher server cost; every action waits a network round trip.
- D2: Favor fairness over latency when they conflict.
  - Why: a fast but exploitable game isn't worth playing.
  - Trade-off: some actions feel slower.

## Constraints
- C1: Every action is acknowledged within 200 ms on a typical connection.

## Children
- [Game state](game-state/spec.md)
- [Winning](winning/spec.md)
```

Leaf (`specs/play-a-game/game-state/spec.md`):

```md
# Game state

Purpose: Players see the state of the game they're in.

## Behaviors
- B1: When I request game state, it contains nothing hidden from me (e.g. my opponent's hand or deck order).
- B2: When my opponent acts, I see the result without refreshing.
```

## Ids

- Local to the file. Refer to one as `<spec path>#<id>`, e.g. `specs/play-a-game#D1`.
- Never renumber; ids of removed entries aren't reused within the file.
