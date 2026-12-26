<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="TensorGrid: GPU prices across clouds. AI outputs, paid per call." src="assets/banner-light.png" width="720">
  </picture>
</p>

<p align="center">
  <a href="https://api.tensorgrid.run/api/v1/status">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.tensorgrid.run/api/v1/badges/telemetry.svg?theme=dark">
      <img alt="TensorGrid live status" src="https://api.tensorgrid.run/api/v1/badges/telemetry.svg?theme=light">
    </picture>
  </a>
</p>

<h3 align="center">Multi-cloud GPU price comparison and rental, pay-per-output AI and QPU jobs, paid in USDG on Robinhood Chain.</h3>

<p align="center">
  <a href="https://tensorgrid.run">Website</a> ·
  <a href="https://app.tensorgrid.run">Web app</a> ·
  <a href="https://docs.tensorgrid.run">Docs</a> ·
  <a href="https://tensorgrid.run/changelog">Changelog</a> ·
  <a href="https://github.com/runtensorgrid/tensorgrid">Code</a> ·
  <a href="https://x.com/runtensorgrid">X @runtensorgrid</a>
</p>

---

TensorGrid brings GPU compute, AI outputs and quantum jobs together behind one API, one web app and one hosted MCP server. Compare GPU prices across clouds, rent a GPU, CPU machine or prepaid GPU hours, or pay for an AI output (images, video, speech, text, 3D) or a QPU job priced per output. Payments run in USDG, the dollar stablecoin, on Robinhood Chain (chain 4663). Over the [x402](https://x402.org) HTTP payment protocol, your own wallet pays directly: you ask for a price, your wallet signs the payment, and the result comes back with a receipt. Prepaid credits and API keys are also available after a one-time wallet sign-in. Every path runs the same spend cap and 2-of-3 policy checks, and every paid job gets a receipt.

## Contracts on Robinhood Chain

| | |
|---|---|
| **$TGRD** token | [`0x9aa68a205954083361669187e79809b459658c14`](https://robinhoodchain.blockscout.com/token/0x9aa68a205954083361669187e79809b459658c14) |

## What you can do

| | |
|---|---|
| **Compare GPU prices** | Weekly price ranges per GPU across clouds, plus live on-demand offers with our USDG price per hour |
| **Rent GPUs** | Rent a GPU from credits or with a one-off USDG payment, billed per second once the GPU is ready |
| **CPU machines** | Rent CPU machines, billed per second, in the [web app](https://app.tensorgrid.run/gpus/cpu) |
| **Book ahead** | Book a GPU or CPU machine for a later start in the [web app](https://app.tensorgrid.run/gpus/book) |
| **Hourbox** | Prepaid GPU time as the HBOX token on Robinhood Chain, bought with credits or x402 and redeemed for a GPU or credits |
| **Pay-per-output AI** | Images, video, speech, text and 3D from our model catalog, each with an exact USDG price shown before you pay |
| **QPU jobs** | Quantum jobs on IBM Quantum hardware through QGrid, with a quote before you pay and the device named on the receipt |
| **Check before you pay** | Spend cap and 2-of-3 policy checks run before any payment is asked for |
| **Wallet Spend Guard** | Optional per-wallet 1h and 24h USDG limits, per-run cap, concurrency limit, category allowlist and instant pause in the [web app](https://app.tensorgrid.run) |
| **Verify receipts** | Every paid job's receipt hash is anchored on Robinhood Chain, with an explorer link in the receipt |
| **Use it from an agent** | A hosted MCP server (60 tools) for Cursor, Claude, VS Code and any MCP client |

## Ways to pay

| | |
|---|---|
| **USDG over x402** | Direct wallet payment: the API answers `402 Payment Required` with the exact amount, your wallet signs, and you retry |
| **Prepaid credits** | Sign in with your wallet, add USDG as credits, and call the API with an API key |
| **Pay with $TGRD** | Buy credits with $TGRD, or pay one x402 job with $TGRD, at 10% off compute |
| **Raeto Settle integration** | Pay a Raeto Settle invoice from Stock Tokens or WETH, then claim it once for credits |
| **FLOPX Strike integration** | A standing GPU order paid from credits, filled at the live lowest offer at or under your max |

## For developers

Current release: v0.23.4 (26 Dec 2026).

The open-source repository [runtensorgrid/tensorgrid](https://github.com/runtensorgrid/tensorgrid) has the MCP server, examples in TypeScript, curl and Python, docs and the OpenAPI spec.

npm packages:

- [`tensorgrid`](https://www.npmjs.com/package/tensorgrid)
- [`tensorgrid-mcp`](https://www.npmjs.com/package/tensorgrid-mcp)
- [`@tensorgrid/mcp`](https://www.npmjs.com/package/@tensorgrid/mcp)

Add the hosted MCP server to Cursor (`.cursor/mcp.json`):

```json
{ "mcpServers": { "tensorgrid": { "url": "https://mcp.tensorgrid.run/mcp" } } }
```

Or to Claude Code:

```bash
claude mcp add --transport http tensorgrid https://mcp.tensorgrid.run/mcp
```

Quick checks:

```bash
# What is live right now
curl -s https://api.tensorgrid.run/api/v1/status

# H100 hourly price range across clouds
curl -s "https://api.tensorgrid.run/api/v1/gpus?q=h100&limit=1"

# Exact USDG price for one image
curl -s -X POST https://api.tensorgrid.run/api/v1/price \
  -H "content-type: application/json" \
  -d '{"model":"flux-schnell","prompt":"a GPU on a desk"}'
```

## Listings

- Glama: [glama.ai/mcp/connectors/run.tensorgrid/mcp](https://glama.ai/mcp/connectors/run.tensorgrid/mcp)
- ClawHub: [clawhub.ai/runtensorgrid/skills/tensorgrid](https://clawhub.ai/runtensorgrid/skills/tensorgrid)
- LobeHub: [lobehub.com/mcp/tensorgrid](https://lobehub.com/mcp/tensorgrid)
- Official MCP Registry: `run.tensorgrid/mcp`

## Links

- Website: [tensorgrid.run](https://tensorgrid.run)
- Web app: [app.tensorgrid.run](https://app.tensorgrid.run)
- Docs: [docs.tensorgrid.run](https://docs.tensorgrid.run)
- Changelog: [tensorgrid.run/changelog](https://tensorgrid.run/changelog)
- Code: [github.com/runtensorgrid/tensorgrid](https://github.com/runtensorgrid/tensorgrid)
- API status: [api.tensorgrid.run/api/v1/status](https://api.tensorgrid.run/api/v1/status) and the [OpenAPI spec](https://api.tensorgrid.run/openapi.json)
- Status page: [status.tensorgrid.run](https://status.tensorgrid.run)
- Hosted MCP: `https://mcp.tensorgrid.run/mcp`
- Security reports: a direct message to [@runtensorgrid](https://x.com/runtensorgrid) on X
- X: [@runtensorgrid](https://x.com/runtensorgrid)
