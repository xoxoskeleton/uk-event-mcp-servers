# UK Event Infrastructure MCP Servers

Public, stateless, read-only [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers and machine-readable Markdown/OpenAPI endpoints for planning outdoor events, weddings, and festivals in the United Kingdom.

Built and maintained by [The Glamping Group Ltd](https://theglampinggroup.com/) (York, UK).

## Live MCP Endpoints

| Service | Endpoint | Tools | Discovery |
|---|---|---|---|
| **Field and Venue** (940+ UK outdoor venues & fields) | `https://fieldandvenue.co.uk/mcp` | `search_venues`, `get_venue_facts`, `create_venue_brief_link` | [`/llms.txt`](https://fieldandvenue.co.uk/llms.txt) · [`/openapi.json`](https://fieldandvenue.co.uk/openapi.json) · [`/.well-known/mcp.json`](https://fieldandvenue.co.uk/.well-known/mcp.json) |
| **Throne and Shower** (524 UK event toilet & shower suppliers) | `https://throneandshower.com/mcp` | `calculate_toilets_needed`, `search_toilet_suppliers`, `get_toilet_price_benchmarks` | [`/llms.txt`](https://throneandshower.com/llms.txt) · [`/openapi.json`](https://throneandshower.com/openapi.json) · [`/.well-known/mcp.json`](https://throneandshower.com/.well-known/mcp.json) |
| **The Glamping Group** (UK bell & stretch tent hire) | `https://theglampinggroup.com/mcp` | `estimate_tent_setup`, `get_tent_specs` | [`/llms.txt`](https://theglampinggroup.com/llms.txt) · [`/openapi.json`](https://theglampinggroup.com/openapi.json) · [`/.well-known/mcp.json`](https://theglampinggroup.com/.well-known/mcp.json) |

All endpoints use Streamable HTTP JSON-RPC (`POST`), require no API key, and are free to query.

---

## 1. Field and Venue MCP (`https://fieldandvenue.co.uk/mcp`)

Search 940+ UK outdoor event venues, [private fields to hire](https://fieldandvenue.co.uk/field-hire/), barns, and woodland sites for weddings, festivals, parties, and retreats.

- **`search_venues`** — Filter UK venues by county/region, event type (`wedding`, `festival`, `party`, `retreat`, `corporate`), guest capacity, camping/glamping, and dry-hire support.
- **`get_venue_facts`** — Retrieve verified venue facts, capacity, facilities, and direct website links by slug.
- **`create_venue_brief_link`** — Generate a pre-filled shortlist/brief URL on [fieldandvenue.co.uk](https://fieldandvenue.co.uk/).

## 2. Throne and Shower MCP (`https://throneandshower.com/mcp`)

Compare 524 UK portable toilet, [luxury toilet trailer](https://throneandshower.com/luxury-toilet-hire/), accessible unit, and [event shower hire](https://throneandshower.com/shower-trailer-hire/) suppliers, or calculate required units under **BS 6465-1**.

- **`calculate_toilets_needed`** — Computes recommended standard-equivalent and accessible toilet counts using BS 6465-1 provision rates and returns a pre-filled [event toilet calculator](https://throneandshower.com/guides/how-many-toilets-do-i-need/) URL.
- **`search_toilet_suppliers`** — Filter 524 UK suppliers by unit type, county/town, event type, and nationwide coverage.
- **`get_toilet_price_benchmarks`** — Returns typical UK hire price bands (interquartile range from suppliers who publish rates).

## 3. The Glamping Group MCP (`https://theglampinggroup.com/mcp`)

Estimate bell tent villages and stretch tent sizing for UK weddings and festivals at [theglampinggroup.com](https://theglampinggroup.com/).

- **`estimate_tent_setup`** — Estimates bell tent or stretch tent counts for a given guest count and event format.
- **`get_tent_specs`** — Returns footprint, capacity, and ground requirements for 5m/7m bell tents and stretch tents.

---

## Quick Test (`curl`)

```bash
curl -sS -X POST https://throneandshower.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

```bash
curl -sS -X POST https://fieldandvenue.co.uk/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Client Configuration (Claude Desktop / Cursor / MCP Clients)

```json
{
  "mcpServers": {
    "field-and-venue": {
      "url": "https://fieldandvenue.co.uk/mcp"
    },
    "throne-and-shower": {
      "url": "https://throneandshower.com/mcp"
    },
    "the-glamping-group": {
      "url": "https://theglampinggroup.com/mcp"
    }
  }
}
```

## Markdown Content Negotiation

Every directory also supports `Accept: text/markdown` and direct `.md` URLs (e.g. `https://throneandshower.com/index.md`, `https://fieldandvenue.co.uk/index.md`) for low-token LLM consumption.

## License

Documentation and schemas: MIT. Data served by the live endpoints remains subject to each site's terms of use.
