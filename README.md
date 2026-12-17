# ScrapeTable MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-scrapetable-scrapetable-mcp-dabcb9e6/badge.svg)](https://www.tensorblock.co/mcp/servers/github-scrapetable-scrapetable-mcp-dabcb9e6)


Hosted MCP server for [ScrapeTable](https://www.scrapetable.com): find businesses on Google Maps, pull emails and socials from their websites and look up open data on chains, movies, cars, sports and companies.

**Server URL:** `https://www.scrapetable.com/mcp` (Streamable HTTP)
**Auth:** OAuth (sign in with your ScrapeTable account) or an API key as `Authorization: Bearer <key>`.
**Pricing:** searching is free; 1 credit per result row. New accounts get 1,000 free credits.
**Docs:** https://www.scrapetable.com/docs/mcp

This repo holds the listing files only. The server is hosted; there is nothing to install.

## Connect

**Claude (claude.ai / Desktop):** Settings → Connectors → Add custom connector → `https://www.scrapetable.com/mcp`

**Claude Code:**

```bash
claude mcp add --transport http scrapetable https://www.scrapetable.com/mcp
```

**Cursor / VS Code / any client with remote MCP:**

```json
{
  "mcpServers": {
    "scrapetable": { "url": "https://www.scrapetable.com/mcp" }
  }
}
```

**Clients without OAuth:** get a key at [Dashboard → API](https://www.scrapetable.com/dashboard/api).

```json
{
  "mcpServers": {
    "scrapetable": {
      "url": "https://www.scrapetable.com/mcp",
      "headers": { "Authorization": "Bearer scr_your_key" }
    }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `find_businesses` | "Top / best <business> in <place>" in one call, ranked rows back |
| `maps_search` | Google Maps search around up to 20 places |
| `bulk_maps_search` | Google Maps search over whole states or zip codes |
| `website_contacts` | Emails and social links from up to 500 websites |
| `get_request` / `get_rows` / `list_requests` | Check a search and read its rows |
| `unlock_request` | Unlock rows of a finished search |
| `credits` | Your credit balance |
| `search` / `get_entity` | Open data: find an entity, get its sourced facts |
| `list_shelves` / `list_datasets` | Browse the open data catalog (free) |

## Example prompts

- "Find the 50 best-rated dentists in Austin, TX with their emails."
- "List every Costco in Texas with phone numbers."
- "Get emails and Instagram links for these 200 websites."
- "How many Chick-fil-A locations are there per state?"

## Links

- Website: https://www.scrapetable.com
- MCP docs: https://www.scrapetable.com/docs/mcp
- Agent docs: https://www.scrapetable.com/docs/agents
- Open data: https://www.scrapetable.com/open-data
