# Iturri MCP server — verified market data for AI agents

**Hosted MCP server. No install, nothing to run — connect to `https://iturri.ai/mcp`.**

[Iturri](https://iturri.ai/) is a data library for trading-bot and AI-agent builders: verified crypto and US-equity history, leakage-safe features, and an agent-native API. Coverage is deliberately curated — 200+ liquid series (102 crypto assets at 1m/5m/15m/1h/1d, most since listing and as early as 2015; 100+ US stocks & ETFs EOD since 2016, delisted tickers included), not tens of thousands of tickers. Every candle is traceable to a SHA-256-checksummed primary source, cross-checked against a second primary venue, and shipped with a data card. Candles and derivatives are T+1 fresh (daily refresh ~10:00 UTC); funding rates extend to the current day via a lineage-tagged live tail. History you can trust, not a real-time stream.

## Why per-bar quality flags matter for agents

Free data sources silently patch gaps and restate history, and an agent has no way to know. Iturri never patches silently: every bar carries its own verdict — `verified`, `raw`, `reconciled`, `interpolated`, `disputed`, or `outage` — so an agent can filter to `verified` bars in one step, or call `validate_backtest_data` and read the coverage, flag distribution, gaps, and warnings for a range *before* trusting a backtest result. 99.8%+ of the 380M+ crypto bars carry the `verified` flag, backed by published audit numbers (BTC: 87,643 bars, 100.00% agreement with Coinbase Exchange; cross-timeframe 1m→1h audit 98.95% exact / 99.93% in-band over 2.4M hours).

## Connect

The endpoint is **streamable HTTP**: `https://iturri.ai/mcp` (JSON-RPC 2.0 over POST; `GET /mcp` returns a human/agent-readable descriptor).

### Claude Desktop

Add to `claude_desktop_config.json` (see [examples/claude_desktop_config.json](examples/claude_desktop_config.json)):

```json
{
  "mcpServers": {
    "iturri": {
      "type": "http",
      "url": "https://iturri.ai/mcp",
      "headers": { "Authorization": "Bearer <membership token — optional>" }
    }
  }
}
```

### Claude Code

```sh
claude mcp add --transport http iturri https://iturri.ai/mcp
```

### Any other MCP client

Point a streamable-HTTP MCP client at `https://iturri.ai/mcp`. Optionally send `Authorization: Bearer <membership token>`. Omit the header and paid tools return x402 quotes that payment-capable agents settle per call (x402 MCP transport, `_meta["x402/payment"]`).

Then ask the model to call `describe_catalog` (free) and go from there.

## The 22 tools

Six are free — discovery, freshness, and verdict tools that audit *your* data and backtests:

| Tool | What it does | Price |
|---|---|---|
| `describe_catalog` | Symbols, coverage, pricing, quality legend | free forever |
| `get_market_pulse` | Daily pulse: regime flips, funding extremes, spread extremes | free |
| `get_whats_new` | What the daily refresh changed vs ~7 days ago | free |
| `get_quality_receipts` | Public scoreboard: last 30 daily fresh-data audits | free |
| `audit_my_data` | Submit YOUR OHLCV bars, get an accuracy verdict vs the verified archive | free (20/day) |
| `lookahead_check` | Submit backtest signals, get an execution-feasibility verdict | free (20/day) |
| `survivorship_check` | Submit a backtest universe + window, get a survivorship-bias verdict | free (20/day) |

The metered tools (x402 per call, or free with a membership token):

| Tool | What it does | Price |
|---|---|---|
| `get_bars` | Quality-flagged OHLCV, 1m/5m/15m/1h/1d | $0.001 per 1,000 candles ($0.01 min) |
| `get_funding` | Funding settlements from listing date, same-day tail | $0.005/call |
| `get_open_interest` | Open interest — hourly since 2020, `tf=5m` since 2021 | $0.005/call |
| `get_long_short` | 5-minute top-trader & global positioning ratios | $0.005/call |
| `get_orderflow` | Taker buy/sell order-flow imbalance | $0.005/call |
| `get_funding_spread` | Hourly CEX-vs-DEX funding spread (Hyperliquid vs Binance) | $0.005/call |
| `get_context` | Market context series (Fear & Greed, VIX, DXY…) | $0.005/call |
| `get_features` | Leakage-safe feature matrices | $0.01/call |
| `get_events` | Curated events with surprise factors and measured impacts | $0.01/call |
| `get_regime_label` | Descriptive market-regime lookup for a timestamp (never a prediction) | $0.01/call |
| `get_fundamentals` | Point-in-time SEC XBRL fundamentals (80 filers, every restatement vintage) | $0.01/call |
| `get_insider` | SEC Form 4 insider transactions as filed (since 2016) | $0.01/call |
| `get_institutional` | Quarterly 13F institutional aggregates with QoQ deltas | $0.01/call |
| `validate_backtest_data` | Audits our data for a range: coverage, flags, gaps — before you trust a result | $0.01/call |
| `build_bundle` | Builds dataset/pack SKUs, returns signed URLs | priced as the SKU |

## Payments — no accounts, no API keys

- **x402 per call (agents).** Any priced tool returns an x402 v2 quote (USDC on Base). A payment-capable agent signs the authorization, retries, gets data. Gasless for the payer; settles on-chain with a receipt. Bars calls floor at $0.01; empty results are free. An agent can even buy its own membership: `POST /api/subscribe`, pay $39 via x402, receive the token — no human in the loop.
- **Membership token.** $39/month or $349/year — a bearer token that makes all metered API/MCP calls free (training-pack SKUs stay pay-per-sale). Humans: [iturri.ai/subscribe](https://iturri.ai/subscribe) (one MetaMask signature via EIP-3009). Renew by paying again — the token *is* the membership. No card, no account, no KYC.
- **`describe_catalog` is free forever** — discovery costs nothing.

## Example conversation

> **User:** Is Iturri's SOL hourly data clean enough to backtest over 2023?
>
> **Claude:** *(calls `describe_catalog` — free — confirms SOL 1h coverage; then calls `validate_backtest_data` for SOL/1h/2023-01-01→2024-01-01)*
> The quality report shows the coverage for that range, the per-flag distribution, and any gaps or warnings. If the verified share is high and there are no warnings, fetching the bars with `get_bars` and filtering to `verified` gives you an honest backtest input. I can pull the bars next — that call is priced at $0.001 per 1,000 candles.

## Links

- Site: https://iturri.ai/
- Docs: https://iturri.ai/docs
- OpenAPI spec: https://iturri.ai/openapi.json
- llms.txt: https://iturri.ai/llms.txt
- MCP tutorial: https://iturri.ai/blog/connect-trading-data-to-claude-mcp
- Sourcing & verification policy: https://iturri.ai/sourcing
- Free catalog: https://iturri.ai/api/catalog
- Contact: source@iturri.ai

---

**Hard line:** Iturri sells data and tooling only. Nothing in any dataset, feature, label, or tool is a trading signal, a prediction, or financial advice. Verified history describes the past; it promises nothing about the future.
