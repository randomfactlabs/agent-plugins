# inv

The hosted [Investment Analyzer](https://inv.randomfact.com) MCP server,
packaged as a plugin so it installs from this marketplace instead of a
`claude mcp add` line.

The server reads your household's accounts, trades, balances, portfolio value
and retirement plan. It can also act on them: enter trades, record balances,
edit accounts, change the plan, and save what-if scenarios. It is **hosted
only**: there is no npm package and nothing runs locally.

## Bundled MCP server

[`.mcp.json`](.mcp.json) registers the hosted server (`inv`) over HTTP at
`https://mcp.inv.randomfact.com`. It carries **no credentials**. The server uses
OAuth and registers your client itself. After installing the plugin, run
`/mcp`, pick `plugin:inv:inv`, and sign in with Google in the browser. Use the
same Google account you use for the app. Tokens refresh automatically after
that.

Every tool acts on your **default household**, the one you chose in the app (or
your first, if you never chose). Nothing over MCP moves that choice.

> **Headless caveat:** in `claude -p` / Agent SDK runs there is no `/mcp` panel
> to complete OAuth, so the Inv tools report as unavailable until you have
> authenticated once in an interactive session.

## What you get

- **Tools**, named `mcp__plugin_inv_inv__<tool>`:
  - Reads: accounts and their valuations, trades, balances, the portfolio value
    series, allocation, top holdings, prices, and price-coverage gaps.
  - Writes: trades (single, bulk, or CSV text), balance snapshots, cash
    balances, accounts (archive, never delete), symbol aliases, the plan
    itself, and saved scenarios.
  - `simulatePlan`, which scores a what-if plan without saving anything.
  - Household membership (invites, roles) and CSV *file* upload are deliberately
    not exposed. Do those in the app.
- **`get_help`**, the server's own documentation. Call it with no arguments for
  the topic index (interrogating the plan, portfolio data, recording trades,
  updating balances).
- **Two prompts**, which Claude Code lists as slash commands:

| Command | What it does |
| :------ | :----------- |
| `/plugin:inv:inv:plan-review [focus]` | Scores the retirement plan, then probes it one change at a time with `simulatePlan`: retirement years, market assumptions, spending, Social Security, health insurance, and each goal. It ranks the fragilities by how many points each is worth, and offers to save the interesting variants as scenarios. It never writes to the plan. |
| `/plugin:inv:inv:checkup` | A read-only data-health sweep: price coverage gaps and the aliases they need, how stale prices are, the newest snapshot on each balance-tracked account, allocation, and the plan's success grade. It ends with a repair list. |

Typing `/mcp__plugin_inv_inv__plan-review` or `/mcp__plugin_inv_inv__checkup`
runs the same prompts. Only the **first word** after the command reaches the
prompt as `focus`, so use one word: `/plugin:inv:inv:plan-review healthcare`.

The prompt names carry Claude Code's prefix for a plugin's server,
`plugin:<plugin>:<server>`. If you register the server yourself as `inv` with
`claude mcp add`, the names read `/inv:plan-review` and `/inv:checkup` instead.
Use one route: Claude Code connects to a URL only once, and when a
`claude mcp add` registration has the same URL it keeps that one and skips the
plugin's server, so the plugin adds nothing. To switch to the plugin, run
`claude mcp remove inv` first. The full setup, including ChatGPT and Gemini, is
at <https://inv.randomfact.com/docs/connect-your-ai-assistant>.

## Install

```
/plugin marketplace add randomfactlabs/agent-plugins
/plugin install inv@randomfactlabs
```

Or, for local development:

```
claude --plugin-dir ./plugins/inv
```

In the **ChatGPT desktop app**, open **Settings**, then **Plugins**, click
**Add** and choose **Add a marketplace**, enter
`https://github.com/randomfactlabs/agent-plugins`, and install **Investment Analyzer**.
ChatGPT reads [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) for that
name and the icon.
