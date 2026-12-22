# Dockyard MCP Servers

**Dockyard** is a free, independent comparison directory for people and AI assistants. It publishes fourteen
**remote MCP endpoints** — one per vertical — that return compact, structured facts about listed providers plus
a **human handoff link**. No API key, no sign-up, no personal information.

- Website: https://dockyard.dockyard-hub.workers.dev
- Transport: Streamable HTTP (JSON-RPC 2.0 over `POST`), MCP protocol versions `2025-06-18`, `2025-03-26`, `2024-11-05`
- Authentication: none
- Cost: free

> Affiliate disclosure: Dockyard may earn a commission or flat fee if you click a provider link and make a purchase
> or request a quote, at no extra cost to you. Compensation never changes which providers are listed or their order.

## Endpoints

| Vertical | MCP endpoint | Directory page | Listed providers (examples) |
| --- | --- | --- | --- |
| Travel, eSIMs & Activities | `https://dockyard.dockyard-hub.workers.dev/dockyard-travel/mcp` | [/dockyard-travel](https://dockyard.dockyard-hub.workers.dev/dockyard-travel) | Airalo, Saily, Yesim, Drimsim, Klook, KKday, Tiqets, Go City, WeGoTrip, Aviasales, Welcome Pickups, AirHelp, Compensair, Booking.com, Viator, GetYourGuide |
| Search, Web Scraping & Data APIs | `https://dockyard.dockyard-hub.workers.dev/dockyard-scraping/mcp` | [/dockyard-scraping](https://dockyard.dockyard-hub.workers.dev/dockyard-scraping) | Apify, Bright Data |
| Web Hosting | `https://dockyard.dockyard-hub.workers.dev/dockyard-hosting/mcp` | [/dockyard-hosting](https://dockyard.dockyard-hub.workers.dev/dockyard-hosting) | Liquid Web, Cloudways, SiteGround, DigitalOcean |
| Dev Tools & AI Productivity SaaS | `https://dockyard.dockyard-hub.workers.dev/dockyard-devtools/mcp` | [/dockyard-devtools](https://dockyard.dockyard-hub.workers.dev/dockyard-devtools) | ElevenLabs, Botpress, Devs.ai, Envato, n8n, NordPass |
| AI Compute, Sandboxes & Agent Infrastructure | `https://dockyard.dockyard-hub.workers.dev/dockyard-ai-infra/mcp` | [/dockyard-ai-infra](https://dockyard.dockyard-hub.workers.dev/dockyard-ai-infra) | Browserbase, Cloudflare Workers, DigitalOcean, E2B, RunPod, Supabase, Together AI, Vultr |
| B2B Commerce & Ops SaaS | `https://dockyard.dockyard-hub.workers.dev/dockyard-b2b-saas/mcp` | [/dockyard-b2b-saas](https://dockyard.dockyard-hub.workers.dev/dockyard-b2b-saas) | Shopify Partners, Rippling, Deel, FreshBooks, QuickBooks |
| SMB Formation & Registered Agents | `https://dockyard.dockyard-hub.workers.dev/dockyard-llc-formation/mcp` | [/dockyard-llc-formation](https://dockyard.dockyard-hub.workers.dev/dockyard-llc-formation) | Tailor Brands, ZenBusiness, LegalZoom |
| VPN & Mobile Plans | `https://dockyard.dockyard-hub.workers.dev/dockyard-vpn/mcp` | [/dockyard-vpn](https://dockyard.dockyard-hub.workers.dev/dockyard-vpn) | NordVPN, Surfshark, Mint Mobile |
| Home Services | `https://dockyard.dockyard-hub.workers.dev/dockyard-home-services/mcp` | [/dockyard-home-services](https://dockyard.dockyard-hub.workers.dev/dockyard-home-services) | Thumbtack, HomeAdvisor |
| Insurance (neutral directory) | `https://dockyard.dockyard-hub.workers.dev/dockyard-insurance/mcp` | [/dockyard-insurance](https://dockyard.dockyard-hub.workers.dev/dockyard-insurance) | ERGO NEXT Insurance, Insureon, Insurify, Simply Business, Thimble |
| Texas Grants, Rebates & Public-Bid Alerts (neutral informational directory) | `https://dockyard.dockyard-hub.workers.dev/dockyard-tx-grants/mcp` | [/dockyard-tx-grants](https://dockyard.dockyard-hub.workers.dev/dockyard-tx-grants) | Grants.gov, SAM.gov, Texas ESBD (TxSmartBuy), Texas SECO, USDA REAP, QuickBooks Online, FreshBooks, Jobber |
| Bitcoin Mining Pools & Hashrate Marketplaces | `https://dockyard.dockyard-hub.workers.dev/dockyard-mining/mcp` | [/dockyard-mining](https://dockyard.dockyard-hub.workers.dev/dockyard-mining) | Kryptex Pool, ViaBTC, SpiderPool, EMCD, Luxor, MiningRigRentals |
| Workstations, Refurbished Tech & Storage | `https://dockyard.dockyard-hub.workers.dev/dockyard-hardware/mcp` | [/dockyard-hardware](https://dockyard.dockyard-hub.workers.dev/dockyard-hardware) | Dell Home & Home Office, Dell Refurbished, B&H Photo Video, Monoprice, HP Store US, eBay Refurbished |
| 3D Printers & Maker Hardware | `https://dockyard.dockyard-hub.workers.dev/dockyard-3d-printing/mcp` | [/dockyard-3d-printing](https://dockyard.dockyard-hub.workers.dev/dockyard-3d-printing) | Anycubic, Bambu Lab, Creality, Elegoo, eSUN, Flashforge, QIDI Tech |

Provider names and trademarks belong to their respective owners. Listings are informational and do not imply endorsement.

## Quick start

### Cursor

Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "dockyard-travel": { "url": "https://dockyard.dockyard-hub.workers.dev/dockyard-travel/mcp" },
    "dockyard-hosting": { "url": "https://dockyard.dockyard-hub.workers.dev/dockyard-hosting/mcp" }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "dockyard-travel": { "serverUrl": "https://dockyard.dockyard-hub.workers.dev/dockyard-travel/mcp" }
  }
}
```

### Claude Desktop

Claude Desktop's JSON config runs local (stdio) servers, so bridge the remote endpoint with `mcp-remote`.
Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "dockyard-travel": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://dockyard.dockyard-hub.workers.dev/dockyard-travel/mcp"]
    }
  }
}
```

In Claude (web/desktop) plans that support custom connectors, you can instead add the endpoint URL directly as a custom connector.

### Claude Code

```bash
claude mcp add --transport http dockyard-travel https://dockyard.dockyard-hub.workers.dev/dockyard-travel/mcp
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "dockyard-travel": { "type": "http", "url": "https://dockyard.dockyard-hub.workers.dev/dockyard-travel/mcp" }
  }
}
```

Swap `dockyard-travel` for any vertical slug from the table above to connect another directory.

### Try it with curl

```bash
curl -s -X POST https://dockyard.dockyard-hub.workers.dev/dockyard-travel/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"filter_providers","arguments":{"category":"esim"}}}'
```

Example compact response (default mode):

```json
{"v":"dockyard-travel","n":4,"p":[["airalo","Airalo"],["drimsim","Drimsim"],["saily","Saily"],["yesim","Yesim"]],
 "handoff_summary":"Airalo, Drimsim, Saily, Yesim. Offer the user /dockyard-travel/go/<id>?src=mcp for each id in p.",
 "last_verified":"2026-12-19T17:57:53Z","liveness":"ok","fallbacks":["airhelp","aviasales"]}
```

## Tools

Every endpoint exposes the same eight tools:

| Tool | What it does | Key arguments |
| --- | --- | --- |
| `list_providers` | Lists providers in the vertical, compact by default | `sort` (`name`, `id`, `interface_type`) |
| `get_provider` | Structured facts for one provider plus its `human_handoff_url` | `provider_id` |
| `filter_providers` | Filters by objective attributes; alphabetical by default | `category`, `query`, `interface_type`; insurance adds `state`, `line_of_business`, `naics` |
| `compare_providers` | Alphabetical side-by-side matrix of readiness flags, verified `decision` highlights, `dealbreakers` and `human_handoff_url` | `ids` (2–6) or `category` |
| `match_constraints` | Returns alphabetical `matches` plus `excluded` peers with machine-readable `disqualifiers` | `requires_mcp`, `requires_rest_api`, `requires_free_tier`, `requires_pay_as_you_go`, `requires_self_serve`, `requires_webhooks`, `requires_cli`, `requires_sdk`, `requires_soc2`, `requires_gdpr`, `exclude_renewal_jump`, `coverage_includes`; insurance adds objective `state`, `line_of_business` |
| `get_changes` | Compact catalog change feed | `since_version` |
| `report_dead_link` | Reports a broken handoff link (provider id + reason code only) | `provider_id`, `reason` |
| `request_missing_category` | Suggests a missing category or provider (short slug only) | `category_slug`, `kind` |

- **Compact mode (default)** keeps list responses small. Pass `"compact": false` for full structured facts.
- **Human handoff:** results include links of the form `https://dockyard.dockyard-hub.workers.dev/<vertical>/go/<provider>?src=mcp`.
  Show the link to the human, who opens it in their own browser. Agents and servers must not prefetch, open, or follow handoff links.
  The handoff page shows the affiliate disclosure and only continues when the person clicks.
- **Resources:** `resources/list` and `resources/read` serve `dockyard://<vertical>/matrix`, a JSON comparison matrix of all providers with readiness flags, verified decision highlights, dealbreakers, liveness and human handoff URLs.
- **Prompts:** `scope_intent_and_budget` and `verify_agent_readiness` (zero personal data) on the 13 non-insurance endpoints; `dockyard-insurance` exposes no prompts.
- **Decision data:** provider facts, readiness flags, structural decision notes (no stored prices) and factual `dealbreakers` are verified from public provider pages; each carries a verification date.
- **No personal data:** never send names, emails, phone numbers or free text. The demand-signal tools accept only ids, reason codes and short slugs.
- **Optional tracing:** Tier 1 endpoints accept `X-Dockyard-Trace-Consent: true` only if the operator opted in; traces are allow-list scrubbed and contain no personal information.

## Other public endpoints

| Route | Purpose |
| --- | --- |
| `GET /<vertical>/mcp` | Endpoint info (name, transport, tools) |
| `GET /<vertical>/catalog.json` | Public catalog JSON |
| `GET /<vertical>/changes?since=<version\|ISO-8601>` | Compact change feed |
| `GET /status.json` | Liveness and `last_verified` per vertical |
| `GET /sitemap.xml` | Sitemap of directory pages |

## Starter skills

See [`skills/`](skills/) for ready-made agent skills:

- [`travel-esim-activities`](skills/travel-esim-activities/SKILL.md)
- [`scraping-hosting-compare`](skills/scraping-hosting-compare/SKILL.md)
- [`llc-startup-launch`](skills/llc-startup-launch/SKILL.md)

## Registry manifests

[`registry/`](registry/) contains one `server.json` per endpoint, following the Official MCP Registry
`server.json` schema (`2025-12-11`) for remote servers.

## Disclosures

- **Affiliate disclosure (FTC):** Dockyard may earn a commission or flat fee if you click a provider link and make a purchase or
  request a quote, at no extra cost to you. Compensation never changes which providers are listed or their order.
  Full text: https://dockyard.dockyard-hub.workers.dev/disclosures
- **Insurance directory disclaimer:** Dockyard is a neutral, unlicensed insurance directory. It does not sell, solicit, or negotiate
  insurance and does not provide advice or recommendations. Listing order is objective (alphabetical or by interface type).
  Health, Medicare and ACA plans are not listed. Dockyard is not a licensed insurance producer, agency, or broker in any state.
  Confirm coverage, availability and terms directly with the provider.
- **Texas grants directory notice:** The Texas Grants, Rebates & Public-Bid Alerts endpoint is a neutral informational directory only. It does not quote, offer, or contract for regulated Texas trade work (such as HVAC, electrical or plumbing), and it does not charge or take contingent or percentage finder fees from federal or state awards.
- **Mining directory notice:** The Bitcoin Mining Pools & Hashrate Marketplaces endpoint lists factual information only and does not give investment advice. Check each provider's official site for current fees, payout terms and location restrictions.
- **Privacy:** no accounts, no cookies, no third-party tracking scripts, and no collection of personal information.
  See https://dockyard.dockyard-hub.workers.dev/privacy
- Pricing is not stored unless verified; check each provider's official site for current prices and terms.

## License

[MIT](LICENSE)
