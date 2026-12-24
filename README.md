# Spottable Marketplace MCP

Search Facebook Marketplace, inspect listings and photos, and run AI deal and scam checks directly inside **Claude**, **Claude Code**, **ChatGPT**, **Google Antigravity**, **Codex**, **Cursor**, **OpenCode**, and **Pi**.

- **Remote MCP Endpoint:** `https://api.spottableapp.com/v1/mcp`
- **Transport:** Streamable HTTP (`POST`) with OAuth 2.1 + PKCE + Dynamic Client Registration
- **Docs & Setup Guide:** https://spottableapp.com/mcp/
- **No Facebook Login Required:** Searches public Facebook Marketplace listings through Spottable's maintained infrastructure without asking for your Facebook password or browser cookies.
- **Strictly Read-Only:** Cannot create watches, message sellers, or buy items.

## Quick Setup

### Google Antigravity (Plugin or MCP Config)
Install this repository as an Antigravity plugin (includes `mcp_config.json` and the `spottable-marketplace` workflow skill):
```bash
agy plugin install https://github.com/dannolan/spottable-mcp
```
Or add the remote server directly to `~/.gemini/config/mcp_config.json`:
```json
{
  "mcpServers": {
    "spottable": {
      "url": "https://api.spottableapp.com/v1/mcp"
    }
  }
}
```

### Claude Code
```bash
claude mcp add --transport http --scope user spottable https://api.spottableapp.com/v1/mcp
```

### Cursor / Generic Streamable HTTP MCP Client
```json
{
  "mcpServers": {
    "spottable": {
      "url": "https://api.spottableapp.com/v1/mcp"
    }
  }
}
```

### ChatGPT / Claude Desktop
Add a custom remote MCP connector pointing to `https://api.spottableapp.com/v1/mcp` and approve the OAuth prompt in your Spottable account.

## Available Tools

| Tool | What it does | Credit usage |
|---|---|---|
| `account_status` | Check connected account, plan eligibility and shared credit balance | Free |
| `search_marketplace` | Search Facebook Marketplace listings near a location (up to 20 cards) | 1 credit |
| `get_listing` | Inspect full written details for one listing | 1 credit |
| `get_listings` | Batch-inspect 2 to 10 listings | 1 credit per unique listing |
| `get_listing_photos` | Fetch the full photo set for one listing | 1 credit |
| `analyze_listing` | Run Spottable Deep Dive (local comps, condition/photo check, scam risk flags and draft message) | 1 credit (cached hits free) |
| `submit_feedback` | Send private product feedback, bug reports or feature requests to the Spottable team | Free |

## Access & Pricing

MCP access is included with verified active **Starter** (US$4.99/month), **Pro** (US$14.99/month), and **Max** (US$28.99/month) subscriptions and verified free trials. Shared monthly AI credits (100 / 250 / 500 per month) and non-expiring top-up packs work across iPhone, Chrome and MCP.

See full pricing and documentation at [spottableapp.com/mcp](https://spottableapp.com/mcp/).
