# OneInvite MCP Server

[![mcptry](https://mcptry.com/badge/io.oneinvite/one-invite)](https://mcptry.com/servers/io.oneinvite/one-invite)
[![Glama](https://img.shields.io/badge/Glama-TDQS%20Grade%20A-2f6b4e)](https://glama.ai/mcp/connectors/io.oneinvite/one-invite)

Official hosted **Model Context Protocol (MCP)** server for [OneInvite](https://oneinvite.io) — manage weddings, birthdays, christenings, corporate events, and celebrations directly from **Claude**, **ChatGPT**, **Cursor**, **VS Code**, **Windsurf**, and **Codex**.

## Endpoint

- **Streamable HTTP URL**: `https://oneinvite.io/mcp`
- **Protocol**: `MCP 2025-03-26` (`streamable-http`)
- **Authentication**: OAuth 2.1 (Dynamic Client Registration + PKCE S256) or revocable Bearer API tokens (`oi_mcp_...`)
- **Server Card**: `https://oneinvite.io/.well-known/mcp/server.json`
- **Official Registry**: `io.oneinvite/one-invite`

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http one-invite https://oneinvite.io/mcp
```

### Claude.ai / ChatGPT / Cursor
Add a remote MCP connector pointing to `https://oneinvite.io/mcp` and sign in with your OneInvite account via OAuth 2.1.

## Tool Surface (17 Symmetric Tools · 100% Platform Parity)

| Domain | Read Tool | Write Tool |
| --- | --- | --- |
| Events & Billing | `get_events` | `manage_event` |
| Digital Invitations | `get_invitation` | `manage_invitation` |
| Guests & RSVPs (incl. time-slot capacity) | `get_guests` | `manage_guests` |
| Gifts & Guestbook | — | `manage_gifts_and_comments` |
| Seating Plans & Venues | `get_seating` | `manage_seating` |
| Photos & AI Face Matching | `get_photos` | `manage_photos` |
| CMYK Print Suites & Studio | `get_print_suite` | `manage_print_suite` |
| Kids' Birthday Worlds | `get_kids_world` | `manage_kids_world` |
| Account & API Tokens | `get_account` | `manage_account` |

## Links

- Website: https://oneinvite.io
- Documentation: https://oneinvite.io/llms-full.txt
- Privacy Policy: https://oneinvite.io/privacy/
- Terms of Service: https://oneinvite.io/terms/
- Support: hello@oneinvite.io
