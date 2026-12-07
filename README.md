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
        ├── skills/               # skills/<skill-name>/SKILL.md
        └── agents/               # agents/<agent-name>.md
```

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
