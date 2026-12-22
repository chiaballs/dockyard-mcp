# Dockyard starter skills

Open-source agent skill templates pre-wired to Dockyard's free, authless vertical MCP endpoints at
`https://dockyard.dockyard-hub.workers.dev`.

- `travel-esim-activities/` — find travel eSIMs, tours and activities, flights, airport transfers and flight-compensation services.
- `scraping-hosting-compare/` — compare web scraping APIs and hosting providers.
- `llc-startup-launch/` — SMB formation, registered agents and business-operations software lookup.

## How to use a skill

Copy a skill folder into your agent's skills directory (for example `.claude/skills/<skill-name>/` or your client's equivalent),
or paste the `SKILL.md` contents into the agent's instructions. Each skill only needs an MCP-capable client that can send
JSON-RPC over HTTP; no API key or account is required.

## Rules every skill follows

1. Dockyard MCP endpoints need no authentication. Responses are compact by default (`"compact": false` returns full facts).
2. Dockyard returns structured facts plus human handoff links (`/<vertical>/go/<provider>?src=mcp`).
   Show those links to the user. Never prefetch, open, or follow them automatically, and never route them through affiliate links.
3. Insurance (`dockyard-insurance`) is a neutral, unlicensed directory: never rank, recommend, or give advice; health, Medicare and ACA plans are not listed.
4. Never send personal information to Dockyard. `report_dead_link` and `request_missing_category` accept only ids, reason codes and short slugs.
5. Optional: send `X-Dockyard-Trace-Consent: true` only if the user/operator opted in to share PII-free traces.
6. Dockyard may earn a referral fee when a user clicks a handoff link and buys. Disclose this when presenting links.

## Recommended MCP calls

- Read `dockyard://<vertical>/matrix` via `resources/read` for a full one-shot alphabetical comparison matrix.
- Call `match_constraints` with hard requirements (e.g., `requires_self_serve`, `requires_rest_api`, `requires_webhooks`, `requires_soc2`, `exclude_renewal_jump`) to get matches plus excluded peers with machine-readable `disqualifiers`.
- Call `compare_providers` on 2–6 provider IDs or a `category` to inspect readiness flags, verified `decision` highlights, and `dealbreakers` side by side.
