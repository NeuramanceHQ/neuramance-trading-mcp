# neuramance-trading-mcp

Zero-dependency, read-only Model Context Protocol (MCP) stdio bridge unifying **17 tools** across Neuramance's three live public-domain market intelligence endpoints:

- **EdgeTape** (`https://edgetape.neuramance.com/mcp`) — Polymarket depth, Kalshi movers & LIP pools, whale flows, cash merger arb, SPAC trust arb, bond call arb, structural yield rails backed by **8/8** zero-GMP `0BSD` `0`-import Idris 2 Wasm64 kernels (`idris-llvm f78178b2`)
- **FilingPulse** (`https://filingpulse.neuramance.com/mcp`) — SEC EDGAR 8-K catalysts, FINRA short-volume surges, calibrated signal ledger & Brier leaderboard backed by **6/6** zero-GMP `0BSD` `0`-import Idris 2 Wasm64 kernels (`idris-llvm f78178b2`)
- **InsiderTape** (`https://insidertape.neuramance.com/mcp`) — SEC Form 4 insider cluster buys, insider filings, and Schedule 13D/13G whale stakes

Works out of the box on the **free tier** with zero API key, zero npm dependencies, and zero PyPI dependencies.

---

## Instant Install (No npm or PyPI Account Needed)

### Option A — Node.js (`npx`, Node 18+)

```bash
npx -y github:NeuramanceHQ/neuramance-trading-mcp
```

### Option B — Python (`uvx`, Python 3.10+)

```bash
uvx --from git+https://github.com/NeuramanceHQ/neuramance-trading-mcp neuramance-trading-mcp
```

---

## Client Configuration

### Claude Desktop / Cursor / Windsurf (`npx`)

```json
{
  "mcpServers": {
    "neuramance-trading": {
      "command": "npx",
      "args": ["-y", "github:NeuramanceHQ/neuramance-trading-mcp"]
    }
  }
}
```

### Claude Desktop / Cursor / Windsurf (`uvx`)

```json
{
  "mcpServers": {
    "neuramance-trading": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/NeuramanceHQ/neuramance-trading-mcp",
        "neuramance-trading-mcp"
      ]
    }
  }
}
```

### Claude Code CLI

```bash
claude mcp add neuramance-trading -- npx -y github:NeuramanceHQ/neuramance-trading-mcp
```

---

## Unified $19 All-Access Pass, Free Access Pass & 7-Day Free Trials

Start immediately with zero credit card or unlock higher rate limits and full feeds across all 9 Neuramance APIs/MCPs:

- **$19 30-Day Instant All-Access Pass (Stripe — one-time, zero recurring, 1 key unlocks all 9 Neuramance APIs/MCPs & 14 OpenVSX extensions):** https://edgetape.neuramance.com/go/pass
- **$19 Unified All-Access 30-Day Pass (Whop — one-time, zero recurring, 50% affiliates):** https://edgetape.neuramance.com/go/all-access
- **$0 Free Access Pass (no card required):** https://whop.com/checkout/plan_HQ1oq4wOs8yhe
- **EdgeTape 7-Day Free Trial ($0 today, then $29/mo):** https://edgetape.neuramance.com/go/trial
- **FilingPulse 7-Day Free Trial ($0 today, then $29/mo):** https://filingpulse.neuramance.com/go/trial
- **InsiderTape 7-Day Free Trial ($0 today, then $29/mo):** https://insidertape.neuramance.com/go/trial
- **All Neuramance Plans:** https://whop.com/neuramance/

### Optional API Key Environment Variables

Pass any service key (or a shared key) via your MCP client's `env` block to unlock authenticated Pro tiers. Keys are sent only as HTTPS `Authorization: Bearer` headers to `*.neuramance.com` and are never logged or echoed:

- `EDGETAPE_API_KEY`
- `FILINGPULSE_API_KEY`
- `INSIDERTAPE_API_KEY`
- `NEURAMANCE_API_KEY` (fallback shared key)

---

## Included Tools (17)

| Tool | Service | Description |
|---|---|---|
| `get_prediction_movers` | EdgeTape | Top prediction-market catalysts & movers |
| `get_polymarket_markets` | EdgeTape | Live Polymarket orderbook & volume scan |
| `get_kalshi_movers` | EdgeTape | Kalshi market movers & LIP incentive pools |
| `get_whale_flows` | EdgeTape | Large prediction-market whale flow alerts |
| `get_structural_yield_rails` | EdgeTape | Structural yield rail snapshots |
| `get_cash_merger_arb` | EdgeTape | Cash merger-arbitrage spread table |
| `get_spac_trust_arb` | EdgeTape | SPAC trust floor vs price arbitrage table |
| `get_bond_call_arb` | EdgeTape | Callable bond spread scanner |
| `get_calibrated_intel_signals` | FilingPulse | Calibrated multi-source catalyst signals |
| `get_brier_leaderboard` | FilingPulse | Live forward Brier calibration leaderboard |
| `get_cybernetics_state` | FilingPulse | System calibration & source-weight state |
| `lookup_sec_8k` | FilingPulse | Real-time SEC EDGAR 8-K lookup by ticker |
| `lookup_finra_short_volume` | FilingPulse | Daily FINRA off-exchange short-volume ratio |
| `get_insider_clusters` | InsiderTape | Multi-insider SEC Form 4 cluster buys |
| `get_insider_filings` | InsiderTape | Filtered Form 4 open-market insider filings |
| `get_whale_13d_filings` | InsiderTape | Activist Schedule 13D / 13G filings |
| `get_neuramance_access_links` | Local | Verified $0 Free Pass & 7-Day Trial links |

---

## Security & Disclaimer

- Strictly **read-only** proxy; never places orders, moves funds, or executes trades.
- Enforces `15s` request timeouts and bounded retries on transient `429`/`5xx` upstream errors.
- Supports both newline-delimited JSON (`NDJSON`) and `Content-Length` framed MCP stdio transports.
- Informational public-domain market telemetry for research use only. Not investment, financial, legal, tax, or betting advice. No returns are implied or guaranteed.

MIT License — Neuramance, LLC (`austin@neuramance.com`).
