# Google Ads MCP Server

[![sprites-ai/google-ads-mcp-server MCP server](https://glama.ai/mcp/servers/sprites-ai/google-ads-mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/sprites-ai/google-ads-mcp-server)

Connect Google Ads to Claude, ChatGPT, Cursor and any MCP client. Read live performance and search terms, then change budgets, keywords and campaigns, with every change approved by you first.

![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![MCP: remote](https://img.shields.io/badge/MCP-remote-6E56CF) ![Transport: streamable HTTP](https://img.shields.io/badge/transport-streamable%20HTTP-informational) ![Auth: OAuth](https://img.shields.io/badge/auth-OAuth-success) ![Hosted by Sprites](https://img.shields.io/badge/hosted%20by-Sprites-111111)

**Server URL:** `https://mcp.sprites.ai/mcp` · streamable HTTP · OAuth sign-in · 6 read tools · 14 write tools · every write approved by you

> The server is hosted by [Sprites](https://www.sprites.ai) at `https://mcp.sprites.ai/mcp`. This repository holds
> its documentation, client configs, MCP Registry metadata and a small local launcher (`bin/server.js`) for
> clients that only run local stdio servers.

## What's new

| Date | Change |
|---|---|
| 2026-12-04 | Local stdio launcher (`npx -y github:sprites-ai/google-ads-mcp-server`) and a Claude Desktop bundle (`.mcpb`) in Releases |
| 2026-11-23 | Initial public release of connector docs and configs |

## Works with

- **Claude**: claude.ai and Claude Desktop, custom connector (renders approval cards)
- **Claude Code**: `claude mcp add`
- **ChatGPT**: developer mode app (Plus, Pro, Business, Enterprise, Edu) (renders approval cards)
- **Codex**: `codex mcp add` or `config.toml`
- **Cursor**: `mcp.json`
- **Gemini CLI**: `settings.json`
- **GitHub Copilot (VS Code)**: `.vscode/mcp.json`, agent mode
- **Google Antigravity**: `mcp_config.json`
- **Windsurf**: `mcp_config.json`
- **Lovable**: Connectors, Custom MCP
- **Grok**: grok.com/connectors, Custom
- **Cline**: Remote Servers, Streamable HTTP
- **Devin**: Customize, MCPs
- **Replit Agent**: Integrations, MCP Servers

Any other client that speaks remote MCP over streamable HTTP with OAuth should work with the same URL.

## Quick start

1. **Connect Google Ads in Sprites.** Sign up at [sprites.ai](https://www.sprites.ai) and connect Google Ads once in the Sprites integrations menu. Start a trial from the Sprites site.
2. **Add the server to your client** with the URL `https://mcp.sprites.ai/mcp` (one endpoint for every client and every channel).
3. **Sign in.** Your client opens the Sprites consent screen. Sign in with the account your channels are connected to and approve.
4. **Ask.** Try: "With Sprites, how did Google Ads do last 30 days vs the 30 before?"

## Run it as a local server (stdio)

Most clients take the server URL directly (see Setup by client below). For a client that only launches
local servers, run the launcher in this repository. It needs Node.js 18 or newer, bridges stdio to
`https://mcp.sprites.ai/mcp`, and opens the Sprites sign-in in your browser the first time.

```bash
npx -y github:sprites-ai/google-ads-mcp-server
```

As a client config (Claude Desktop `claude_desktop_config.json`, Cursor `mcp.json`, Windsurf and others):

```json
{
  "mcpServers": {
    "sprites": {
      "command": "npx",
      "args": ["-y", "github:sprites-ai/google-ads-mcp-server"]
    }
  }
}
```

**Claude Desktop bundle.** Download `google-ads-mcp-server-1.1.0.mcpb` from the
[latest release](https://github.com/sprites-ai/google-ads-mcp-server/releases/latest) and double-click it to install.

## Try it on Glama

The [Glama listing](https://glama.ai/mcp/servers/sprites-ai/google-ads-mcp-server) shows every tool the server exposes and its quality score.

## Setup by client

### Gemini CLI extension

```bash
gemini extensions install https://github.com/sprites-ai/google-ads-mcp-server
```

Installs the hosted server from this repository's `gemini-extension.json`. Run `/mcp auth sprites` inside Gemini CLI to sign in.


### Claude (claude.ai and Claude Desktop)

Works on Free (one custom connector), Pro, Max, Team and Enterprise.

1. Settings, then Customize, then Connectors. On Team and Enterprise an Owner adds it once under Organization settings, Connectors.
2. Click **+**, then **Add custom connector**. Name it `Sprites` and paste `https://mcp.sprites.ai/mcp`. Leave Advanced settings empty.
3. Click **Connect**, sign in to Sprites and approve.

Claude draws the Sprites approval card in the chat, so you can edit a budget or a headline in place and approve it.

### Claude Code

```bash
claude mcp add --transport http sprites https://mcp.sprites.ai/mcp
```

Then type `/mcp` inside Claude Code to finish the browser sign-in.

### ChatGPT

Plus, Pro, Business, Enterprise and Edu, on the web app. Not available on Free.

1. Settings, Security and login: turn on **Developer mode**. On Business and Enterprise an admin has to allow it first.
2. Settings, **Plugins** (formerly Connectors), then **+** to create an app.
3. Name `Sprites`, MCP server URL `https://mcp.sprites.ai/mcp`, Authentication **OAuth**. Tick the trust box and click Create.
4. Connect the app and sign in to Sprites.

### Cursor

`~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one repo):

```json
{
  "mcpServers": {
    "sprites": {
      "url": "https://mcp.sprites.ai/mcp"
    }
  }
}
```

Cursor discovers the Sprites authorization server from the endpoint and opens a browser to sign in.

### Codex

```bash
codex mcp add sprites --url https://mcp.sprites.ai/mcp
codex mcp login sprites
```

Or by hand in `~/.codex/config.toml`:

```toml
[mcp_servers.sprites]
url = "https://mcp.sprites.ai/mcp"
auth = "oauth"
```

### VS Code and GitHub Copilot

`.vscode/mcp.json`. The top-level key is `servers`, not `mcpServers`, and a remote server needs `"type": "http"`:

```json
{
  "servers": {
    "sprites": {
      "type": "http",
      "url": "https://mcp.sprites.ai/mcp"
    }
  }
}
```

Run **Auth** above the entry, sign in, then switch Copilot Chat to **Agent** mode. Ask mode does not call MCP tools.

### Gemini CLI

`~/.gemini/settings.json`. Use `httpUrl`; a `url` entry is treated as SSE:

```json
{
  "mcpServers": {
    "sprites": {
      "httpUrl": "https://mcp.sprites.ai/mcp"
    }
  }
}
```

Restart the CLI; the first call opens the sign-in. Check with `gemini mcp list`.

### Other clients

| Client | How |
|---|---|
| Windsurf | `~/.codeium/windsurf/mcp_config.json` with `"serverUrl": "https://mcp.sprites.ai/mcp"` |
| Google Antigravity | `~/.gemini/config/mcp_config.json` with `"serverUrl": "https://mcp.sprites.ai/mcp"` (`url` and `httpUrl` are skipped) |
| Cline | Remote Servers tab, transport Streamable HTTP; in the file, `"type": "streamableHttp"` |
| Lovable | Connectors, Custom MCP, paste the URL |
| Grok | grok.com/connectors, New Connector, Custom (paid tiers) |
| Devin | Customize, MCPs, Add custom MCP, transport HTTP, authentication OAuth |
| Replit Agent | Integrations, MCP Servers, Add MCP server, Test & Save |

Copy-ready files for each are in [`configs/`](configs/).

## What it can read

- Campaigns, ad groups, ads, keywords and their status
- Spend, impressions, clicks, conversions, CPA, ROAS and impression share
- Search, Performance Max and Shopping results
- Search terms, assets and asset performance labels
- Change history, so a drop can be traced to an edit

## What it can change (with your approval)

- Create campaigns, ad groups, responsive search ads and keywords
- Budgets, bids, statuses, negative keywords and targeting
- New campaigns are created paused unless you say otherwise

Every change arrives as an approval with the before and after. In Claude and ChatGPT it is a card you can edit
in place. In clients without cards, Sprites returns the change written out with a gate id, and applies it only
after you confirm (`approve_change`). Nothing is applied by the model on its own.

## Permissions

- **OAuth.** You sign in with Google once, inside Sprites. Sprites requests the Google Ads API scope `https://www.googleapis.com/auth/adwords` and `https://www.googleapis.com/auth/content` (Merchant Center, for Shopping), plus `openid email profile`.
- **API access.** Not needed on your side. Google sunset developer tokens on September 9, 2026, and API access now belongs to a Google Cloud project with an approved access level (Explorer, Basic or Standard). Sprites uses its own approved project, so you do not create a Cloud project, apply for an access level, or set up an OAuth client.
- **Account access.** Sprites acts with the access your Google login has on the account. A user with read-only access in Google Ads can be reported on but not changed.
- **Your AI client never holds a Google credential.** It holds a Sprites OAuth token, bound to `https://mcp.sprites.ai/mcp`, which you can revoke from the client or from Sprites at any time.

## Tools

The server exposes 20 tools to the model: 6 read tools and 14 write tools. Write tools that touch an ad account or a site only propose; nothing reaches either until you approve it. The tools that do the Google Ads work:

| Tool | What it does on Google Ads |
|---|---|
| `analyze` | Spend, conversions, CPA and ROAS for any period, with the comparison. |
| `research` | The search terms you actually paid for, competitors, and keyword volume. |
| `optimize` | Wasted spend, budget reallocation, quality-score drags. Queues fixes as approval cards. |
| `launch` | A full Search or Performance Max build: campaign, ad groups, ads and keywords as approval cards. |
| `change` | One named edit: a budget, a status, a keyword, a negative. |
| `create_creative` | Responsive search ad headlines and descriptions, returned as an editable preview. |
| `schedule_task` | A recurring audit or Monday brief that runs inside Sprites without the chat open. |

Google Ads requests use `channel: google_ads`. Name another channel, or `all`, to compare.

Every task tool takes the same input: `goal` (the request written to stand on its own: Sprites sees only this
string, not the chat), `title` (a short label), `channel`, and `today` (the user's local date, so "last 30 days"
resolves correctly). Long tasks return a run id; `task_status` collects the result and `cancel_task` stops it.

<details>
<summary>Full tool list (20 tools, plus <code>approve_change</code> on clients without cards)</summary>

| Tool | Type | What it does |
|---|---|---|
| `analyze` | read | Performance, reports, spend, revenue and Shopify sales questions, period comparisons, diagnosing a drop. Reads only. |
| `research` | read | Competitors and their ads, keyword research (paid or SEO), market and audience research, AI visibility. |
| `optimize` | write | Audits, wasted spend, scaling winners, moving budget. Reads, reports, and queues the recommended changes as approval cards. |
| `create_creative` | write | Ad copy, headlines and descriptions, and written concepts for image or video ads. Writes creative; does not generate images, video or audio. |
| `launch` | write | New campaigns, ad sets or ad groups, audiences, retargeting, duplicating a campaign, A/B tests, proposed as approval cards. |
| `change` | write | One named edit: budget, pause or enable, keywords or negatives, targeting, rename. Opens one approval card. |
| `schedule_task` | write | Recurring work that runs inside Sprites: weekly briefs, monitors, alerts, recurring content. |
| `write_seo_blog_post` | write | A researched blog post for your site, drafted in your CMS and published once approved. |
| `create_seo_page` | write | Create or edit a landing or service page, meta titles and descriptions, schema; a diff card before publishing. |
| `create_aeo_content` | write | Content meant to be cited by ChatGPT, Perplexity, Gemini or AI Overviews: answer, FAQ and comparison pages, llms.txt. |
| `run_task` | write | Anything else: setup, capability questions, cross-channel and multi-step jobs. |
| `linkedin_ads_report` | read | LinkedIn Ads performance: spend, leads, CPL, CTR, reach, period comparisons. |
| `linkedin_forecast` | read | LinkedIn's own forecast for up to 5 audiences: members, cost per lead, CPC and CTR over 30 days. Creates nothing. |
| `linkedin_ads_campaign` | write | Create a LinkedIn campaign: Sponsored Content, lead gen forms, message ads, retargeting. |
| `linkedin_abm_campaign` | write | LinkedIn account-based marketing: target account lists, company matched audiences. |
| `linkedin_ads` | write | Any other LinkedIn Ads task, routed by intent (audit, budget, pause, targeting, creative). |
| `account_status` | read | Which channels are connected in Sprites and how many credits are left. |
| `choose_business` | write | Select which Sprites business the tools work on, by name, or list your businesses. |
| `task_status` | read | Status and result of a Sprites task by its run id. |
| `cancel_task` | write | Stop a running task. |
| `approve_change` | write | Only on clients that do not render the approval card (Codex, Cursor, Claude Code and others): apply or decline a pending change by its gate id, after you confirm it. |

</details>

## Example prompts

1. With Sprites, how did Google Ads do last 30 days vs the 30 before?
2. Use Sprites to find search terms that spent over $50 with no conversion last month.
3. Ask Sprites to build a Search campaign for our pricing page at $80/day.
4. Have Sprites raise the Brand Exact budget to $65/day and tell me why first.
5. With Sprites, which campaigns are losing impression share to budget rather than rank?
6. Use Sprites to audit our Performance Max campaign and list what to fix.
7. Ask Sprites to add "free" and "jobs" as phrase-match negatives to the Generic ad group.
8. With Sprites, write 15 new headlines for the Pricing ad group based on the ads that convert.
9. Have Sprites pause every keyword that spent over $100 last month with zero conversions.
10. Use Sprites to send me a Google Ads waste check every Monday at 8am.

More in [`examples/prompts.md`](examples/prompts.md). Saying "with Sprites" or "use Sprites" helps clients that
rank their own built-in tools first (Cursor, Grok).

## Official server vs this one

**Google Ads MCP server (googleads/google-ads-mcp).** Google publishes its own Google Ads MCP server as open source. It answers reporting questions with GAQL, and it can now create assets, upload video and manage labels. It still cannot change campaigns, ads, budgets or bids. Google does not host it: you run it locally or on your own Cloud Run, with your own Google Cloud project, approved API access level and OAuth client.

| | Official / self-hosted | Sprites (this server) |
|---|---|---|
| Where it runs | Your machine, or your own Cloud Run | Hosted: paste `https://mcp.sprites.ai/mcp` and sign in |
| Credentials | Your own Google Cloud project, API access level and OAuth client | None to manage; you sign in to Google once inside Sprites |
| Tools | GAQL reporting, plus assets, video upload and labels | Task tools: analyze, optimize, launch, change and more |
| Campaign-level writes | None: campaigns, ads, budgets and bids stay read-only | Budgets, bids, keywords, ads and campaigns, each an approval card |
| Channels | Google Ads | Google Ads plus Meta, LinkedIn, TikTok, Reddit, Microsoft, GA4, SEO and Shopify |

If you want exact answers to reporting questions and are happy to run a Python package with your own credentials, Google's server is good and free. Use Sprites when the answer should turn into a change, without hosting anything, or when Google Ads is one channel of several.

## FAQ

**Is this a server I have to host?**
No. It is a hosted remote MCP server. Paste `https://mcp.sprites.ai/mcp` into your client and sign in.

**Is this a Google Ads MCP server I have to host?**
No. It is a hosted remote MCP server. You paste one HTTPS URL into your client and sign in. There is nothing to install and no API credential on your machine.

**Do I need a Google Cloud project or API access of my own?**
No. Developer tokens were sunset on September 9, 2026; API access now sits on a Google Cloud project. Google's own server and community servers need yours. Sprites uses its own approved project.

**Can the agent spend money without asking?**
No. Every write is an approval you see before it applies. In Claude and ChatGPT it is a card you can edit. In clients without cards (Codex, Cursor, Claude Code and others) Sprites returns the change and a gate id, and applies it only after you confirm.

**Does it use the official Google Ads API?**
Yes, through an official Google Partner integration with OAuth. No scraping and no headless browser.

**Which Google Ads account does it use?**
The one connected in the Sprites business you are working on. Use `choose_business` ("switch to Acme") to change business.

**Does it cover other channels?**
Yes. The same URL reaches Google Ads, Meta Ads, LinkedIn Ads, TikTok Ads, Reddit Ads, Microsoft Advertising,
Apple Ads, GA4, Search Console, Shopify, SEO and AI visibility, and Google Business Profile, for whatever is
connected in Sprites. See [ads-mcp-servers](https://github.com/sprites-ai/ads-mcp-servers).

**How much does it cost?**
The connector is included in every Sprites plan, and every plan starts with a short trial. See sprites.ai for current plans. Google Ads charges its own media
cost as usual.

**The client says it has no tools, or every call is unauthorized.**
Remove the server, re-add it with exactly `https://mcp.sprites.ai/mcp`, and sign in again. Grants are bound to that one URL.

**How do I revoke access?**
Disconnect the connector in your client, or remove the connection in Sprites. The next tool call fails closed.

## Maintained by Sprites

This server is built and run by [Sprites](https://www.sprites.ai), an AI marketing agent for paid ads, SEO and AI visibility.

- Product page: [sprites.ai/mcp/google-ads](https://www.sprites.ai/mcp/google-ads)
- Setup guide: [sprites.ai/google-ads-mcp](https://www.sprites.ai/google-ads-mcp)
- All Sprites MCP servers: [github.com/sprites-ai](https://github.com/sprites-ai)
- Issues with these docs or configs: open an issue here. Security reports: see [SECURITY.md](SECURITY.md).

Licensed under the [MIT License](LICENSE). The license covers the documentation and configuration files in this repository.
