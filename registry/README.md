# Registry manifests

One `server.json` per Dockyard remote MCP endpoint, written for the Official MCP Registry schema
`https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json` (remote-only servers use `remotes`; no `packages`).

| File | Endpoint |
| --- | --- |
| [`dockyard-travel.server.json`](dockyard-travel.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-travel/mcp` |
| [`dockyard-scraping.server.json`](dockyard-scraping.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-scraping/mcp` |
| [`dockyard-hosting.server.json`](dockyard-hosting.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-hosting/mcp` |
| [`dockyard-devtools.server.json`](dockyard-devtools.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-devtools/mcp` |
| [`dockyard-ai-infra.server.json`](dockyard-ai-infra.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-ai-infra/mcp` |
| [`dockyard-tx-grants.server.json`](dockyard-tx-grants.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-tx-grants/mcp` |
| [`dockyard-hardware.server.json`](dockyard-hardware.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-hardware/mcp` |
| [`dockyard-3d-printing.server.json`](dockyard-3d-printing.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-3d-printing/mcp` |
| [`dockyard-security.server.json`](dockyard-security.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-security/mcp` |
| [`dockyard-b2b-saas.server.json`](dockyard-b2b-saas.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-b2b-saas/mcp` |
| [`dockyard-llc-formation.server.json`](dockyard-llc-formation.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-llc-formation/mcp` |
| [`dockyard-vpn.server.json`](dockyard-vpn.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-vpn/mcp` |
| [`dockyard-home-services.server.json`](dockyard-home-services.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-home-services/mcp` |
| [`dockyard-insurance.server.json`](dockyard-insurance.server.json) | `https://dockyard.dockyard-hub.workers.dev/dockyard-insurance/mcp` |

Notes:

- The registry publishes one server per `server.json`. To publish a file, copy it to `server.json` in a working directory and run
  `mcp-publisher publish` after `mcp-publisher login`.
- `name` uses the GitHub namespace `io.github.chiaballs/<vertical>`. The namespace must match the GitHub account that logs in.
- `repository` is intentionally omitted until this repository is public; it can be added afterwards.
- Descriptions are kept within the registry's 100-character limit.
