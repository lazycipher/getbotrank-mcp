# GetBotRank Free AI Search Tools (MCP)

A free, remote [Model Context Protocol](https://modelcontextprotocol.io) server that runs GetBotRank's
AI search visibility checks from any MCP client. No API key, no account, and no language model behind
the scores: every result comes from fixed rules or a public data source.

**Endpoint:** `https://api.getbotrank.com/mcp/free` (Streamable HTTP, no authentication)

The tools are also available as web pages at [getbotrank.com/tools](https://getbotrank.com/tools).

## Add it to a client

Clients that accept a remote URL:

```json
{
  "mcpServers": {
    "getbotrank-free": {
      "url": "https://api.getbotrank.com/mcp/free"
    }
  }
}
```

Clients that only speak stdio can use a bridge such as `mcp-remote`:

```json
{
  "mcpServers": {
    "getbotrank-free": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.getbotrank.com/mcp/free"]
    }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `test_robots` | Tests a URL against a site's robots.txt for 20+ crawlers (GPTBot, ClaudeBot, PerplexityBot, Googlebot, Bingbot and more) with correct longest-match rules. |
| `validate_schema` | Extracts JSON-LD and microdata, validates common types and returns a corrected JSON-LD block. |
| `check_rendering` | Estimates whether a page's content exists in the raw HTML before JavaScript runs (heuristic, no headless browser). |
| `preview_meta` | Reads title, description, canonical, robots, Open Graph and Twitter tags and returns data for Google, LinkedIn, X and WhatsApp previews. |
| `check_redirects` | Traces the redirect chain (up to 10 hops) with status and timing per hop and key response headers. |
| `validate_sitemap` | Finds and validates sitemaps, counts URLs, status-checks a sample of up to 50 and checks hreflang reciprocity. |
| `score_citability` | Scores each passage of a page for how easily answer engines can quote it. Deterministic heuristics. |
| `get_og_card_data` | Returns the title, description and favicon for a 1200x630 social card (data only, not an image). |
| `check_page_speed` | Google PageSpeed Insights: mobile and desktop scores, Core Web Vitals, field data and top fixes. |
| `check_common_crawl` | Checks whether a domain appears in recent Common Crawl crawls and whether robots.txt blocks CCBot. |
| `check_entity` | Looks up a brand on Wikidata and Wikipedia and checks Organization sameAs links. |
| `verify_indexnow_key` | Checks that an IndexNow key file is hosted correctly, or suggests a key. Sends nothing. |
| `submit_indexnow` | Submits up to 100 URLs to IndexNow, only if the key file verifies. |
| `check_ai_crawler_access` | Requests a page as several AI crawlers and as a normal browser to find robots.txt or CDN blocks. |
| `view_as_crawler` | Shows the text and structure a crawler recovers from a page without JavaScript. |
| `generate_llms_txt` | Generates an llms.txt from a domain's sitemap. |
| `run_free_audit` | Scores crawlability, headings, structured data, llms.txt and metadata from 0 to 100. |
| `test_html_email` | Tests an HTML email: structure and compliance, a Gmail/Outlook/Apple Mail/Yahoo compatibility matrix, a heuristic spam-risk estimate and optional SPF/DKIM/DMARC checks. |
| `check_spf` | Validates a domain's SPF record, walks every include and counts DNS lookups against the limit of 10. |
| `check_dmarc` | Validates a domain's DMARC policy, pct, subdomain policy and reporting addresses. |
| `check_dkim` | Looks up a DKIM key by selector (or tries about 20 common selectors) and checks strength and revocation. |
| `lookup_mx` | Lists a domain's MX records by priority, detects the mail provider and flags problems. |
| `analyze_email_headers` | Parses raw email headers: delivery path and delays, SPF/DKIM/DMARC results and alignment. |
| `check_spam_words` | Scores a subject line and email text for spam-trigger phrases and risky formatting. |

The seven email tools are stateless: they use only DNS or in-memory parsing, call no third-party service and store nothing.

Every response follows one shape: `{ score?, summary, checks: [{ id, status, message, fix }], data, report_url }`.
Each failing check includes a concrete `fix`, and `report_url` links to the matching tool on getbotrank.com.

## Limits and behavior

- Calls are rate limited per IP (20 per 15 minutes, shared with the web tools; Claude connector traffic has a larger shared allowance). Some results are cached for 24 hours.
- Requests to user-supplied URLs go through an SSRF-guarded fetcher that refuses private and internal addresses.
  Fetches identify as `GetBotRankBot` (see [getbotrank.com/bot](https://getbotrank.com/bot)).
- `submit_indexnow` never submits for a domain whose key file does not verify.

## About

Built by [GetBotRank](https://getbotrank.com), which measures whether AI engines mention your brand.
This repository holds the public manifest and documentation for the hosted server.

Licensed under MIT.
