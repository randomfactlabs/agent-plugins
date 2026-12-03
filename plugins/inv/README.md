# inv

The hosted [Investment Analyzer](https://inv.randomfact.com) MCP server,
packaged as a plugin so it installs with one command instead of a
`claude mcp add` line.

Once connected, Claude can read your household's accounts, trades, balances
and portfolio value, record trades and balance snapshots, and stress-test the
retirement plan with the app's own Monte Carlo engine, all under your own
sign-in and your own role in the household. Setup, what to ask it, and what it
can't do are in the app's docs:
[Connect your AI assistant](https://inv.randomfact.com/docs/connect-your-ai-assistant).

## What the plugin contains

Only the server registration, [`.mcp.json`](.mcp.json): the hosted server
`inv` over HTTP at `https://mcp.inv.randomfact.com` (the server root, with no
`/mcp` path). It carries **no credentials**.

There are deliberately no skills or commands in this plugin. The server
already serves everything an agent needs, and keeps it current without a
plugin update:

- its **instructions**, which every client receives on connect;
- a **`get_help`** tool with topics on interrogating the plan, portfolio data,
  recording trades and updating balances;
- two **prompts**, `plan-review` and `checkup` (below).

A copy of any of those here would drift from the server's.

## Signing in

The server is OAuth 2.1. After installing, run `/mcp`, select the Investment
Analyzer server and complete the sign-in in your browser with the same Google
account you use for the app. Tokens refresh automatically afterwards.
Installing the plugin does **not** sign you in.

> **Headless caveat:** in `claude -p` / Agent SDK runs there is no `/mcp`
> panel to complete OAuth, so the tools report as unavailable until you have
> signed in once in an interactive session.

An assistant acts on your **default** household. If you belong to more than
one, choose the default in the app.

## Names you will see

Claude Code names a plugin's MCP server `plugin:<plugin>:<server>`, so this
one is **`plugin:inv:inv`** in `/mcp`, and its tools are
`mcp__plugin_inv_inv__<tool>`.

The server's two prompts are slash commands under that same server name. In
the `/` picker they are listed as:

| Picker entry | What it does |
| :----------- | :----------- |
| `/plugin:inv:inv:plan-review [focus]` | Interrogates the retirement plan one change at a time, ranks what it is most sensitive to, and offers to save the interesting variants as scenarios. Never writes to your plan. Pass a focus (`healthcare`, `retiring at 55`) to probe one question. |
| `/plugin:inv:inv:checkup` | A read-only data-health sweep: price coverage, stale prices, balance snapshots, allocation and the plan's success percentage, ending with a repair list. |

Typing `/plan-review` or `/checkup` finds them in the picker. The full
command name, which always works when typed in full, is
`/mcp__plugin_inv_inv__plan-review` (and `/mcp__plugin_inv_inv__checkup`).

The app's docs call these `/inv:plan-review` and `/inv:checkup`. That is the
name they get from a **manual** registration under the name `inv`; installed
through this plugin they carry the plugin prefix above instead. Nothing else
differs.

## If you already added the server by hand

If you followed the app's docs and ran
`claude mcp add --transport http --scope user inv https://mcp.inv.randomfact.com`,
Claude Code sees the plugin's server as a duplicate of yours (same URL), keeps
your registration, and skips the plugin's with a notice that it is the same
server as your `inv`. Everything keeps working under the `inv` name. (A
registration that came from a repository's `.mcp.json`, `--scope project`, is
the exception: Claude Code runs both.)

To use the plugin's registration instead, remove yours:

```
claude mcp remove --scope user inv
```

and start a new session. You may be asked to sign in again under the new
server name.

## Install

```
/plugin marketplace add randomfactlabs/agent-plugins
/plugin install inv@randomfactlabs
```

Or, for local development:

```
claude --plugin-dir ./plugins/inv
```
