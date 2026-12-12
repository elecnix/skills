---
name: craft
description: Read and write Craft.do documents, pages and blocks through the Craft MCP server called with mcporter. Use when creating, reading, updating or organizing Craft documents from the command line. Requires a personal Craft MCP URL. Do not generate a craft CLI; its argument parsing breaks structured writes.
license: MIT
metadata:
  author: elecnix
  version: "2.0"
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

```bash
mcporter call "https://mcp.craft.do/links/XXXXX/mcp.<tool>" --args '{...}'
```

Named read tools:

```bash
mcporter call "https://mcp.craft.do/links/XXXXX/mcp.folders_list" --args '{}'
mcporter call "https://mcp.craft.do/links/XXXXX/mcp.documents_list" --args '{"location":"unsorted"}'
mcporter call "https://mcp.craft.do/links/XXXXX/mcp.blocks_get" --args '{"pageId":"<id>","maxDepth":-1}'
```

Write a block. `blocks` is an array of objects, and that is the shape that matters:

```bash
mcporter call "https://mcp.craft.do/links/XXXXX/mcp.blocks_add" --args '{
  "pageId": "<page-id>",
  "position": "end",
  "blocks": [{"type": "text", "markdown": "**Dated note** — what happened, and what it means."}]
}'
```

The call answers with `{"success": true, "operation": "add", "diff": {...}}`. Read the page back with `blocks_get` and confirm the text is there before reporting it as written.

## Shapes that fail

- `--blocks '[...]'` on a generated CLI — the CLI stringifies the array. This is the defect described at the top.
- `{"type":"paragraph"}` — not a Craft block type; use `text`.
- `--raw` with a generated CLI — the required-flag check runs before the raw payload is read, so it cannot be used to bypass the parser.

## Reading a document

`blocks_get` returns blocks with `markdown`, `type` and, for pages, `contentPreviewMd`. Pass `maxDepth: -1` for the whole tree, and `1` when a preview per child page is enough — a full tree on a large document returns megabytes.

## Pointers

- A Craft MCP URL is a credential: treat it like a password in transcripts and pull requests.
- `documents_list` with no filter returns every document; start from `folders_list` when the store is large.
