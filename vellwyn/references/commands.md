# vellwyn command reference

Every command accepts `--json`. With `--json`, a result is one JSON document on stdout and an error is
`{"error":{"code":"...","message":"..."}}` on stderr. Without it, output is for people and may change.

## Global options

| Option             | Meaning                                              |
| ------------------ | ---------------------------------------------------- |
| `--json`           | Structured JSON output                               |
| `--profile <name>` | Config profile to use (env `VELLWYN_PROFILE`)        |
| `--url <url>`      | Server address override (env `VELLWYN_URL`)          |
| `--token <rn_...>` | API token override (env `VELLWYN_TOKEN`)             |
| `--config <path>`  | Config file path override (env `VELLWYN_CONFIG`)     |
| `-h`, `--help`     | Show help                                            |
| `-v`, `--version`  | Show the version (`{"version":"..."}` with `--json`) |

Connection precedence: flags, then environment variables, then the active profile. Only `auth login` falls back to
Vellwyn Cloud (`https://app.vellwyn.com`); every other command needs a profile, flags or environment, so a token for your
own server is never sent to Cloud.

## Exit codes

| Code | Meaning                                                                                                                                           |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0    | Success                                                                                                                                           |
| 1    | Other failure: network error, server error, rate limit (`RATE_LIMITED`, HTTP 429)                                                                 |
| 2    | Usage or validation: unknown flag, missing value, bad cell value (`INVALID_CELL`), `INVALID_INPUT`, body over 512 KB, `CONTAINS_PROTECTED_BLOCKS` |
| 3    | Not logged in (`NOT_LOGGED_IN`), token rejected, read-only token used to write, plan or account problem                                           |
| 4    | Not found (`NOT_FOUND`)                                                                                                                           |

## Auth

### `vellwyn auth login --token <rn_...> [--url <url>] [--profile <name>] [--token-stdin]`

Checks the token against the server, then saves a profile (default name `default`) and makes it active. Prefer
`--token-stdin` (reads the token from stdin) so the token never appears in a command line. The token must start with
`rn_` and have Read or Read & write permission. In a terminal, `--token-stdin` asks `Paste your API token, then press
Enter:` and reads one line without showing it; piped input is read to the end. `--token` and `--token-stdin` together
are refused (exit 2). Without `--url` (or `VELLWYN_URL`) it logs in to Vellwyn Cloud.
JSON: `{ "ok": true, "profile", "url", "workspaceId", "workspaceName", "tokenPrefix" }`.

### `vellwyn auth status [--profile <name>]`

JSON: `{ "profile", "url", "tokenPrefix", "workspace": { "id", "name", "role", "inboxFolderId", "archiveFolderId",
"counts" } }`. Exit 3 `NOT_LOGGED_IN` when nothing is configured.

### `vellwyn auth use <profile>`

Switches the active profile. JSON: `{ "ok": true, "activeProfile" }`.

### `vellwyn auth logout [--profile <name>]`

Removes a profile from the config file (the token itself stays valid on the server until the user deletes it in
Settings > API tokens). JSON: `{ "ok": true, "removed" }`.

## Agent skill

### `vellwyn skill show [--file references/commands.md]`

Prints the bundled skill (`SKILL.md`, or the named file). Needs no login. JSON: `{ "file", "content" }`.

### `vellwyn skill install [--agent claude|agents ...] [--dir <path>] [--project] [--force]`

Copies the skill into an agent's skills folder: `agents` (`~/.agents/skills/vellwyn/`, read by Codex, OpenCode and
others) and `claude` (the `skills/vellwyn` folder inside `~/.claude`). Without `--agent`: `agents`, plus `claude` when `~/.claude` exists.
`--project` uses the current folder instead of the home folder; `--dir <path>` writes to `<path>/vellwyn/` for any other
agent. Files that already match are left alone; files that differ are not touched unless `--force` (exit 2). Needs no
login. JSON: `{ "targets": [{ "path", "status", "message" }] }` with status `written`, `up-to-date`, `conflict` or
`error`.

## Workspace and search

### `vellwyn workspace`

JSON: `{ "id", "name", "role", "inboxFolderId", "archiveFolderId", "counts": { "folders", "pages", "databases", "rows" } }`.

### `vellwyn tree [--parent <id>] [--depth <n>] [--kind folder|page|database] [--rows] [--trashed]`

Lists the tree below `--parent` (the top level by default). `--depth` 0 to 20 (default 20). `--rows` also descends into
databases. JSON: `{ "nodes": [ { "id", "kind", "title", "parentId", "path": [names], "icon", "isRow", "trashed", "depth",
"updatedAt" } ] }`.

### `vellwyn search <query> [--limit <n>] [--trashed]`

Full-text search over pages and database rows. JSON: `{ "indexing", "results": [ { "pageId", "title", "path",
"snippet", "score", "trashed", "isRow", "databaseId" (rows only), "updatedAt" } ] }`.

### `vellwyn capture [--url <url>] [--text <text>] [--note <note>] [--stdin]`

Queues a link, text or note for the user's capture queue. At least one of `--url`, `--text`, `--note` or `--stdin`
(text from stdin) is needed. JSON: `{ "id", "status" }`.

## Pages

### `vellwyn page get <pageId> [--blocks] [--raw]`

JSON: `{ "id", "title", "parentId", "path", "icon", "origin" (null, or { "by": "ai", "reviewed": bool }), "trashed",
"isRow", "databaseId" and "cells" (rows only), "createdAt", "updatedAt", "markdown", "blocks": [ { "id", "type", "text"
} ] (only with `--blocks`) }`. `--raw` only changes the human-readable output. Pages only: a folder or database gives
exit 4.

### `vellwyn page create --title <t> [--parent <id>|--inbox] [--kind page|folder] [--body <md>|--file <path>|--stdin] [--as-user]`

Creates a page (default) or folder. `--inbox` uses the Inbox folder (the top level if the workspace has none). `--parent`
must be a folder or page. Folders ignore the body. Without `--as-user` the page is marked as written by AI.
JSON: `{ "id", "kind", "title", "parentId", "path" }`.

### `vellwyn page append <pageId> (--body <md> | --file <path> | --stdin)`

Adds the Markdown blocks at the end of the page. JSON: `{ "pageId", "appendedBlockIds": [ids] }`.

### `vellwyn page update <pageId> [--title <t>] [--parent <id>|root] [--body <md>|--file <path>|--stdin] [--reviewed] [--force]`

Changes only the fields you pass. **A body replaces the whole page body.** Refused (exit 2,
`CONTAINS_PROTECTED_BLOCKS`) when the page holds an embedded database, a daily tasks list or a canvas frame, unless
`--force`. `--reviewed` marks the page as reviewed by a person: only on the user's say-so. A page in the Trash can't be
edited. JSON: `{ "id", "title", "parentId", "path" }`.

### `vellwyn page trash <pageId>`

Moves a page, folder or database to the Trash (restorable in the app). JSON: `{ "ok": true, "pageId" }`.

## Databases

### `vellwyn db list`

JSON: `{ "databases": [ { "id", "title", "path", "propertyCount", "rowCount", "updatedAt" } ] }`.

### `vellwyn db get <dbId> [--limit <n>] [--offset <n>] [--view <viewId>] [--search <text>]`

JSON: `{ "id", "title", "path", "properties": [ { "id", "name", "type", "options": [ { "id", "name", "group" } ] (select,
multi-select and status only) } ], "views": [ { "id", "name", "type" } ], "totalRows", "offset", "limit", "rows": [ {
"id", "title", "icon", "cells": { "<property name>": value }, "createdAt", "updatedAt" } ] }`. `--limit` 1 to 200
(default 100). Cells hold option names, not IDs; an empty cell is left out and a checkbox is always present.

### `vellwyn db row add <dbId> --title <t> [--prop "Key=Value" ...] [--body <md>|--file <path>|--stdin]`

Repeat `--prop` for each cell. See the value table in SKILL.md. JSON: `{ "rowId", "databaseId", "title", "cells" }`. The row
is marked as written by AI.

### `vellwyn db row update <dbId> <rowId> [--title <t>] [--prop "Key=Value" ...]`

At least one of `--title` or `--prop` is needed. Only the cells you pass change; `--prop "Key="` clears one. To change
a row's body use `page update <rowId>`. JSON: `{ "rowId", "databaseId", "title", "cells" }`.

## MCP (stdio)

### `vellwyn mcp [--profile <name>]`

Runs an MCP server on stdin and stdout for an MCP-capable agent, using the same profile. It offers 11 tools:
`workspace_info`, `list_tree`, `search_notes`, `read_page`, `create_page`, `append_page`, `update_page`, `trash_page`,
`list_databases`, `query_database`, `upsert_database_row`. Vellwyn servers also expose the same tools over HTTP at
`/api/v1/mcp` with the same API token as a Bearer token.
