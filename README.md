<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="TensorGrid: GPU prices across clouds. AI outputs, paid per call." src="assets/banner-light.png" width="720">
  </picture>
</p>

<h3 align="center">GPU prices across clouds and pay-per-output AI, paid in USDG over x402 on Robinhood Chain.</h3>

<p align="center">
  <a href="https://api.tensorgrid.run/api/v1/status">API</a> ·
  <a href="https://docs.tensorgrid.run/#mcp">MCP setup</a> ·
  <a href="https://docs.tensorgrid.run">Docs</a> ·
  <a href="https://x.com/runtensorgrid">X @runtensorgrid</a>
</p>

---

TensorGrid is a public API for two things: what GPUs cost right now across clouds, and AI outputs (images, video, speech, text) priced per output. No account is needed for x402: you ask for a price, your own wallet pays in USDG, and the output comes back with a receipt. Prepaid credits and API keys are there if you want them.

**$TGRD** contract (Robinhood Chain): [`0x9aa68a205954083361669187e79809b459658c14`](https://robinhoodchain.blockscout.com/token/0x9aa68a205954083361669187e79809b459658c14)

## What you can do

| | |
|---|---|
| **Compare GPU prices** | Weekly price ranges per GPU across clouds, plus live on-demand offers |
| **Price AI outputs** | A model catalog with exact USDG prices, price previews and quotes, no wallet needed |
| **Pay per call with x402** | `402 Payment Required` with the exact amount, then your wallet pays and you retry |
| **Check before you pay** | Spend policy and payment guard checks run before any payment is asked for |
| **Use it from an agent** | A hosted MCP server with 20 tools for Cursor, Claude, VS Code and any MCP client |

## Quickstart

```bash
# What is live right now
curl -s https://api.tensorgrid.run/api/v1/status

# H100 hourly price range across clouds
curl -s "https://api.tensorgrid.run/api/v1/gpus?q=h100&limit=1"

# Exact USDG price for one image, no wallet needed
curl -s -X POST https://api.tensorgrid.run/api/v1/price \
  -H "content-type: application/json" \
  -d '{"model":"flux-schnell","prompt":"a GPU on a desk"}'
```

Add the MCP server to Cursor (`.cursor/mcp.json`):

```json
{ "mcpServers": { "tensorgrid": { "url": "https://mcp.tensorgrid.run/mcp" } } }
```

Or to Claude Code:

```bash
claude mcp add --transport http tensorgrid https://mcp.tensorgrid.run/mcp
```

The full docs, with the OpenAPI spec and every endpoint, are at [docs.tensorgrid.run](https://docs.tensorgrid.run). The open source repository with TypeScript, curl and Python examples and the MCP client opens at launch.

## Status

| | |
|---|---|
| GPU prices, live offers, model catalog, price previews, quotes | Live |
| Spend policy checks, x402 payment requirements, on-chain payment verification | Live |
| Hosted MCP server | Live |
| Paid AI runs (USDG transfer, signed EIP-3009 payment or credits) | Live |
| Receipt hashes written on Robinhood Chain | Live |
| GPU rental | Live |
| Web app | Opens at launch |
| Examples and MCP client repository | Opens at launch |

`GET /api/v1/status` always shows the current state of each part.

## Links

- Docs: [docs.tensorgrid.run](https://docs.tensorgrid.run)
- API: [api.tensorgrid.run](https://api.tensorgrid.run/api/v1/status) and the [OpenAPI spec](https://api.tensorgrid.run/openapi.json)
- MCP: `https://mcp.tensorgrid.run/mcp`
- Code: the repository with examples and the MCP client opens at launch
- Security reports: a direct message to [@runtensorgrid](https://x.com/runtensorgrid) on X
- X: [@runtensorgrid](https://x.com/runtensorgrid)
