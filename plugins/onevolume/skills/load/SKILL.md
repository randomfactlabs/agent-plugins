---
description: Load a local folder of piece photos and/or a spreadsheet (CSV, TSV, XLSX, or JSON) into the maker's One Volume catalog. Reads the catalog, leaves out buyer details and prices, shows a dry run, and writes only after the maker confirms. Invoke as /onevolume:load [folder or spreadsheet].
argument-hint: "[folder or spreadsheet]"
---

# /onevolume:load

Load the pieces in `$ARGUMENTS` (a folder of photos, a spreadsheet, or both)
into the maker's One Volume catalog. If no path was given, ask which folder or
spreadsheet to use.

The step-by-step procedure lives on the One Volume server, so it stays current
with the tools. Do not reproduce it from memory: fetch it and follow it.

1. **Check the tools.** The One Volume tools (`get_catalog` and the rest) come
   from this plugin's server, `plugin:onevolume:onevolume`. If they are
   missing, or a call returns 401, stop and ask the maker to sign in: in
   Claude Code, run `/mcp`, choose `plugin:onevolume:onevolume`, and sign in
   with their One Volume account on the page that opens in the browser. Then
   try again. There is no key or environment variable to set. Never make up
   catalog data.
2. **Read the catalog.** Call `get_catalog` first. If it returns 404, the maker
   has no catalog yet: ask them to set one up at
   <https://onevolume.art/catalog>, then stop.
3. **Load the procedure.** Call `get_help` with `topic: "bulk-load"` and follow
   it step by step: inspect the files read-only, show the maker a dry run, and
   write only after they confirm it. If `get_help` fails, tell the maker and
   stop before writing anything.

## Rules that always hold

- **No buyer details.** Never put a buyer's or gift recipient's full name,
  email address, phone number, or street address in a title, story, photo alt
  text, or public craft field. If the files hold them, leave them out and say
  so.
- **No prices or sales.** Never add a price, a sale status, or a store link to
  any piece field.
- **Never invent details.** Write only what the maker, their files, or their
  folder names say.
- **Ask before deleting.** `delete_piece` cannot be undone, and `update_piece`
  with `photos` replaces the whole photo list.
- **The piece limit counts drafts.** The room left is `billing.pieceLimit`
  minus `billing.pieceCount` from `get_catalog`, and drafts count too. If the
  batch holds more pieces than that, say so: only that many can be created
  until the maker deletes pieces they no longer need or adds room in Plan &
  billing. Never assume a limit `get_catalog` did not report.

## Photos

Call `create_photo_upload_url` once per photo and run the `curl` command it
returns with your shell, replacing `PHOTO_PATH` with the file's path (in
Windows PowerShell, use `curl.exe`), then pass the photo object it prints
unchanged in the piece's `photos`. Never read an image into the conversation
or encode it as text.
