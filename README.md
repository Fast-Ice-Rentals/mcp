# Fast Ice Rentals — Remote MCP Server

Official Model Context Protocol (MCP) server documentation and registry manifest for **[Fast Ice Rentals](https://www.fasticerentals.com)** (`com.fasticerentals/rentals`).

Fast Ice Rentals leases commercial ice machines, reach-in refrigerators and freezers, glass-door display merchandisers, back-bar coolers, prep tables, undercounter units, and walk-in coolers and freezers to businesses across the 48 contiguous U.S. states and Washington, D.C.

- **All-inclusive monthly rent:** the equipment, scheduled preventive maintenance, water filter changes, and wear-and-tear repairs.
- **Free delivery, setup, and removal** on a 36-month lease. An unusual site (stairs, narrow doors, no elevator, a crane) may have a setup fee, quoted first. Leaving before the term ends has setup and removal charges, shown in the lease.
- **First month's rent** is charged when we approve the lease and goes toward the first month.
- **Walk-ins and remote-cooled ice machines are equipment-only:** a one-time Delivery & Freight Fee, and the first month is free from delivery. The customer's own contractor installs them and disconnects them at the end. Installation, maintenance, water filters, and repairs are not included. They are quoted by email.

## Remote MCP Endpoint

| Property | Value |
| --- | --- |
| **MCP URL** | `https://api.fasticerentals.com/mcp` |
| **Transport** | Stateless Streamable HTTP (`POST`, JSON-RPC 2.0) |
| **Protocol Versions** | `2025-06-18`, `2025-03-26`, `2024-11-05` |
| **Authentication** | None required (public read-only catalog, sizing, and live quoting) |
| **Official Registry ID** | `com.fasticerentals/rentals` |
| **Discovery Metadata** | `https://api.fasticerentals.com/.well-known/mcp.json` |
| **Live Catalog API (GET)** | `https://api.fasticerentals.com/v1/public/catalog` |
| **Public OpenAPI 3.1 Spec** | `https://api.fasticerentals.com/v1/public/openapi.json` |
| **LLMs.txt** | `https://www.fasticerentals.com/llms.txt` |
| **Docs Page** | `https://www.fasticerentals.com/ai/` |

## Connect in 10 Seconds

### Claude.ai & Claude Desktop
Open **Settings → Connectors → Add custom connector** and enter:
```text
https://api.fasticerentals.com/mcp
```

### Gemini CLI
```bash
gemini mcp add --transport http fast-ice https://api.fasticerentals.com/mcp
```

### Cursor, Claude Code, VS Code & MCP JSON Clients
```json
{
  "mcpServers": {
    "fast-ice-rentals": {
      "type": "http",
      "url": "https://api.fasticerentals.com/mcp"
    }
  }
}
```

### Quick Test (`curl`)
```bash
curl -sS -X POST https://api.fasticerentals.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"recommend_ice_machine","arguments":{"seat_count":100,"ice_type":"nugget","style":"modular"}}}'
```

## Available Tools, Resources & Prompts

### Tools (all read-only, non-destructive, idempotent)
- **`search_equipment`** — Filter the live commercial rental catalog by category (such as `ice_machine`, `reach_in`, or `back_bar`), ice type, capacity (`lb/day`), door count, voltage, or brand. Returns live all-inclusive monthly rent with free delivery and setup, specs, and a pre-filled `quote_url`.
- **`recommend_ice_machine`** — Estimate daily ice production needs from restaurant seats, hotel rooms, daily iced drinks, or target `lb/day` and return matching commercial ice machine rental recommendations with live monthly pricing.
- **`get_instant_quote`** — Price single units or multi-unit commercial equipment bundles using Fast Ice Rentals' live quoting engine (including compatible storage bins and multi-unit volume pricing) and return a pre-filled online review link.
- **`get_quote_options`** — List the questions that shape a quote for each equipment type, with the choices, defaults, and whether each choice is priced instantly or by email.
- **`get_leasing_terms`** — Return factual lease inclusions, first payment, removal and early termination terms, 48-state + D.C. service coverage, standard hookup assumptions, and online checkout steps.

### Resources & Prompts
- **`fastice://catalog`** — Live priced commercial equipment catalog summary.
- **`fastice://leasing-guide`** — Factual commercial equipment leasing guide and sizing rules.
- **`size_and_quote_equipment`** — Guided prompt to size commercial kitchen ice/refrigeration needs and produce a pre-filled quote link.

## Human-in-the-Loop Signing Policy

AI agents may browse equipment, size capacity, and generate live all-inclusive monthly quotes. Agents **cannot** execute leases or charge payment methods. Every quote returns a pre-filled `quote_url` (`https://app.fasticerentals.com/quote?...`) so an authorized business representative can review lease terms, verify their email, set up Stripe autopay (card or ACH), and e-sign online.

## Support

- Website: [fasticerentals.com/ai](https://www.fasticerentals.com/ai/)
- Email: quotes@fasticerentals.com
- Phone: (650) 350-9118
