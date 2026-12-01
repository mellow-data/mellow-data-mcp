<p align="center">
  <img src="assets/logo.png" alt="Mellow Data logo" width="84" height="84">
</p>

<h1 align="center">Mellow Data MCP</h1>

<p align="center">
  Clean APIs for hard-to-parse public data. Six weekly-updated datasets (97,343 rows) over REST and Streamable HTTP MCP.
</p>

<p align="center">
  <a href="https://mellow-data-portal.pages.dev">Live Portal</a> &middot;
  <a href="https://mellow-edge-api.seris-omarchakib.workers.dev/openapi.json">OpenAPI 3.1</a> &middot;
  <a href="https://rapidapi.com/ealncat/api/mellow-verified-b2b-and-regulatory-data">RapidAPI</a> &middot;
  <a href="https://zylalabs.com/api-marketplace/company+data/mellow+verified+industrial+regulatory+b2b+data+api/15818">Zyla Hub (#15818)</a> &middot;
  <a href="https://api.market/store/mellow-data">API.market (mellow-data-api)</a>
</p>

---

## Datasets

All six tables are indexed with SQLite FTS5 on Cloudflare D1 and refreshed weekly. Every MCP tool is read-only.

| Dataset | Rows | MCP Tool | REST Route | What Is Inside |
| --- | ---: | --- | --- | --- |
| Corporate Brands | 31,951 | `search_brands` | `GET /v1/brands` | Shopify and WooCommerce stores with installed apps and incorporated entity details. |
| Podcast Sponsors | 4,754 | `search_podcast_sponsors` | `GET /v1/podcasts` | B2B podcast episodes with spoken ad reads and promo codes pulled from episode audio. |
| UK Company Filings | 4,991 | `search_uk_filings` | `GET /v1/uk-filings` | UK Companies House PDF financial statements with parsed balance-sheet numbers in GBP. |
| US Highway Bid Tabs | 33,603 | `search_dot_bid_tabs` | `GET /v1/dot-bids` | US state DOT highway construction bids with pay-item unit prices and winning contractors. |
| US Air Permits | 5,975 | `search_deq_air_permits` | `GET /v1/deq-permits` | US state DEQ Title V emission units and data center backup generators. |
| US Pesticide Labels | 16,069 | `search_epa_pesticide_labels` | `GET /v1/epa-labels` | US EPA pesticide label rules with approved crop sites and re-entry intervals. |

---

## Remote MCP Setup

The server runs over Streamable HTTP (`POST` JSON-RPC 2.0) at:

```text
https://mellow-edge-api.seris-omarchakib.workers.dev/mcp
```

No API key is needed to start. Unauthenticated requests run in 5-row preview mode. Pass a paid key in `X-API-Key` for up to 100 rows per request.

### Claude Desktop & Cursor

Add this entry to your `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mellow-data": {
      "type": "http",
      "url": "https://mellow-edge-api.seris-omarchakib.workers.dev/mcp"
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
      "url": "https://mellow-edge-api.seris-omarchakib.workers.dev/mcp"
    }
  }
}
```

### Passing an Optional API Key

Include `X-API-Key` in `headers` to raise the per-request row limit from 5 to 100:

```json
{
  "mcpServers": {
    "mellow-data": {
      "type": "http",
      "url": "https://mellow-edge-api.seris-omarchakib.workers.dev/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## REST Quickstart

Every dataset is also available directly over HTTPS JSON.

Check live status and row counts:

```bash
curl -s "https://mellow-edge-api.seris-omarchakib.workers.dev/v1/health"
```

Run a free 5-row preview query:

```bash
curl -s "https://mellow-edge-api.seris-omarchakib.workers.dev/v1/brands?app=klaviyo&limit=3"
```

Pass an API key for higher limits:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" \
  "https://mellow-edge-api.seris-omarchakib.workers.dev/v1/dot-bids?state=FL&q=asphalt&limit=50"
```

### Discovery Endpoints

- OpenAPI 3.1 spec: `https://mellow-edge-api.seris-omarchakib.workers.dev/openapi.json`
- MCP server card: `https://mellow-edge-api.seris-omarchakib.workers.dev/.well-known/mcp/server-card.json`
- LLM index: `https://mellow-edge-api.seris-omarchakib.workers.dev/llms.txt`

---

## Links & API Keys

- **Portal & Live Inspector:** [mellow-data-portal.pages.dev](https://mellow-data-portal.pages.dev)
- **RapidAPI:** [Mellow Data on RapidAPI](https://rapidapi.com/ealncat/api/mellow-verified-b2b-and-regulatory-data)
- **Zyla API Hub (`#15818`):** [Mellow Data on Zyla Hub](https://zylalabs.com/api-marketplace/company+data/mellow+verified+industrial+regulatory+b2b+data+api/15818)
- **API.market (`mellow-data-api`):** [Mellow Data on API.market](https://api.market/store/mellow-data)
- **Support:** `support@mellowdata.dev`

## License

MIT. See [LICENSE](LICENSE).
