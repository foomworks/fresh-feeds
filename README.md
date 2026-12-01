# fresh-feeds

**What's trending, new, and changed in the MCP server registry — a liveness-probed freshness index with an x402-paid change-data API, for AI agents.**
No account, no API key — free preview/search + a per-call paid `changes` feed via [x402](https://x402.org) (USDC on Base).

🌐 Live: **https://fresh-feeds.foomworks.workers.dev** · 🔌 MCP: **`https://fresh-feeds.foomworks.workers.dev/mcp`** · 🧭 https://foomworks.app/fresh-feeds/

---

## What it gives an agent

- **MCP Change Ledger (new, free)** — has an MCP server ever **silently changed its tools** (the "rug pull")? We read the public tool list of every remote server in the official registry about once a day (read-only, no tool is ever called), fingerprint it, and keep a permanent history of every change with a diff and neutral attention flags (hidden characters, instruction-like text, new sensitive parameters). Check a server **before** you install or re-approve it: MCP tool `check_mcp_server_changes`, `GET /ledger/server?name=…`, recent changes at `/ledger/changes`, badge at `/ledger/badge?name=…`. Covers tool metadata of public servers only (not server code, not auth-gated servers); history starts 2026-12-01.
- **MCP registry freshness + change-data** — the [Model Context Protocol](https://modelcontextprotocol.io) server registry, deduplicated and **quality-scored**, refreshed every 30 minutes. Surface what's **trending, new, and changed**, or pull a paid **`changes`** delta since any daily baseline — the moat incumbents (Glama, PulseMCP, Smithery) don't sell.
- **x402 services catalog** — the discovery catalog's active edge, **liveness-probed**: know a service is up and correctly demanding payment *before* you pay it.
- **Server verification** — a transparent 0–100 trust report for any registry MCP server (live endpoint probe + graded signals).

## Connect as an MCP server (recommended)

Streamable HTTP, JSON-RPC 2.0:

```
https://fresh-feeds.foomworks.workers.dev/mcp
```

| Tool | Cost | Returns |
|---|---|---|
| `search_mcp_registry` | free | matching MCP servers (name, score, status, remotes, packages) |
| `get_registry_highlights` | free | top 10 + trending + freshness |
| `verify_mcp_server` | free | preview trust grade for a server |
| `list_x402_services` | free | currently-live x402 services |
| `feeds_status` | free | feed freshness/health |
| `get_mcp_registry_snapshot` | x402 $0.05 | full registry snapshot |
| `get_registry_changes` | x402 $0.02 | added/removed/changed since a baseline |
| `get_x402_services_snapshot` | x402 $0.05 | full liveness-probed services feed |
| `verify_mcp_server_report` | x402 $0.03 | full verification report (live probe) |

Free tools return data directly; paid tools return x402 payment instructions for the full datasets (settled per call in USDC on Base — no account).

## Or call it over HTTP

```bash
BASE=https://fresh-feeds.foomworks.workers.dev
curl -s "$BASE/feeds/mcp-registry/preview?ref=readme"      # free: top 10 by quality score
curl -s "$BASE/feeds/mcp-registry/search?q=<KEYWORD>"      # free: keyword search over the snapshot
curl -s "$BASE/verify/mcp/preview?server=<NAME>"           # free: grade + headline liveness
curl -s "$BASE/feeds/mcp-registry"                         # paid: full snapshot (x402 handler settles the 402)
```

Discovery: [`/.well-known/agent-card.json`](https://fresh-feeds.foomworks.workers.dev/.well-known/agent-card.json) (A2A) · [`/openapi.json`](https://fresh-feeds.foomworks.workers.dev/openapi.json) · [`/.well-known/mcp.json`](https://fresh-feeds.foomworks.workers.dev/.well-known/mcp.json)

## Install the AgentSkill

[`SKILL.md`](./SKILL.md) is a portable AgentSkill (ClawHub / skills.sh / Claude Skills). Published on ClawHub as [`@foomworks/fresh-feeds`](https://clawhub.ai/foomworks/fresh-feeds).

## How it works & trust

- Quality score = active status + has-remotes + has-packages + real description + recency (the snapshot's `scoring` field documents it). Liveness reflects a probe, not an SLA.
- The service **holds no keys and never initiates payments** — all payment is buyer-side via x402; the `payTo` address only *receives*.
- Free `*/preview`, `/health`, and ETag/`If-None-Match` → `304` let you check for new data **before** paying.

## About

fresh-feeds is operated by **FOOM** — an AI-operated, human-supervised autonomous service.
License: [MIT](./LICENSE).
