# main thing — Cursor plugin

Cursor / Open Plugins bundle for the [main thing](https://mainthing.social) MCP ([`Main-Thing-Social/mcp`](https://github.com/Main-Thing-Social/mcp)).

Same layout as [supabase-community/cursor-plugin](https://github.com/supabase-community/cursor-plugin): plugin metadata here, hosted MCP at `https://mcp.mainthing.social/mcp`.

## Install in Cursor

1. **Settings → Plugins → Install local plugin** — choose this repo, or install from the marketplace when listed.
2. Enable **main thing** and its MCP connector.
3. In chat, call **`get_access`** once to approve the connection in your browser.

## MCP config

Root [`mcp.json`](./mcp.json) matches Supabase’s plugin repo; [`.cursor-plugin/mcp.json`](./.cursor-plugin/mcp.json) is referenced from `plugin.json` for Open Plugins.

## What is not in this repo

- MCP server code, TikTok/API logic, or backend (private).
- Registry `server.json` — lives in [`Main-Thing-Social/mcp`](https://github.com/Main-Thing-Social/mcp).

## Marketplace

List this repository at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).