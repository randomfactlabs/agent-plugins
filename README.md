# agent-plugins

Claude Code plugins for the Random Fact product suite.

This repository is a Claude Code **plugin marketplace**: the catalog lives at
[`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) and each
plugin sits in its own subdirectory under [`plugins/`](plugins/).

## Plugins

| Plugin | Description |
| :----- | :---------- |
| [`can`](plugins/can) | Slash commands for the Can kanban workflow (`/can:pr`, `/can:deliver`), bundling the hosted Can MCP server. |
| [`inv`](plugins/inv) | The hosted Investment Analyzer MCP server: portfolio, trades, balances and the retirement plan as tools, plus the `plan-review` and `checkup` prompts. |

## Install

Add this marketplace, then install the plugins you want:

```
/plugin marketplace add randomfactlabs/agent-plugins
/plugin install can@randomfactlabs
/plugin install inv@randomfactlabs
```

The `can` and `inv` plugins each register and auto-start a hosted MCP server
(Can's and Investment Analyzer's). Both use OAuth 2.1, so the first time you
use one, run `/mcp` and complete its one-time sign-in in the browser; tokens
refresh automatically thereafter. Installing a plugin does **not** authenticate
you — that interactive step is per-user and unavoidable.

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

## Layout

```
agent-plugins/
├── .claude-plugin/
│   └── marketplace.json        # marketplace catalog (lists every plugin)
└── plugins/
    ├── can/
    │   ├── .claude-plugin/
    │   │   └── plugin.json     # plugin manifest
    │   ├── .mcp.json           # bundled Can MCP server registration
    │   └── skills/
    │       ├── pr/
    │       │   └── SKILL.md     # /can:pr
    │       └── deliver/
    │           └── SKILL.md     # /can:deliver
    └── inv/
        ├── .claude-plugin/
        │   └── plugin.json     # plugin manifest
        └── .mcp.json           # bundled Investment Analyzer MCP server registration
```

Manifests live in `.claude-plugin/`; everything else (`skills/`, `.mcp.json`)
sits at the plugin root.
