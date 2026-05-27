# Installation for AI assistants (Cline, Claude, etc.)

This is a **remote SSE MCP server**. There is nothing to build, install, or
launch — just point your MCP client at the URL.

## For Cline (VS Code)

1. Open Cline's MCP settings.
2. Add a new server:
   - **Name:** `supertours`
   - **Transport:** SSE
   - **URL:** `https://mcp.supertours.ru/sse`
3. Save and reload. Cline will probe the server, discover 7 tools, and start
   using them when the user asks about tours or excursions.

## For Claude Desktop (via mcp-remote proxy)

Add to `~/.claude/claude_desktop_config.json` (macOS / Linux) or
`%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "supertours-tours": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.supertours.ru/sse"]
    }
  }
}
```

Restart Claude Desktop after editing.

## What this server does

Lets the assistant search and inspect tours and excursions on
[supertours.ru](https://supertours.ru) — Russian and international destinations,
by city, price, duration, rating, etc. Anonymous read-only — no API key, no
OAuth, no rate-limit headaches for typical usage (60 search calls / minute / IP).

Full tool reference: <https://mcp.supertours.ru/tools>.
