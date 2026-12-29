---
name: craft
description: Read and write Craft.do documents, pages and blocks through the Craft MCP server called with mcporter. Use when creating, reading, updating or organizing Craft documents from the command line. Requires a personal Craft MCP URL. The server exposes four tools (craft_read, craft_write, craft_write_and_show, blocks_revert), each taking one command string; do not generate a craft CLI and do not call per-operation tool names.
license: MIT
metadata:
  author: elecnix
  version: "3.0"
  mcporter: "https://github.com/steipete/mcporter"
---


Read and write Craft.do documents through the Craft MCP server, called directly with `mcporter`.

> **Do not generate a `craft` CLI.** An earlier version of this skill told agents to build one with `npx mcporter generate-cli --name craft`. That wrapper passes every structured argument as a string, so `blocks_add` fails with `expected: object, received string` on every payload shape — array, single object, `paragraph`, the `text:` shorthand, and `--raw`. Writing a block is impossible through it. Call the server instead.

## Step 1: Get the Craft MCP URL

Ask the user for their Craft MCP URL:

1. Open Craft and navigate to **Settings → Documents → MCP**, or visit https://www.craft.do/settings/documents/mcp
2. Copy the URL, which looks like `https://mcp.craft.do/links/XXXXX/mcp`

> **Note:** Each person has a personal MCP URL. It contains a token. Never commit it, never paste it into a pull request, a ticket or a comment.

## Step 2: Call a tool

`mcporter` accepts a full HTTP URL as the selector and registers it ad hoc, so nothing needs configuring first:

Craft now serves **four tools, each taking a single `command` string** — not one tool per
operation. Calling an operation name such as `blocks_add` answers `Tool blocks_add not found`; the
tool set is the API.

| Tool | What it does |
| --- | --- |
| `craft_read` | read pages, blocks, search, folders, collections, links |
| `craft_write` | write: add or update blocks, pages, daily notes, tables |
| `craft_write_and_show` | write, then return the result in one round trip |
| `blocks_revert` | undo a write |

List the tools and their documentation before assuming a shape:

```bash
mcporter list "https://mcp.craft.do/links/XXXXX/mcp"
mcporter list "https://mcp.craft.do/links/XXXXX/mcp" --json | jq -r '.tools[].name'
```

Read a page:

```bash
mcporter call "https://mcp.craft.do/links/XXXXX/mcp.craft_read" \
  --args '{"command":"blocks get <page-id> --depth 1"}'
```

Append a line to a page. The command grammar is the CLI's, one string per call:

```bash
mcporter call "https://mcp.craft.do/links/XXXXX/mcp.craft_write" \
  --args '{"command":"blocks add --id <page-id> --markdown \"**2026-12-21** — what happened, and what it means.\""}'
```

It answers `Added 1 block.` with the new block id. Read the page back with `craft_read` before
reporting the write as done.

Useful commands inside `command`: `blocks add --id <pageId> --markdown <text>`,
`blocks add --siblingId <blockId> --markdown <text> --position after`, `blocks get <id> --depth -1`,
`documents search "Title" --limit 5`, and `blocks learn table` for tables.

## Shapes that fail

- `"<url>.blocks_add"` — the per-operation tools are gone; the server answers `Tool blocks_add not found`. Use `craft_write` with a command string.
- Passing `blocks`, `pageId` or `position` as JSON arguments to `craft_write` — it takes one `command` string, and the rest is the command grammar.
- `{"type":"paragraph"}` in a markdown command — not a Craft block type; use `text`.
- `--raw` with a generated CLI — the required-flag check runs before the raw payload is read, so it cannot bypass the parser.

## Reading a document

`blocks get` returns blocks with `markdown`, `type` and, for pages, `contentPreviewMd`. Pass `--depth -1` for the whole tree, and `--depth 1` when a preview per child page is enough — a full tree on a large document returns megabytes.

## Pointers

- A Craft MCP URL is a credential: treat it like a password in transcripts and pull requests.
- `craft_read` with `documents search "Title" --limit 5` finds a page; `folders list --filter <regex>` narrows a large store. There is no `documents_list` tool.
