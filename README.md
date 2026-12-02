<p align="center">
  <img src="assets/logo.png" alt="Mellow Data logo" width="84" height="84">
</p>

<h1 align="center">Mellow Data MCP</h1>

<p align="center">
  Structured APIs for hard-to-parse public records. Six weekly-updated datasets (88,476 live rows) over REST and Streamable HTTP MCP.
</p>

<p align="center">
  <a href="https://mellowdata.net">mellowdata.net</a> &middot;
  <a href="https://api.mellowdata.net/openapi.json">OpenAPI 3.1</a> &middot;
  <a href="https://api.market/store/mellow-data">API.market</a> &middot;
  <a href="https://rapidapi.com/ealncat/api/mellow-verified-b2b-and-regulatory-data">RapidAPI</a> &middot;
  <a href="https://zylalabs.com/api-marketplace/company+data/mellow+verified+industrial+regulatory+b2b+data+api/15818">Zyla Hub (#15818)</a>
</p>

---

## Datasets

All six tables are indexed with SQLite FTS5 on Cloudflare D1 and refreshed weekly. Every MCP tool is read-only. Query `GET https://api.mellowdata.net/v1/health` at any time for exact live row counts.

| Dataset | Live Rows | MCP Tool | REST Route | Coverage |
| --- | ---: | --- | --- | --- |
| US Highway Bid Tabs | 34,396 | `search_dot_bid_tabs` | `GET /v1/dot-bids` | US state DOT highway construction bids with pay-item unit prices and winning contractors. |
| Corporate Ecommerce Brands | 30,330 | `search_brands` | `GET /v1/brands` | Shopify and WooCommerce stores with installed apps and corporate entity details. |
| UK Company Filings | 4,991 | `search_uk_filings` | `GET /v1/uk-filings` | Private UK Companies House PDF financial statements with parsed balance-sheet figures in GBP. |
| B2B Podcast Sponsors | 4,754 | `search_podcast_sponsors` | `GET /v1/podcasts` | B2B podcast sponsor mentions, promo codes, and domains (`4,200` show-notes + `554` Whisper audio transcripts). |
| US EPA Pesticide Labels | 9,244 | `search_epa_pesticide_labels` | `GET /v1/epa-labels` | US EPA PPLS pesticide label rules with approved crop sites plus signal words and re-entry intervals. |
| US State DEQ Air Permits | 4,761 | `search_deq_air_permits` | `GET /v1/deq-permits` | US state DEQ Title V emission units with pollutant limits and data center backup generators. |

---

## Remote MCP Setup

The server runs over Streamable HTTP (`POST` JSON-RPC 2.0) at:

```text
https://api.mellowdata.net/mcp
```

MCP discovery (`initialize`, `notifications/initialized`, `tools/list`) is public. Calling any data tool (`tools/call`) requires an API key passed in `X-API-Key` or `Authorization: Bearer <key>`.

### Claude Desktop & Cursor

Add this entry to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mellow-data": {
      "type": "http",
      "url": "https://api.mellowdata.net/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

### VS Code

Add this entry to `.vscode/mcp.json`:

```json
{
  "servers": {
    "mellow-data": {
      "type": "http",
      "url": "https://api.mellowdata.net/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## REST Quickstart

Check live status and exact per-table counts (public, no key required):

```bash
curl -s "https://api.mellowdata.net/v1/health"
```

Query US state DOT highway bid tabs:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" \
  "https://api.mellowdata.net/v1/dot-bids?state=FL&q=asphalt&limit=50"
```

Query Shopify and WooCommerce stores by installed app:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" \
  "https://api.mellowdata.net/v1/brands?app=klaviyo&limit=25"
```

### Discovery Endpoints

- OpenAPI 3.1 spec: `https://api.mellowdata.net/openapi.json`
- MCP server card: `https://api.mellowdata.net/.well-known/mcp/server-card.json`
- LLM index: `https://api.mellowdata.net/llms.txt`

---

## Links & Related Mellow Data Servers

- Website & Docs: [mellowdata.net](https://mellowdata.net)
- Multi-ATS Tech Jobs API & MCP: [mellowdata.net/ats-jobs](https://mellowdata.net/ats-jobs) (`https://jobs.mellowdata.net/mcp`)
- Visual IP Watch MCP: [mellow-data/mellow-ip-watch-mcp](https://github.com/mellow-data/mellow-ip-watch-mcp) (`https://ip.mellowdata.net/mcp`)
- Expiring Domain Spam MCP: [mellow-data/mellow-domain-spam-mcp](https://github.com/mellow-data/mellow-domain-spam-mcp) (`https://domains.mellowdata.net/mcp`)
- Arabic Official Gazette MCP: [mellow-data/mellow-arabic-gazette-mcp](https://github.com/mellow-data/mellow-arabic-gazette-mcp) (`https://gazette.mellowdata.net/mcp`)
- Marketplaces: [API.market](https://api.market/store/mellow-data) | [RapidAPI](https://rapidapi.com/ealncat/api/mellow-verified-b2b-and-regulatory-data) | [Zyla API Hub (#15818)](https://zylalabs.com/api-marketplace/company+data/mellow+verified+industrial+regulatory+b2b+data+api/15818) | [Apify Store](https://apify.com/mellowbot)
- Support: `hello@mellowdata.net`

## License

MIT. See [LICENSE](LICENSE).
