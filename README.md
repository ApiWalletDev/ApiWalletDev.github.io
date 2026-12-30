# APIWallet

<img src="apiwallet-logo.png" alt="APIWallet logo" width="80" height="80">

**[APIWallet](https://apiwallet.dev)** is one API key and prepaid wallet for 14+ developer APIs, plus an MCP gateway.

Live site: [https://apiwalletdev.github.io/](https://apiwalletdev.github.io/)

## Tools

| Tool | Provider | What it does |
| --- | --- | --- |
| `brave_search` | Brave Search API | Independent web, news, image, and video search |
| `dataforseo_serp` | DataForSEO | Live Google SERP, Maps, News, keyword volume, Labs, and OnPage |
| `exa_search` | Exa AI Search | Neural search, page contents, find-similar, and cited answers |
| `serper_google` | Serper | Google web, images, news, videos, places, maps, reviews, shopping, scholar, patents, autocomplete, and webpage scrape |
| `tavily_search` | Tavily | AI research search and URL content extraction |
| `firecrawl_scrape` | Firecrawl | URL to markdown/HTML/JSON, site map, search, and crawl |
| `scrapingbee_scrape` | ScrapingBee | Headless Chrome rendering and rotating-proxy scrape |
| `hunter_email` | Hunter.io | Domain search, email finder, and email verifier |
| `prospeo_enrich` | Prospeo | Person/company enrichment and B2B search |
| `reoon_verify` | Reoon | Quick, SMTP power, and bulk email verification |
| `numverify_phone` | Numverify | Phone validation, carrier, and line type |
| `ipinfo_lookup` | IPinfo | IP geolocation, hostname, and ASN |
| `screenshotone_take` | ScreenshotOne | PNG/JPEG/PDF screenshots with a hosted URL |
| `urlbox_render` | Urlbox | PNG/JPEG/WebP/PDF renders with a hosted URL |

## MCP

Endpoint: `https://apiwallet.dev/mcp`

Cursor configuration (`mcp.json`):

```json
{
  "mcpServers": {
    "apiwallet": {
      "url": "https://apiwallet.dev/mcp",
      "headers": {
        "Authorization": "Bearer oa_live_..."
      }
    }
  }
}
```

## REST

```bash
curl -X POST https://apiwallet.dev/v1/search/serper \
  -H "Authorization: Bearer oa_live_..." \
  -H "Content-Type: application/json" \
  -d '{"endpoint":"search","q":"electric cars uk","gl":"gb","num":10}'
```

Replace `oa_live_...` with your API key from [APIWallet](https://apiwallet.dev). Never commit real API keys.

## Hosting

This static site is published with GitHub Pages from the `main` branch, root directory. Preview locally with `python3 -m http.server 8000`.

## Links

- [Website](https://apiwallet.dev)
- [Documentation](https://apiwallet.dev/docs)
- [MCP server repository](https://github.com/ApiWalletDev/apiwallet-mcp)
