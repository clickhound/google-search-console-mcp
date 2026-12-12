# Security policy

## Reporting a vulnerability

Please email **security@clickhound.dev** with a description of the issue and steps to reproduce it. Don't open a public issue for security problems.

We'll acknowledge your report within 3 business days and keep you updated until it's resolved.

## Scope

- The MCP server at `https://clickhound.dev/mcp`
- The OAuth endpoints under `https://clickhound.dev/oauth`
- The dashboard at `https://clickhound.dev/dashboard`

## How ClickHound protects your data

- Only the read-only Search Console scope (`webmasters.readonly`) is requested.
- Google refresh tokens are encrypted at rest with AES-256-GCM.
- Agents authenticate with OAuth 2.1 and PKCE, and each new agent must be approved on a consent screen.
- You can revoke every agent at once from Settings, or revoke Google access from your Google account.
