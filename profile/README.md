<h1 align="center">Memecoin API</h1>

<p align="center"><b>88 read-only endpoints for Solana, pump.fun &amp; 80+ chains — plus hosted &amp; stdio MCP for Claude, Cursor &amp; Windsurf.</b><br>
New launches, bonding curves, graduations, holders, bundles, snipers, dev history, rug/honeypot checks, wallet PnL, trending coins &amp; perps.</p>

<p align="center">
  <a href="https://memecoinapi.com"><b>memecoinapi.com</b></a> &middot;
  <a href="https://memecoinapi.com/keys"><b>Get an API key &rarr;</b></a> &middot;
  <a href="https://api.memecoinapi.com/openapi.json"><b>OpenAPI 3.0 Spec</b></a> &middot;
  <a href="https://github.com/blixtrade"><b>All 45+ Open-Source Tools (@blixtrade) &rarr;</b></a>
</p>

---

### Official SDKs &amp; MCP Servers (maintained in [@blixtrade](https://github.com/blixtrade))

| Package | Install | What it does |
|---|---|---|
| [**@blixtrade/memecoin-api**](https://github.com/blixtrade/memecoin-api) | `npm install @blixtrade/memecoin-api` | Zero-dependency JavaScript/TypeScript SDK for all 88 endpoints + live WebSocket stream. |
| [**memecoin-api (Python)**](https://github.com/blixtrade/memecoin-api-python) | `pip install memecoin-api` | Python stdlib-only SDK for all 88 endpoints (pandas/Jupyter/bots). |
| [**memecoin-mcp-server**](https://github.com/blixtrade/memecoin-mcp-server) | `npx -y memecoin-mcp-server` | Full MCP server for Claude Desktop, Cursor &amp; Windsurf (hosted at `https://api.memecoinapi.com/mcp` or local stdio). |
| [**pumpfun-api**](https://github.com/blixtrade/pumpfun-api) | `npm install pumpfun-api` | Focused pump.fun SDK: launches, curves, graduations, dev history, bundles &amp; stream. |
| [**multichain-rug-checker**](https://github.com/blixtrade/multichain-rug-checker) | `npx -y github:blixtrade/multichain-rug-checker` | Zero-API-key 16-chain rug pull &amp; honeypot scanner + MCP server. |

### Live Zero-Key Endpoints

- **Upstream status:** `GET https://api.memecoinapi.com/v1/crypto/status`
- **OpenAPI schema:** `GET https://api.memecoinapi.com/openapi.json`
- **Hosted MCP:** `https://api.memecoinapi.com/mcp`

---

All open-source CLIs, multi-chain rug checkers, Hyperliquid tools, wallet trackers, and community contributions live at **[github.com/blixtrade](https://github.com/blixtrade)** and **[blixtrade.github.io](https://blixtrade.github.io)**.
