# taz

The hosted [Transaction Analyzer](https://taz.randomfact.com) MCP server,
packaged as a plugin so it installs from this marketplace instead of a
`claude mcp add` line.

The server reads your bank and credit card transactions, summarizes them, and
reports what is still uncategorized. It can also act on them: create and edit
the categories and rules that categorize them, override a single transaction's
category, and delete or restore transactions. This plugin uses the **hosted**
server; it does not run the `@randomfact/taz-mcp` npm package locally.

## Bundled MCP server

[`.mcp.json`](.mcp.json) registers the hosted server (`taz`) over HTTP at
`https://mcp.taz.randomfact.com`. It carries **no credentials**. The server uses
OAuth and registers your client itself. After installing the plugin, run
`/mcp`, pick `plugin:taz:taz`, and sign in with Google in the browser. Use the
same Google account you use for the app. Tokens refresh automatically after
that.

Every tool acts on your **personal workspace**. A request signed in over OAuth
is pinned to it and cannot be pointed at a shared workspace, so the agent sees
only your own transactions, never one you share with someone else.

> **Headless caveat:** in `claude -p` / Agent SDK runs there is no `/mcp` panel
> to complete OAuth, so the Taz tools report as unavailable until you have
> authenticated once in an interactive session.

## What you get

**Tools**, named `mcp__plugin_taz_taz__<tool>`. The list is curated, not
everything the API can do.

- Reads: transactions (paginated and filtered with the app's query language,
  for example `category eq 'Groceries' and transactionDate ge 20250101`),
  summaries (count, debit and credit totals, by category and by match status),
  a full export of categories, rules and transactions, categories, rules, the
  transactions a rule matches, and the uncategorized report.
- `testRule`, which previews what a rule would match without saving it.
- Writes: categories (create, rename, delete, restore a deleted one; deleting
  one that rules use moves them to another category), rules (create, edit,
  delete, bulk delete, restore deleted ones,
  reapply all), `suggestRules` (creates rules for merchants no rule covers yet),
  a per-transaction category override, delete and undelete (single and batch),
  a duplicate scan and dismissing a duplicate cluster, and importing an export
  bundle. Rule and category changes re-categorize your existing transactions
  automatically.

Deliberately not exposed, so do these in the app:

- **Uploading a statement.** It's a file upload, which a tool call can't carry.
- **Confirming a CSV column mapping** for a format the app doesn't recognize. A
  person agrees to every mapping before it is applied.
- **Workspaces and invitations.** The API refuses OAuth tokens on every
  workspace-management and invitation route.
- **Admin endpoints.** OAuth tokens carry no email, so they can't pass the
  admin check.

The server has no prompts, so the plugin adds no slash commands.

## Things to ask

- "What did I spend on restaurants last year, by month?"
- "Which transactions are still uncategorized, and what rules would cover
  them?"
- "Write a rule that puts anything from Trader Joe's in Groceries, and show me
  what it would match first."
- "Rename the Dining category to Restaurants."

## Install

```
/plugin marketplace add randomfactlabs/agent-plugins
/plugin install taz@randomfactlabs
```

Or, for local development:

```
claude --plugin-dir ./plugins/taz
```

In the **ChatGPT desktop app**, open **Settings**, then **Plugins**, click
**Add** and choose **Add a marketplace**, enter
`https://github.com/randomfactlabs/agent-plugins`, and install **Transaction Analyzer**.
ChatGPT reads [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) for that
name and the icon.

The Transaction Analyzer docs register the same server by hand as
`transaction-analyzer` with `claude mcp add`. Use one route: Claude Code
connects to a URL only once, and when a `claude mcp add` registration has the
same URL it keeps that one and skips the plugin's server, so the plugin adds
nothing. To switch to the plugin, run `claude mcp remove transaction-analyzer`
first. The full setup, including ChatGPT and Gemini, is at
<https://taz.randomfact.com/docs/connect-your-ai-assistant>.
