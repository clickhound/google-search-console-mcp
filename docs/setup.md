# Setup guides

ClickHound is a remote MCP server using Streamable HTTP and OAuth. Any client that supports remote HTTP servers with OAuth can connect.

```text
https://clickhound.dev/mcp
```

- [Claude Code](#claude-code)
- [Claude Desktop](#claude-desktop)
- [Codex](#codex)
- [Cursor](#cursor)
- [VS Code](#vs-code)
- [Windsurf](#windsurf)
- [Other clients](#other-clients)
- [Troubleshooting](#troubleshooting)

## Claude Code

```bash
claude mcp add --transport http clickhound https://clickhound.dev/mcp
```

Add `--scope user` to make it available in every project. Then run `/mcp`, choose **clickhound** and authenticate in the browser.

## Claude Desktop

Open **Settings → Connectors → Add custom connector**, name it `ClickHound` and paste the server URL. Claude opens the Google sign-in the first time you use it.

## Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.clickhound]
url = "https://clickhound.dev/mcp"
```

Restart Codex. It prompts you to sign in on first use.

## Cursor

Add to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "clickhound": { "url": "https://clickhound.dev/mcp" }
  }
}
```

Open **Settings → MCP**, check that `clickhound` is enabled and click **Connect** if asked.

## VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "clickhound": { "type": "http", "url": "https://clickhound.dev/mcp" }
  }
}
```

Start the server from the **MCP: List Servers** command and sign in when prompted.

## Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "clickhound": { "serverUrl": "https://clickhound.dev/mcp" }
  }
}
```

## Other clients

Add a remote MCP server with:

- **Transport:** Streamable HTTP
- **URL:** `https://clickhound.dev/mcp`
- **Auth:** OAuth (discovered automatically from the server)

## Troubleshooting

**The sign-in page says the connection expired.** Your client waits a few minutes for you to approve access. Start the connection again and approve within a minute or two.

**My agent sees no sites.** The Google account you signed in with has no Search Console properties, or only has access through another account. Sign in again with the right account from clickhound.dev/dashboard/settings.

**`google_401` errors.** Google access was revoked or expired. Reconnect Google from clickhound.dev/dashboard/settings.

**Numbers stop 3 days ago.** That's expected: Search Console data runs about 3 days behind.

**I want to disconnect everything.** Use **Sign out all** in ClickHound settings, delete your account there, or remove ClickHound from your [Google account permissions](https://myaccount.google.com/permissions).
