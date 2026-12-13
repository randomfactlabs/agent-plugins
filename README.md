# agent-plugins

Plugins for the Random Fact product suite, for Claude Code and the ChatGPT
desktop app.

This repository is a **plugin marketplace** in Claude Code's format, which the
ChatGPT desktop app also reads: the catalog lives at
[`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) and each
plugin sits in its own subdirectory under [`plugins/`](plugins/).

## Plugins

| Plugin | Description |
| :----- | :---------- |
| [`can`](plugins/can) | Slash commands for the Can kanban workflow (`/can:pr`, `/can:deliver`), bundling the hosted Can MCP server. |
| [`inv`](plugins/inv) | The hosted Investment Analyzer MCP server: your household's accounts, trades, balances and retirement plan, with its `plan-review` and `checkup` prompts. |
| [`taz`](plugins/taz) | The hosted Transaction Analyzer MCP server: your transactions, their summaries and the uncategorized report, and the categories and rules that categorize them. |
| [`onevolume`](plugins/onevolume) | The hosted One Volume MCP server: your catalog's profile, craft fields and pieces, and photos from your computer, with the `/onevolume:load` skill for loading a folder of photos or a spreadsheet. |

## Install

Add this marketplace, then install the plugins you want:

```
/plugin marketplace add randomfactlabs/agent-plugins
/plugin install can@randomfactlabs
/plugin install inv@randomfactlabs
/plugin install taz@randomfactlabs
/plugin install onevolume@randomfactlabs
```

Each plugin registers and auto-starts its product's hosted MCP server. Those
servers use OAuth, so the first time you use one, run `/mcp` and complete the
one-time sign-in in the browser; tokens refresh automatically thereafter.
Installing a plugin does **not** authenticate you — that interactive step is
per-user and unavoidable.

### ChatGPT desktop app

In the ChatGPT desktop app, open **Settings**, then **Plugins**, click **Add**
and choose **Add a marketplace**, and enter:

```
https://github.com/randomfactlabs/agent-plugins
```

The plugins are listed as **Investment Analyzer**, **Transaction Analyzer**,
**Can** and **One Volume**. Install the one you want and sign in with Google
when it asks (One Volume also takes an email sign-in link). Inv and Taz were
tried this way on a Plus plan on 6 December 2026; One Volume has not been tried
there yet. Can's `/can:pr` and `/can:deliver` skills are written for Claude
Code.

## Develop locally

Test a plugin without installing it:

```
claude --plugin-dir ./plugins/can
```

Then `/reload-plugins` to pick up edits, and `/can:pr` to try the command.
Validate the manifests before committing:

```
claude plugin validate ./plugins/can
```

Each plugin carries two manifests. `.claude-plugin/plugin.json` is Claude
Code's. `.codex-plugin/plugin.json` is the one ChatGPT reads, and its
`interface` block holds what ChatGPT shows: `displayName` (the name in the
plugin list), the descriptions, starter prompts, and the icon in `assets/`.
Without it, ChatGPT falls back to the Claude manifest and lists the plugin by
its bare `name` (`inv`, `taz`). A release bumps `version` in three places that
must agree: both manifests and the plugin's entry in
`.claude-plugin/marketplace.json`.

## Layout

```
agent-plugins/
├── .claude-plugin/
│   └── marketplace.json        # marketplace catalog (lists every plugin)
└── plugins/
    ├── can/
    │   ├── .claude-plugin/
    │   │   └── plugin.json     # Claude Code manifest
    │   ├── .codex-plugin/
    │   │   └── plugin.json     # ChatGPT manifest (display name, icon)
    │   ├── assets/icon.png
    │   ├── .mcp.json           # bundled Can MCP server registration
    │   └── skills/
    │       ├── pr/
    │       │   └── SKILL.md    # /can:pr
    │       └── deliver/
    │           └── SKILL.md    # /can:deliver
    ├── inv/
    │   ├── .claude-plugin/
    │   │   └── plugin.json     # Claude Code manifest
    │   ├── .codex-plugin/
    │   │   └── plugin.json     # ChatGPT manifest (display name, icon)
    │   ├── assets/icon.svg
    │   └── .mcp.json           # bundled Investment Analyzer MCP server registration
    ├── taz/
    │   ├── .claude-plugin/
    │   │   └── plugin.json     # Claude Code manifest
    │   ├── .codex-plugin/
    │   │   └── plugin.json     # ChatGPT manifest (display name, icon)
    │   ├── assets/icon.svg
    │   └── .mcp.json           # bundled Transaction Analyzer MCP server registration
    └── onevolume/
        ├── .claude-plugin/
        │   └── plugin.json     # Claude Code manifest
        ├── .codex-plugin/
        │   └── plugin.json     # ChatGPT manifest (display name, icon)
        ├── assets/icon.svg
        ├── .mcp.json           # bundled One Volume MCP server registration
        └── skills/
            └── load/
                └── SKILL.md    # /onevolume:load
```

Manifests live in `.claude-plugin/` and `.codex-plugin/`; everything else (`skills/`, `.mcp.json`)
sits at the plugin root.
