---
name: vellwyn
description: >-
  Search, read and write the user's Vellwyn notes, pages and databases with the vellwyn CLI (or Vellwyn's MCP tools
  when connected). Use when the user mentions Vellwyn, their notes, workspace, Inbox or a Vellwyn database, or asks to
  save, find or update something there.
license: MIT
metadata:
  version: "0.2.0"
  homepage: https://vellwyn.com
---

# Vellwyn

Vellwyn is a notes app with pages, folders and databases. The `vellwyn` command line tool (npm package `@vellwyn/cli`)
and Vellwyn's MCP tools let you work in the user's workspace on their behalf. This file is the short guide; the full
list of commands, flags, output shapes and exit codes is in [references/commands.md](references/commands.md).

## 1. Check the setup first

1. Run `vellwyn auth status --json`. If the command is not found, use `npx -y @vellwyn/cli` in its place.
2. On success it prints the server, the workspace and the token's prefix. Carry on.
3. If it fails with `NOT_LOGGED_IN` (exit 3), or the token is rejected, **stop and ask the user to log in themselves**:
   they create an API token in **Settings > API tokens** in Vellwyn (Read for searching and reading, Read & write
   for changes) and run `vellwyn auth login --token-stdin` in their own terminal. For a self-hosted server they add
   `--url <server address>`; without `--url` the CLI talks to Vellwyn Cloud.
4. **Never ask the user to paste a token into the chat, and never print, log, store or echo one.** Don't read the
   CLI's config file either.

## 2. If Vellwyn MCP tools are connected, use them

If your tool list has Vellwyn tools (for example from a `vellwyn` MCP server, started by `vellwyn mcp` or connected to
the server's `/api/v1/mcp` address), prefer them. Everything below still applies; only the call differs.

| CLI | MCP tool |
| --- | --- |
| `workspace` | `workspace_info` |
| `tree` | `list_tree` |
| `search` | `search_notes` |
| `page get` | `read_page` |
| `page create` | `create_page` |
| `page append` | `append_page` |
| `page update` | `update_page` |
| `page trash` | `trash_page` |
| `db list` | `list_databases` |
| `db get` | `query_database` |
| `db row add`, `db row update` | `upsert_database_row` (omit `rowId` to add, pass it to update) |

`capture` has no MCP tool. On a read-only token the write tools answer that the token has no write scope.

## 3. Using the CLI

- Always add `--json`. Results are one JSON document on stdout; on failure stdout is empty and stderr holds
  `{"error":{"code":"...","message":"..."}}`.
- Exit codes: `0` ok. `1` other failure (network, server, rate limit). `2` the request was wrong (bad flag, bad cell
  value, body too large, page holds blocks Markdown can't keep); read the message, it usually says what is valid. `3` no
  login, a bad token, a read-only token used to write, or a plan or account problem: tell the user, don't retry. `4` the
  ID doesn't exist (any more): search again, don't guess IDs.
- Long text goes through `--file <path>` or `--stdin`, not `--body`, so quoting can't break it. Give only one of
  `--body`, `--file`, `--stdin`.
- IDs come from earlier results: `pageId`, `id`, `databaseId`, `rowId`. Don't invent them.

## 4. Find

- `vellwyn search "<words>" --json` is the first move for any "find my note about..." request. Each result has
  `pageId`, `title`, `path`, `snippet`, `trashed`, `isRow` and, for a database row, `databaseId`. Add `--limit <n>`.
  If `indexing` is true in the answer, recent edits may not be searchable yet.
- `vellwyn tree --depth 2 --json` shows the folders and pages (add `--parent <id>` to look inside one,
  `--kind folder` to list only folders, `--rows` to include database rows). Use it to orient yourself or pick a parent.
- `vellwyn workspace --json` gives the workspace name, the user's role, `inboxFolderId`, `archiveFolderId` and counts.
  Notes are organised by default in PARA folders (Projects, Areas, Resources, Archive) next to an Inbox.
- Trashed items are hidden unless you pass `--trashed`.

## 5. Read

- `vellwyn page get <pageId> --json` returns the metadata and the whole page as Markdown in `markdown`. A database row is
  a page too: it also has `databaseId` and `cells`.
- `--blocks` adds a flat list of blocks (`id`, `type`, `text`) when you need to point at a block.
- Only pages can be read this way. For a database use `db get`; for a folder use `tree --parent <id>`.
- The `origin` field tells you whether an AI wrote the page and whether a person has reviewed it yet.

## 6. Write safely

- **When it is unclear where a new note belongs, put it in the Inbox:** `vellwyn page create --title "..." --inbox
  --file note.md --json`. The user files it later. Otherwise pass `--parent <folderId>` (a folder or page, never a
  database).
- **To add to an existing page use `page append`.** It adds blocks at the end and leaves everything else untouched.
- **`page update --body/--file/--stdin` replaces the whole body.** Do it only when the user asked for a rewrite:
  read the page first, keep everything they didn't ask to change, and say what you replaced. `page update` can also
  change `--title` and move the page with `--parent <id>` (`--parent root` moves it to the top level) without touching
  the body.
- If an update is refused with `CONTAINS_PROTECTED_BLOCKS` (exit 2), the page holds blocks that Markdown can't carry
  (an embedded database, a daily tasks list or a canvas frame). Use `append` instead. Add `--force` only if the user
  agrees to losing those blocks.
- **Leave the AI-written mark alone.** Pages and rows you create are marked "written by AI" until a person reviews
  them. Don't pass `--as-user` or `--reviewed` unless the user tells you to.
- **`page trash` is the only delete.** It moves the page to Trash, where the user can restore it. Confirm with the user
  before trashing anything they didn't name, and never trash to "clean up" on your own.
- Before overwriting or trashing, make sure the ID came from this workspace's results and the title matches what the user
  meant.
- Titles are limited to 200 characters. Folders have no body: `--kind folder` takes a title and a parent only.

## 7. Databases

1. `vellwyn db list --json` lists databases (`id`, `title`, `propertyCount`, `rowCount`).
2. **Before writing a row, read its schema:** `vellwyn db get <dbId> --limit 5 --json`. `properties` lists every
   property's `name`, `type` and, for select-like types, its `options`. `views` lists saved views, `rows` has the rows
   with `cells` keyed by property name. Page through rows with `--limit` (up to 200, default 100) and `--offset`;
   `--search <text>` filters; `--view <viewId>` applies a saved view's filters and sorting.
3. Add a row: `vellwyn db row add <dbId> --title "Row title" --prop "Status=In progress" --prop "Tags=a, b" --json`.
   Update one: `vellwyn db row update <dbId> <rowId> --prop "Status=Done" --json`. Both return the row's
   `rowId` and its `cells`. A row can also carry a Markdown body on creation (`--body`, `--file`, `--stdin`).
4. `--prop "Name=Value"`: the name is the property's name (case doesn't matter), or its ID. Only the properties you give
   are changed on update. An empty value (`--prop "Due="`) clears the cell. The title is set with `--title`, not `--prop`.

What each type accepts from the CLI (values arrive as text):

| Type | Value |
| --- | --- |
| text, url | any text |
| number | digits, such as `5` or `2.5` |
| checkbox | `true`, `yes`, `1` or `false`, `no`, `0` |
| select, status | one option name or ID. An unknown option is rejected with exit 2 and the list of valid options: **options are never created for you**, so ask the user before suggesting a new one |
| multi-select | option names separated by commas: `a, b` |
| date, person | can't be set with `--prop` (text is not accepted); with MCP, date takes `{"start": "2026-12-08"}` (optional `"end"`), person takes a list of user IDs |
| created or edited time, created or edited by, started or completed time | read-only; setting one is rejected |

An unknown property name is also rejected, with the list of valid properties and their types.

## 8. Markdown that survives

Bodies are written and read as Markdown. These keep their structure:

- Headings `#` to `####` (`#####` and `######` become `####`), paragraphs, bold, italic, strikethrough, inline code,
  links, quotes, dividers `---`, fenced code blocks with a language.
- Bulleted, numbered and to-do lists (`- [ ]`, `- [x]`), nested by indentation.
- GFM tables (up to 1,000 rows and 100 columns; a longer table is cut).
- Math: `$inline$` and `$$block$$`. Images `![alt](url)`.
- Callouts: `> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`, `> [!CAUTION]`, `> [!IMPORTANT]`.
- Toggles: `<details><summary>Title</summary> ... </details>`.
- Links to other pages are written `[Title](rn:page:<pageId>)`, and dates `[2026-12-08](rn:date:2026-12-08)`. Keep these
  exactly as you read them. A bare link on its own line becomes a bookmark.

What does not: a database can't be created from Markdown (it comes back as a plain link), and colors, alignment and
column widths are lost. Never rewrite a page you read in order to "tidy" it: you would lose those.

## 9. Limits

A request body can be at most 512 KB. Each token may make 120 reads and 60 writes a minute; beyond that the answer is a
`RATE_LIMITED` error (exit 1, HTTP 429): wait a bit and retry, and prefer one `page append` of many blocks to many small
writes. `db get` returns at most 200 rows per call.

## 10. Capture

For "save this link for later" or "jot this down", `vellwyn capture --url "https://..." --note "why it matters" --json`
puts it in the user's Vellwyn capture queue to file later (`--text <text>` or `--stdin` for plain text). It returns an
`id` and a `status`. A capture-only API token can do only this.
