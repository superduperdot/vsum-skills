# vsum-skills

Agent skills for researching fintech technical briefings and interviews through the [V-Sum](https://v-sum.com) public API and MCP server.

V-Sum is a curated finance media archive: 10-minute technical briefings from fintech builders, hosted interviews, and convening records. Everything is read-only, no auth, no API keys, no versioning.

## Install

```bash
npx skills add superduperdot/vsum-skills
```

Or pick a specific skill:

```bash
npx skills add superduperdot/vsum-skills --skill fintech-briefings-research
```

See [skills.sh](https://skills.sh) for the open agent skills ecosystem.

## Skills in this repo

| Skill | What it does |
|---|---|
| [`fintech-briefings-research`](./skills/fintech-briefings-research/SKILL.md) | Research fintech topics (stablecoins, payments, ledgers, compliance) using the V-Sum archive via MCP or the public API. |
| [`vsum-mcp-client`](./skills/vsum-mcp-client/SKILL.md) | Quickstart for wiring the V-Sum MCP server (`https://v-sum.com/mcp`) into any streamable-HTTP MCP client. |

## Underlying interfaces

- Public Data API: <https://api.v-sum.com> (read-only JSON, hypermedia `_links`)
- OpenAPI 3.1: <https://v-sum.com/openapi.json>
- MCP server: `POST https://v-sum.com/mcp` (JSON-RPC 2.0, streamable HTTP, `2025-06-18`)
- MCP server card: <https://v-sum.com/.well-known/mcp/server-card.json>
- RSS: <https://v-sum.com/feed.xml>
- LLM index: <https://v-sum.com/llms.txt>

## Related packages

- npm: [`vsum-api-client`](https://www.npmjs.com/package/vsum-api-client), [`vsum-cli`](https://www.npmjs.com/package/vsum-cli)
- PyPI: [`vsum-api-client`](https://pypi.org/project/vsum-api-client/)
- Go: [`github.com/superduperdot/vsum-sdk-go`](https://github.com/superduperdot/vsum-sdk-go)
- MCP reference: [`superduperdot/vsum-mcp`](https://github.com/superduperdot/vsum-mcp)

## License

MIT. Skill content is informational only — links to V-Sum content are subject to the site's own terms.
