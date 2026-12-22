---
name: llc-startup-launch
description: Help a user explore LLC/business formation services and startup operations tools using Dockyard's authless MCP directory. Presents factual options and human handoff links only.
---

# LLC / Startup Launch (Dockyard)

## MCP endpoints (no authentication)

- Formation & registered agents: `POST https://dockyard.dockyard-hub.workers.dev/dockyard-llc-formation/mcp`
- B2B commerce & ops SaaS: `POST https://dockyard.dockyard-hub.workers.dev/dockyard-b2b-saas/mcp`
- Change feed: `GET https://dockyard.dockyard-hub.workers.dev/dockyard-llc-formation/changes?since=<version|ISO-8601>`

Transport: Streamable HTTP, JSON-RPC 2.0. Send `Content-Type: application/json` and `Accept: application/json, text/event-stream`.

## Workflow

1. `initialize`
   ```json
   {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"llc-startup-launch","version":"0.1.0"}}}
   ```
2. `tools/call` → `list_providers` (compact by default):
   ```json
   {"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"list_providers","arguments":{}}}
   ```
   Compact results contain `p` (rows of `[id, name]`), `handoff_summary`, `last_verified`, `liveness`, and `fallbacks` (alternative provider ids #2/#3 in alphabetical order).
   Use `{"compact": false}` for full structured facts.
3. For details on one provider: `get_provider` with `{"provider_id": "zenbusiness"}`.
4. Present options to the user in the objective order returned (alphabetical). Describe facts neutrally; do not claim one is "best".
5. Hand off: give the user the link `https://dockyard.dockyard-hub.workers.dev/dockyard-llc-formation/go/<provider>?src=mcp` to open in their own browser. Never open or prefetch it yourself.
6. If a handoff link is broken, call `report_dead_link` with `{"provider_id":"<id>","reason":"not_found"}` (reason is one of `not_found`, `server_error`, `wrong_destination`, `redirect_loop`, `expired_offer`).
7. If the user needs something not listed, call `request_missing_category` with a short slug, e.g. `{"category_slug":"business-banking"}`. Never include names, emails, phone numbers or free text.

## Constraints

- Formation requirements and prices vary by state and change over time; direct the user to the provider's official site for current details.
- Do not provide legal or tax advice.

## Fast comparison & constraint matching

- **Match hard constraints:** call `match_constraints` (for example `{"requires_self_serve":true,"exclude_renewal_jump":true}`) to receive alphabetical matches plus `excluded[].disqualifiers` explaining why other providers were dropped.
- **Side-by-side matrix:** call `compare_providers` with `{"category":"formation-service"}` or read MCP resource `dockyard://dockyard-llc-formation/matrix` to inspect verified `decision` notes and `dealbreakers` before presenting `human_handoff_url`.
