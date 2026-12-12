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
claude mcp add --transport http --scope user clickhound https://clickhound.dev/mcp
```

`--scope user` makes it available in every project. Without it, Claude Code installs it for the current folder only. Then run `/mcp`, choose **clickhound** and authenticate in the browser.

## Claude Desktop

Open **Settings → Connectors → Add custom connector**, name it `ClickHound` and paste the server URL. Claude opens the Google sign-in the first time you use it.

## Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.clickhound]
url = "https://clickhound.dev/mcp"
```

This is the global config, so it works in every project. Restart Codex. It prompts you to sign in on first use.

## Cursor

Add to `~/.cursor/mcp.json` so it works in every project (a project's `.cursor/mcp.json` only covers that project):

```json
{
  "mcpServers": {
    "clickhound": { "url": "https://clickhound.dev/mcp" }
  }
}
```

Open **Settings → MCP**, check that `clickhound` is enabled and click **Connect** if asked.

## VS Code

Run in your terminal to add it to your user profile, so it works in every workspace:

```bash
code --add-mcp '{"name":"clickhound","type":"http","url":"https://clickhound.dev/mcp"}'
```

Or run **MCP: Open User Configuration** and add the same server there. Start the server from the **MCP: List Servers** command and sign in when prompted.

## Windsurf

Add to `~/.codeium/windsurf/mcp_config.json` (applies to every project):

```json
{
  "mcpServers": {
    "clickhound": { "serverUrl": "https://clickhound.dev/mcp" }
  }
}
```

## Other clients

Add a remote MCP server in the client's user-level (global) config with:

- **Transport:** Streamable HTTP
- **URL:** `https://clickhound.dev/mcp`
- **Auth:** OAuth (discovered automatically from the server)

## Troubleshooting

**The sign-in page says the connection expired.** Your client waits a few minutes for you to approve access. Start the connection again and approve within a minute or two.

**My agent sees no sites.** The Google account you signed in with has no Search Console properties, or only has access through another account. Sign in again with the right account from clickhound.dev/dashboard/settings.

**`google_401` errors.** Google access was revoked or expired. Reconnect Google from clickhound.dev/dashboard/settings.

**Numbers stop 3 days ago.** That's expected: Search Console data runs about 3 days behind.

**I want to disconnect everything.** Use **Sign out all** in ClickHound settings, delete your account there, or remove ClickHound from your [Google account permissions](https://myaccount.google.com/permissions).
