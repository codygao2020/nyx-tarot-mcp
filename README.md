# NYX Tarot MCP Server

Public documentation and registry manifest for the **NYX Tarot** remote Model Context Protocol (MCP) server.

- **Website**: https://www.nyxtarot.com
- **Remote MCP Endpoint**: `https://www.nyxtarot.com/mcp`
- **Transport**: Stateless Streamable HTTP (`v0.1.5`)
- **Authentication**: None required (free, anonymous, read-only)
- **Privacy / Terms / Support**: [Privacy](https://www.nyxtarot.com/privacy) · [Terms](https://www.nyxtarot.com/terms) · [Support](https://www.nyxtarot.com/support)

## What It Does

Connect any MCP-compatible AI assistant or client directly to **NYX Tarot** to perform crypto-random tarot spreads from a complete 78-card deck and retrieve full upright/reversed meanings with original high-resolution artwork.

### Available Tools

| Tool | Description | Key Inputs |
|---|---|---|
| `draw_tarot_cards` | Draws a crypto-random tarot spread (`one_card`, `three_card`, or `yes_no`) with upright/reversed orientation and position context. | `spread` (`one_card` \| `three_card` \| `yes_no`), `topic` (`general` \| `love` \| `career` \| `finance` \| `health`) |
| `get_card_meaning` | Returns traditional upright and reversed meanings, keywords, and card metadata for any of the 78 Major and Minor Arcana cards. | `card` (name or slug, e.g. `The Lovers` or `the-lovers`) |

### MCP App UI Resource

- `ui://nyx-tarot/spread-v1.html` (`text/html;profile=mcp-app`) — interactive card spread widget displaying drawn cards and orientations.

## Quick Connect

Point any MCP client that supports Streamable HTTP to:

```json
{
  "mcpServers": {
    "nyx-tarot": {
      "type": "streamable-http",
      "url": "https://www.nyxtarot.com/mcp"
    }
  }
}
```

## Full Web Experience

For the interactive 3D card table, unlimited conversational follow-ups, cross-session reading memory (across recent readings), voice narration, and the complete 78-card visual reference library, visit [https://www.nyxtarot.com](https://www.nyxtarot.com).

## Privacy & Disclaimer

- The `/mcp` endpoint is stateless and anonymous: no login, no API key, and no user question storage.
- Tarot readings are intended for personal reflection and entertainment, not medical, legal, or financial advice.
