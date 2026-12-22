---
name: travel-esim-activities
description: Help a user find travel eSIMs, tours and activities, attraction tickets, flights, airport transfers and flight-compensation services using Dockyard's free, authless travel directory MCP. Presents neutral facts and human handoff links only.
---

# Travel, eSIMs & Activities (Dockyard)

## MCP endpoint (no authentication)

- Travel, eSIMs & Activities: `POST https://dockyard.dockyard-hub.workers.dev/dockyard-travel/mcp`
- Change feed: `GET https://dockyard.dockyard-hub.workers.dev/dockyard-travel/changes?since=<version|ISO-8601>`
- Public catalog: `GET https://dockyard.dockyard-hub.workers.dev/dockyard-travel/catalog.json`
- Human directory page: `https://dockyard.dockyard-hub.workers.dev/dockyard-travel`

Transport: Streamable HTTP, JSON-RPC 2.0. Send `Content-Type: application/json` and `Accept: application/json, text/event-stream`.

Categories: `esim`, `activities`, `flights`, `accommodation`, `transfers`, `flight_compensation`.

## Workflow

1. `initialize`
   ```json
   {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"travel-esim-activities","version":"0.1.0"}}}
   ```
2. Narrow by category with `filter_providers`:
   ```json
   {"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"filter_providers","arguments":{"category":"esim"}}}
   ```
   Compact results (default) contain `p` (rows of `[id, name]`), `handoff_summary`, `last_verified`, `liveness`, and `fallbacks`
   (alternative provider ids in alphabetical order). Use `{"compact": false}` for full structured facts.
   Or call `list_providers` with `{}` to see every listed provider.
3. For details on one provider: `get_provider` with `{"provider_id": "airalo"}`.
4. Present options in the objective order returned (alphabetical by default). Describe facts neutrally; do not claim one is "best".
   Pricing and destination coverage are not stored by Dockyard; point the user to each provider's official site for current prices and coverage.
5. Hand off: give the user the link `https://dockyard.dockyard-hub.workers.dev/dockyard-travel/go/<provider>?src=mcp`
   to open in their own browser. Never open, prefetch, or follow it yourself.
6. If a handoff link is broken, call `report_dead_link` with `{"provider_id":"<id>","reason":"not_found"}`
   (reason is one of `not_found`, `server_error`, `wrong_destination`, `redirect_loop`, `expired_offer`).
7. If the user needs something not listed, call `request_missing_category` with a short slug, e.g. `{"category_slug":"car-rental"}`.
   Never include names, emails, phone numbers, passport details, travel dates tied to a person, or free text.

## Constraints

- Do not ask the user for personal information; Dockyard does not need or accept it.
- Flight-compensation listings are third-party claims services; do not give legal advice about passenger rights.
- Dockyard may earn a referral fee when the user clicks a handoff link and buys, at no extra cost to the user. Say so when presenting links.

## Fast comparison & constraint matching

- **Constraint matching:** call `match_constraints` (for example `{"category":"esim","requires_self_serve":true}`) to see matching providers alongside `excluded[].disqualifiers`.
- **Comparison matrix:** call `compare_providers` with 2–6 `ids` (or a `category`), or read MCP resource `dockyard://dockyard-travel/matrix` for readiness flags, verified decision highlights, and `dealbreakers` in one read.
