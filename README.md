<p align="center">
  <a href="https://clickhound.dev/google-search-console-mcp">
    <img src="assets/banner.png" alt="ClickHound: Google Search Console MCP server" width="100%">
  </a>
</p>

<h1 align="center">Google Search Console MCP Server</h1>

<p align="center">
  Connect <b>Claude Code</b>, <b>Codex</b>, <b>Cursor</b> and any MCP client to Google Search Console.<br>
  Ask why traffic dropped, which keywords are close to page one, and what to fix next.
</p>

<p align="center">
  <a href="https://clickhound.dev/google-search-console-mcp">Website</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="docs/tools.md">Tools</a> ·
  <a href="docs/setup.md">Setup guides</a> ·
  <a href="https://clickhound.dev/privacy">Privacy</a>
</p>

<p align="center">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-Streamable_HTTP-7dda38?style=flat-square">
  <img alt="Scope" src="https://img.shields.io/badge/Search_Console-read--only-151618?style=flat-square">
  <img alt="Clients" src="https://img.shields.io/badge/works_with-Claude_Code_%7C_Codex_%7C_Cursor_%7C_VS_Code-151618?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/docs-MIT-151618?style=flat-square">
  <a href="https://glama.ai/mcp/connectors/dev.clickhound/clickhound"><img alt="ClickHound MCP connector on Glama" src="https://glama.ai/mcp/connectors/dev.clickhound/clickhound/badges/score.svg" height="20"></a>
</p>

---

**ClickHound** is a hosted [Model Context Protocol](https://modelcontextprotocol.io) server for Google Search Console. Add one URL to your agent, sign in with Google, and your agent can read clicks, impressions, CTR, average position and index status for every Search Console property you can access.

- **No Google Cloud setup.** No project, OAuth client, service account or API key. You sign in with Google once.
- **Read-only.** ClickHound only requests the `webmasters.readonly` scope. It can't change Search Console or your site.
- **Built for analysis.** Tools that answer real questions: top movers with likely causes, keywords in striking distance, decaying pages.
- **Works everywhere.** Any client that supports remote HTTP MCP servers.

```text
> Why did my traffic drop last week?

⏺ clickhound · compare_periods(last 7d vs previous 7d)
  ⎿ clicks 4,210 → 3,452 (−18%)
⏺ clickhound · top_movers(dimension: page)
  ⎿ /blog/nextjs-caching −612 clicks, position 3.1 → 7.8

⏺ Clicks fell 18%, and one page explains almost all of it. /blog/nextjs-caching
  slipped from position 3.1 to 7.8 after two newer posts started ranking for
  “next.js cache”. Refresh it for Next 16 and add a Cache Components section.
```

## Quick start

**Server URL**

```text
https://clickhound.dev/mcp
```

The first time your agent connects, a browser window opens so you can sign in with Google and approve read-only access.

Using Claude? Follow the step-by-step [setup guide for Claude](https://clickhound.dev/blog/how-to-connect-google-search-console-to-claude) (web, Desktop and Claude Code).

### Claude Code

```bash
claude mcp add --transport http --scope user clickhound https://clickhound.dev/mcp
```

`--scope user` makes it available in every project. Then run `/mcp` in Claude Code, pick **clickhound** and authenticate.

### Codex

Add to `~/.codex/config.toml` (all projects):

```toml
[mcp_servers.clickhound]
url = "https://clickhound.dev/mcp"
```

### Cursor

Add to `~/.cursor/mcp.json` (all projects):

```json
{
  "mcpServers": {
    "clickhound": { "url": "https://clickhound.dev/mcp" }
  }
}
```

### VS Code

Run in your terminal to add it to your user profile (all workspaces):

```bash
code --add-mcp '{"name":"clickhound","type":"http","url":"https://clickhound.dev/mcp"}'
```

### Claude Desktop and others

Add a custom connector or remote MCP server with the URL `https://clickhound.dev/mcp`. More clients and troubleshooting: [docs/setup.md](docs/setup.md).

### Or let your agent do it

Paste this into any agent and it will add the server itself:

```text
Install the ClickHound MCP server so you can read my Google Search Console data.
Install it at the user (global) level so it works in every project, not only this folder.
Server URL: https://clickhound.dev/mcp (remote HTTP, sign-in with Google happens in the browser).
Add it the way your client supports, then call list_sites and show me which sites you can see.
```

## Tools

| Tool | What it does |
| --- | --- |
| `list_sites` | Every Search Console property you can access |
| `performance` | Clicks, impressions, CTR and position for any range, grouped and filtered by query, page, device, country or date |
| `compare_periods` | Two periods side by side: last N days vs the period before, year over year, or any two custom ranges |
| `top_movers` | Biggest gaining and losing queries or pages, with share of the change and a likely cause |
| `striking_distance` | Query and page pairs ranking 8–20 with real impressions, the easiest wins for page one |
| `decaying_pages` | Pages that lost 15% or more of clicks over the last 90 days |
| `inspect_url` | Google's index status for a URL: coverage, last crawl and canonical |

Every tool is marked read-only. Full parameters: [docs/tools.md](docs/tools.md).

## What you can ask

- “Why did clicks drop last week?”
- “Which keywords are close to page one?”
- “Which posts should I refresh?”
- “How did the redesign do compared with last month?”
- “Is /pricing indexed? If not, why?”
- “Compare March with the last 30 days by page.”

More: [examples/prompts.md](examples/prompts.md).

## How it works

1. Your agent connects to `https://clickhound.dev/mcp` over Streamable HTTP.
2. ClickHound uses OAuth 2.1 with PKCE, so your agent gets its own token, and you approve each new agent on a consent screen.
3. You sign in with Google and grant the read-only Search Console scope.
4. When the agent calls a tool, ClickHound queries the Search Console API and returns compact JSON the agent can reason about.

Search Console data runs about **3 days behind**. ClickHound tells your agent the latest available day and moves later end dates back automatically.

## Hosted vs self-hosted

Open-source Search Console MCP servers run on your machine. They're a good fit if you want full control and are happy to set up Google Cloud yourself.

| | ClickHound | Self-hosted |
| --- | --- | --- |
| Setup | One URL, then sign in with Google | Google Cloud project, OAuth client or service account, local install |
| Runs | Hosted, on every machine you sign in from | On each machine, per agent |
| Updates | Automatic | You pull and rebuild |
| Access | Read-only Search Console scope | Whatever scopes you grant |
| Data | Handled by ClickHound, see the [privacy policy](https://clickhound.dev/privacy) | Stays on your machine |

## Security and privacy

- Only the `webmasters.readonly` scope is requested.
- Google refresh tokens are encrypted at rest.
- Agent tokens can be revoked at any time from **Settings → Sign out all**, or by removing ClickHound from your [Google account permissions](https://myaccount.google.com/permissions).
- ClickHound logs each tool call: the tool, the exact arguments the agent passed (site, dates, filters), a short reason and the time. It doesn't log your prompts or the answers.

Details: [privacy policy](https://clickhound.dev/privacy) · Report a vulnerability: [SECURITY.md](SECURITY.md)

## FAQ

<details>
<summary><b>What is a Google Search Console MCP server?</b></summary>

A server that exposes Search Console data as tools an AI agent can call through the Model Context Protocol, so the agent can answer questions about clicks, rankings and indexing directly.
</details>

<details>
<summary><b>Do I need a Google Cloud project or API key?</b></summary>

No. You sign in with your Google account and approve read-only access. ClickHound handles the API.
</details>

<details>
<summary><b>Which properties are supported?</b></summary>

Every property your Google account can access, both domain properties (`sc-domain:example.com`) and URL-prefix properties.
</details>

<details>
<summary><b>Are there limits?</b></summary>

Each account can make up to 60 tool calls per minute. Google's own Search Console API quotas also apply.
</details>

<details>
<summary><b>Is this an official Google product?</b></summary>

No. ClickHound is an independent product that uses the public Search Console API. It isn't affiliated with or endorsed by Google.
</details>

## Support

- Bugs and feature requests: [open an issue](../../issues/new/choose)
- Email: hello@clickhound.dev
- Website: [clickhound.dev](https://clickhound.dev/google-search-console-mcp)

## License

The documentation and examples in this repository are released under the [MIT License](LICENSE).

<sub>Google and Google Search Console are trademarks of Google LLC. ClickHound is not affiliated with Google.</sub>
