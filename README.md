# cow-dev

A Claude Code plugin for my general-purpose dev workflow, skills, and agents.

This repo is a **self-hosted marketplace**: it contains both the marketplace catalog
(`.claude-plugin/marketplace.json`) and the plugin it lists (`plugins/cow-dev/`).

## Layout

```
cow-dev/
├── .claude-plugin/
│   └── marketplace.json          # marketplace catalog (lists the plugin below)
└── plugins/
    └── cow-dev/
        ├── .claude-plugin/
        │   └── plugin.json       # plugin manifest (no "version" → tracks latest commit)
        ├── references/
        │   ├── backlog-process.md  # backlog rules shared by the skills
        │   ├── gates.md            # how gates are presented
        │   ├── specs-format.md     # specs/ tree format
        │   └── writing-style.md    # terse, bulleted writing for backlog/specs/docs
        ├── skills/
        │   ├── architecture/SKILL.md     # auto-loaded when writing production code
        │   ├── init/SKILL.md       # /cow-dev:init
        │   ├── refine/SKILL.md     # /cow-dev:refine <item-id>
        │   ├── dev/SKILL.md        # /cow-dev:dev <item-id | item-id/sub-item-name>
        │   └── test-guidelines/SKILL.md  # auto-loaded when writing tests
        └── agents/                 # read-only reviewers used at gates
            ├── architecture-reviewer.md
            ├── plan-reviewer.md
            ├── spec-reviewer.md
            ├── spec-conformance-reviewer.md
            └── test-reviewer.md
```

## Workflow

Consuming repos use `backlog/`, `docs/` (dev conventions, tooling) and `specs/` (living product behavior).

- **`/cow-dev:init`**: one-time setup in a repo. Adds whatever is missing: `backlog/`, the root spec (drafted by
  interviewing you), an optional OOUX object map (`specs/objects.md`), build/test instructions in `docs/`, and a
  workflow section in `CLAUDE.md`.
  `refine` and `dev` stop and suggest it if the repo isn't set up.
- **`/cow-dev:refine <item-id>`**: sizes a backlog item and breaks it into children or follow-ups if it's too
  big. Gate: approve | revise | discuss.
- **`/cow-dev:dev <item>`**: plan → specs → code → docs → cleanup, with a gate after each phase. If the item
  turns out to be too big, it runs refine and stops.

## Installing in a project

### Manually

```
/plugin marketplace add shadowCow/cow-dev
/plugin install cow-dev@cow-dev
```

### Automatically, via project settings

Add this to the consuming project's `.claude/settings.json`. Anyone who opens the
project, including you on another machine, will be prompted to install the plugin:

```json
{
  "extraKnownMarketplaces": {
    "cow-dev": {
      "source": {
        "source": "github",
        "repo": "shadowCow/cow-dev"
      }
    }
  },
  "enabledPlugins": {
    "cow-dev@cow-dev": true
  }
}
```

## Updates

`plugin.json` deliberately has no `version` field, so every pushed commit counts as
a new version. Consuming projects pick up changes when the marketplace refreshes, or
right away with:

```
/plugin marketplace update cow-dev
```

## Local development

To test changes without pushing, point Claude Code at the local checkout:

```
/plugin marketplace add /path/to/cow-dev
```

or load the plugin directly for one session:

```
claude --plugin-dir ./plugins/cow-dev
```
