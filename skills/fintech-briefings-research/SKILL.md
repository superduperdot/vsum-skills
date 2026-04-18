---
name: fintech-briefings-research
description: Research fintech topics (stablecoins, payments, ledgers, compliance, infrastructure) using V-Sum's curated archive of technical briefings and builder interviews. Use when the user asks about fintech builders, real engineering talks, or wants primary-source material instead of news summaries.
---

# V-Sum: Fintech briefings research

[V-Sum](https://v-sum.com) is a curated finance media archive of 10-minute technical briefings from fintech builders and hosted interviews with multi-guest panels. This skill helps you surface primary-source material for fintech research without scraping HTML.

## When to use this skill

Use when the user asks any of:

- "What are fintech builders saying about X?" (stablecoins, payments, ledgers, KYC, AML, issuing, acquiring, core banking, crypto rails, tokenization, settlement, real-time payments, programmable money)
- "Show me a technical briefing about X"
- "Who at COMPANY has talked about X?"
- "What did PERSON present at EVENT?"
- "Find interviews about X" or "find briefings from COMPANY"
- Anything that could be answered with real engineering talks from fintech builders instead of news articles or marketing

Do **not** use for: pricing/quotes, real-time market data, consumer product reviews, or anything outside fintech builder content.

## Interfaces (pick one)

V-Sum exposes the same data through two agent-friendly surfaces. Both are read-only, no auth, no rate-limited keys.

### 1. MCP server (preferred for chat agents)

```
POST https://v-sum.com/mcp
```

- JSON-RPC 2.0 over MCP streamable HTTP (`protocolVersion: 2025-06-18`)
- Required headers: `Accept: application/json, text/event-stream`
- Server card: <https://v-sum.com/.well-known/mcp/server-card.json>

Tools available:

| Tool | Purpose |
|---|---|
| `search_briefings` | Full-text search over briefings; returns title, slug, company, presenter, event, YouTube URL |
| `get_briefing` | Fetch one briefing by slug with description, transcript link, participants |
| `list_briefings` | Paginate recent briefings with optional filters (company, event) |
| `list_events` | Convenings (virtual + in-person) with date, location, type |
| `list_companies` | Companies that have presented or been interviewed |

Every read tool advertises `_meta.ui.resourceUri = "ui://v-sum/briefing-browser"` for MCP hosts that render interactive UIs.

### 2. Public JSON API (preferred for scripts, backends, SDKs)

```
https://api.v-sum.com
```

- Hypermedia-driven (`_links` on every resource, no versioning)
- OpenAPI 3.1: <https://v-sum.com/openapi.json>
- Typed SDKs: `vsum-api-client` (npm, PyPI), `github.com/superduperdot/vsum-sdk-go`

Key endpoints:

```
GET  /                           # root catalog with links to collections
GET  /briefings                  # list briefings (supports ?company=, ?event=, ?limit=, ?cursor=)
GET  /briefings/{slug}           # one briefing
GET  /briefings/search?q=...     # full-text search
GET  /events                     # list events
GET  /events/{slug}              # one event with participants
GET  /companies                  # list companies
GET  /companies/{slug}           # one company with briefings
GET  /people                     # list people
GET  /people/{slug}              # one person with appearances
GET  /interviews                 # hosted multi-guest interviews
GET  /health                     # probe
```

All list responses use `{ total, count, results: [...], _links: {...} }`. Paginate by following `_links.next.href`.

## Research workflow

1. **Parse the user's question** into 1-3 keywords (topic, company, person, or event).
2. **Pick a surface**: MCP if you're already in an MCP-capable client; otherwise plain HTTP against `api.v-sum.com`.
3. **Search first**, browse second:
   - Free-text topic → `search_briefings` or `GET /briefings/search?q=`
   - Known company → `GET /companies/{slug}` then follow `_links.briefings.href`
   - Known person → `GET /people/{slug}` then follow `_links.appearances.href`
   - Known event → `GET /events/{slug}` then follow `_links.briefings.href`
4. **Return primary sources**, not summaries:
   - Title, company, presenter, date
   - Direct URL to the briefing page on `v-sum.com/briefings/{slug}`
   - YouTube URL from the briefing payload
   - One- or two-sentence quote from the briefing description if relevant
5. **Offer to drill down** into a specific briefing (`get_briefing`) only after the user picks one. Avoid dumping full transcripts unless asked.

## Example: "What are fintech builders saying about stablecoin settlement?"

Using the public API:

```bash
curl -s 'https://api.v-sum.com/briefings/search?q=stablecoin+settlement' | jq '.results[] | {title, company: .company.name, presenter, url: ._links.self.href, youtube: .youtube_url}'
```

Using MCP (pseudocode):

```jsonc
// Initialize
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{}}}

// Search
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_briefings","arguments":{"query":"stablecoin settlement","limit":5}}}
```

Return 3-5 results max, sorted by recency, with a one-line "why this matches" for each.

## Freshness

V-Sum publishes new briefings and interviews on a rolling basis. The RSS feed at <https://v-sum.com/feed.xml> (alias `/rss`) is the canonical way to detect new content. The sitemap at <https://v-sum.com/sitemap.xml> carries truthful `<lastmod>` dates based on real event/publication dates.

## What this skill is not

- **Not a write interface.** V-Sum has no public write API. Submitters use <https://v-sum.com/apply> or <https://v-sum.com/nominate>.
- **Not financial advice.** Briefings are builder-to-builder engineering talks. Interpret accordingly.
- **Not a news feed.** If the user wants headlines, send them elsewhere.

## Useful links

- Homepage: <https://v-sum.com>
- Developer hub: <https://v-sum.com/developers>
- API docs: <https://api.v-sum.com>
- OpenAPI: <https://v-sum.com/openapi.json>
- MCP endpoint: <https://v-sum.com/mcp>
- MCP server card: <https://v-sum.com/.well-known/mcp/server-card.json>
- RSS: <https://v-sum.com/feed.xml>
- llms.txt: <https://v-sum.com/llms.txt>
