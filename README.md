# OneInvite MCP Server

[![mcptry](https://mcptry.com/badge/io.oneinvite/one-invite)](https://mcptry.com/servers/io.oneinvite/one-invite)
[![Glama](https://img.shields.io/badge/Glama-TDQS%205.0%2F5%20Grade%20A-2f6b4e)](https://glama.ai/mcp/connectors/io.oneinvite/one-invite)

Official hosted **Model Context Protocol (MCP 2.0)** server for [OneInvite](https://oneinvite.io) — manage weddings, birthdays, christenings, corporate events, and celebrations directly from **Claude**, **ChatGPT**, **Perplexity**, **Gemini Enterprise**, **Cursor**, **VS Code**, **Windsurf**, and **Codex**.

## Endpoint

- **Streamable HTTP URL**: `https://oneinvite.io/mcp`
- **Protocol**: `MCP 2.0 (2026-07-28)` — also negotiates `2025-11-25`, `2025-06-18`, and `2025-03-26` (`streamable-http`)
- **Authentication**: OAuth 2.1 (Dynamic Client Registration + PKCE S256 + OIDC discovery) or revocable Bearer API tokens (`oi_mcp_...`)
- **Server Card**: `https://oneinvite.io/.well-known/mcp/server.json`
- **Official Registry**: `io.oneinvite/one-invite` (`v2.1.0`)

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http one-invite https://oneinvite.io/mcp
```

### Claude.ai / ChatGPT
Add a custom remote MCP connector pointing to `https://oneinvite.io/mcp` and sign in with your OneInvite account via OAuth 2.1.

### Perplexity
Go to **Plugins → Add custom → Connector → Add MCP connector**, enter `https://oneinvite.io/mcp`, and complete OAuth sign-in.

### Gemini Enterprise
In Google Cloud Console under **Gemini Enterprise → Data stores → Create data store**, register `https://oneinvite.io/mcp` as a Streamable HTTP OAuth 2.0 MCP server.

### Cursor / Windsurf / VS Code
Add a remote HTTP MCP server pointing to `https://oneinvite.io/mcp` with OAuth 2.1 or `Authorization: Bearer oi_mcp_...`.

## Tool Surface (14 Symmetric Tools · 7 Read/Write Pairs · 100% Platform Parity)

| Domain | Read Tool | Write Tool |
| --- | --- | --- |
| Events, Collaborators & Billing | `get_event` | `manage_event` |
| Digital Invitations, Gifts, Comments & Kids' Worlds | `get_invitation` | `manage_invitation` |
| Guests & RSVPs (incl. time-slot capacity) | `get_guests` | `manage_guests` |
| Seating Plans & Venues | `get_seating` | `manage_seating` |
| Photos & AI Face Matching | `get_photos` | `manage_photos` |
| CMYK Print Suites & Studio | `get_print_suite` | `manage_print_suite` |
| Account & API Tokens | `get_account` | `manage_account` |

## Links

- Website: https://oneinvite.io
- Documentation: https://oneinvite.io/llms-full.txt
- Privacy Policy: https://oneinvite.io/privacy/
- Terms of Service: https://oneinvite.io/terms/
- Support: hello@oneinvite.io
