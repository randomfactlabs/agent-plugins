# onevolume

The hosted [One Volume](https://onevolume.org) MCP server and the
`/onevolume:load` skill, packaged as a plugin so they install from this
marketplace instead of a `claude mcp add` line.

The server reads and updates one maker's catalog of physical pieces: the
profile, the craft fields, and the pieces themselves. It can create, change,
and delete pieces, import up to 100 pieces in one call, and attach photos from
your computer. It is **hosted only**: there is no key to copy and nothing runs
locally.

## Bundled MCP server

[`.mcp.json`](.mcp.json) registers the hosted server (`onevolume`) over HTTP at
`https://mcp.onevolume.org`. It carries **no credentials**. The server uses
OAuth and registers your client itself. After installing the plugin, run
`/mcp`, pick `plugin:onevolume:onevolume`, and sign in with your One Volume
account (Google or an email link) on the page that opens in your browser.
Tokens refresh automatically after that.

Every tool acts as the maker who signed in, on their catalog only. Remove the
agent's access anytime under Connected apps in
[Catalog settings](https://onevolume.org/catalog/settings).

> **Headless caveat:** in `claude -p` / Agent SDK runs there is no `/mcp` panel
> to complete OAuth, so the One Volume tools report as unavailable until you
> have authenticated once in an interactive session.

## What you get

- **Tools**, named `mcp__plugin_onevolume_onevolume__<tool>`:
  - Reads: `get_catalog` (the profile, the craft fields, and how many pieces
    your plan can publish), `list_pieces`, and `get_piece`.
  - Writes: `update_catalog` (profile, appearance, craft fields),
    `create_piece`, `update_piece`, `import_pieces` (1 to 100 pieces per
    call), and `delete_piece`, which cannot be undone, so the server tells the
    agent to ask you first.
  - `create_photo_upload_url`, which returns a one-time address and a `curl`
    command. The agent runs the command with its shell, so the photo goes from
    your disk to One Volume without passing through the conversation. Each
    address takes one JPEG, PNG, WebP, or HEIC file up to 20 MB, once, within
    five minutes.
  - API keys, connected apps, deleting the catalog, billing, and custom
    domains are deliberately not exposed. Do those in the app.
- **`get_help`**, the server's own documentation. Topic `bulk-load` is the
  step-by-step procedure for loading a folder of photos or a spreadsheet.
- **One skill:**

| Command | What it does |
| :------ | :----------- |
| `/onevolume:load [folder or spreadsheet]` | Loads a local folder of piece photos and/or a spreadsheet (CSV, TSV, XLSX, or JSON) into your catalog. It reads the catalog, follows the server's `bulk-load` procedure, leaves out buyer details and prices, shows you a dry run, and writes only after you confirm. |

The skill is thin on purpose: it signs the agent in, reads the catalog, and
then follows `get_help` topic `bulk-load`, so the procedure stays the one the
server serves. The server also offers the same procedure as an MCP prompt,
which Claude Code lists as `/plugin:onevolume:onevolume:bulk-load`.

Piece pages carry no prices, sold badges, buy buttons, or sales links, and no
buyer details. The server's instructions and the skill tell the agent to leave
those out of every piece field.

## Things to ask

- "/onevolume:load ~/Pictures/bowls-2026 and ~/Pictures/bowls-2026/pieces.csv"
- "Which of my pieces are still drafts?"
- "How many more pieces can my plan publish?"
- "Add a Wood species craft field to my catalog."

## Install

```
/plugin marketplace add randomfactlabs/agent-plugins
/plugin install onevolume@randomfactlabs
```

Or, for local development:

```
claude --plugin-dir ./plugins/onevolume
```

In the **ChatGPT desktop app**, open **Settings**, then **Plugins**, click
**Add** and choose **Add a marketplace**, enter
`https://github.com/randomfactlabs/agent-plugins`, and install **One Volume**.
ChatGPT reads [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) for that
name and the icon.

The One Volume docs register the same server by hand as `onevolume` with
`claude mcp add`. Use one route: Claude Code connects to a URL only once, and
when a `claude mcp add` registration has the same URL it keeps that one and
skips the plugin's server, so the plugin's server adds nothing. That
registration also lists the server's prompt as `/onevolume:bulk-load`, beside
this plugin's `/onevolume:load` skill. To switch to the plugin, run
`claude mcp remove onevolume` first. The full setup is at
<https://onevolume.org/docs>.
