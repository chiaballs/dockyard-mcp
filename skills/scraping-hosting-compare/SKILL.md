---
name: scraping-hosting-compare
description: Compare web scraping/data API providers and web hosting providers using Dockyard's authless MCP directory, returning compact facts and human handoff links.
---

# Scraping & Hosting Compare (Dockyard)

## MCP endpoints (no authentication)

- Search, web scraping & data APIs: `POST https://dockyard.dockyard-hub.workers.dev/dockyard-scraping/mcp`
- Web hosting: `POST https://dockyard.dockyard-hub.workers.dev/dockyard-hosting/mcp`
- Change feeds: `GET https://dockyard.dockyard-hub.workers.dev/dockyard-scraping/changes?since=<version|ISO-8601>` and `GET https://dockyard.dockyard-hub.workers.dev/dockyard-hosting/changes?since=<version|ISO-8601>`
- Status / liveness: `GET https://dockyard.dockyard-hub.workers.dev/status.json`

Transport: Streamable HTTP, JSON-RPC 2.0. Headers: `Content-Type: application/json`, `Accept: application/json, text/event-stream`.

## Workflow

1. `tools/list` to see available tools.
2. Compare within a vertical using `filter_providers`:
   ```json
   {"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"filter_providers","arguments":{"query":"scraping"}}}
   ```
   Compact output (default) is kept small: `p` rows of `[id, name]`, `handoff_summary`, `last_verified`, `liveness`, `fallbacks`.
   Pass `{"compact": false}` for full facts (pricing is listed as `not_listed` unless verified; check official sites).
3. Optionally filter hosting by category: `{"category": "managed-hosting"}`.
4. Present a neutral side-by-side comparison using only returned facts. Objective sorting only (`name`, `id`, `interface_type`).
5. Hand off with links like `https://dockyard.dockyard-hub.workers.dev/dockyard-hosting/go/<provider>?src=mcp`. The user clicks in their own browser; never prefetch or follow the link.
6. Report problems with `report_dead_link`; suggest missing categories with `request_missing_category` (short slug only, no personal data).

## Compliance

- Only list providers from Dockyard responses; do not scrape provider sites in violation of their terms.
- Dockyard may earn referral fees; disclose this when presenting links.

## Fast comparison & constraint matching

- **Constraint matching:** call `match_constraints` (for example `{"requires_rest_api":true,"requires_self_serve":true,"exclude_renewal_jump":true}`) to see matching providers alongside `excluded[].disqualifiers`.
- **Comparison matrix:** call `compare_providers` with 2–6 `ids` (or a `category`), or read MCP resource `dockyard://dockyard-scraping/matrix` / `dockyard://dockyard-hosting/matrix` for all readiness flags, verified decision highlights, and `dealbreakers` in one read.
