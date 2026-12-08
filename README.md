# main thing — Cursor plugin

Cursor / Open Plugins bundle for the [main thing](https://mainthing.social) MCP ([`Main-Thing-Social/mcp`](https://github.com/Main-Thing-Social/mcp)).

Same layout as [supabase-community/cursor-plugin](https://github.com/supabase-community/cursor-plugin): plugin metadata here, hosted MCP at `https://mainthing-backend.onrender.com/mcp`.

## Install in Cursor

1. **Settings → Plugins → Install local plugin** — clone this repo or pick `~/Desktop/cursor-plugin`.
2. Enable **main thing** and its MCP connector.
3. In chat, call **`get_access`** once to approve the connection in your browser.

**Not live yet:** the plugin points at `https://mainthing-backend.onrender.com/mcp` (no extra domain). Until that route is deployed, MCP will error — use local **stdio** from private `mainthing-mcp` + `~/.cursor/mcp.json`.

## MCP config

Root [`mcp.json`](./mcp.json) matches Supabase’s plugin repo; [`.cursor-plugin/mcp.json`](./.cursor-plugin/mcp.json) is referenced from `plugin.json` for Open Plugins.

## What is not in this repo

- MCP server code, TikTok/API logic, or backend (private).
- Registry `server.json` — lives in [`Main-Thing-Social/mcp`](https://github.com/Main-Thing-Social/mcp).

## Marketplace

List this repository at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).