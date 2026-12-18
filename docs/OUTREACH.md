# Outreach — Phase 0

Generated 2026-12-18T06:36:03Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **275 of 363 Injective perp markets (75.8%)** had no two-sided quote at snapshot time.
- The median quoted market is **57.0 bps wide** (BTC: 51.6 bps).
- **Median two-sided depth inside 25 bps: $23.** The whole venue holds $1.08M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `SICI/USDC PERP` | 23 E | — | $0 | $1.06M | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `USDHKD/USDC PERP` | 20 E | — | $0 | $544.0k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `GBPUSD/USDC PERP` | 13 F | — | $0 | $128.8k | [scorecard](docs/scorecards/gbpusd-usdc-perp.html) |
| `COST/USDC PERP` | 31 E | 718.7 | $11 | $51.8k | [scorecard](docs/scorecards/cost-usdc-perp.html) |
| `GS/USDC PERP` | 41 D | 740.1 | $10 | $65.1k | [scorecard](docs/scorecards/gs-usdc-perp.html) |
| `MRNA/USDC PERP` | 44 D | 740.3 | $11 | $180.7k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `WLD/USDC PERP` | 51 C | 62.3 | $18 | $58.6k | [scorecard](docs/scorecards/wld-usdc-perp.html) |

## How to find who to email

The launch message is public. For a given market id, the launcher is the sender of
`MsgInstantPerpetualMarketLaunch` (or `MsgInstantExpiryFuturesMarketLaunch`). Two ways to resolve it:

1. Explorer: search the market id on `explorer.injective.network` -> market page -> "created by".
2. Indexer: `/api/explorer/v1/derivatives/markets/{market_id}` returns the market; the creating tx is in
   the exchange module events of the launch block.

Then match the address against Injective BD (they know who launched what) or the project's own
announcement. Never cold-email a generic support inbox; the scorecard is only persuasive to whoever
owns the market's liquidity.

## Fill-in values

```
BTC/USDC PERP: score=82.0A spread=51.6 depth25=$44.9k vol24h=$8.16M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=82.1A spread=50.5 depth25=$44.9k vol24h=$6.90M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=88.5A spread=11.8 depth25=$60.0k vol24h=$8.52M url=<site>/scorecards/inj-usdc-perp.html
SICI/USDC PERP: score=23.1E spread=— depth25=$0 vol24h=$1.06M url=<site>/scorecards/sici-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$544.0k url=<site>/scorecards/usdhkd-usdc-perp.html
GBPUSD/USDC PERP: score=12.8F spread=— depth25=$0 vol24h=$128.8k url=<site>/scorecards/gbpusd-usdc-perp.html
COST/USDC PERP: score=30.7E spread=718.7 depth25=$11 vol24h=$51.8k url=<site>/scorecards/cost-usdc-perp.html
GS/USDC PERP: score=41.1D spread=740.1 depth25=$10 vol24h=$65.1k url=<site>/scorecards/gs-usdc-perp.html
MRNA/USDC PERP: score=44.1D spread=740.3 depth25=$11 vol24h=$180.7k url=<site>/scorecards/mrna-usdc-perp.html
WLD/USDC PERP: score=51.2C spread=62.3 depth25=$18 vol24h=$58.6k url=<site>/scorecards/wld-usdc-perp.html
BTC benchmark: spread=51.6 depth25=$44.9k
```

## Email A — launch desk (markets with a book but broken microstructure)

Subject: {market} is quoting {spread} bps wide — one-page diagnosis attached

> Hi {first},
>
> I measured every perp market on Injective from the order book this morning — 286 of them.
> {market} came out at {score}/100: {spread} bps wide with {depth} of two-sided size inside 25 bps,
> against {volume} of 24h volume. BTC reads {btc_spread} bps and {btc_depth} in the same band.
>
> Attached is the one-pager (also here: {scorecard_url}). It lists the three specific fixes in order of
> impact — the first one is usually a maker incentive, not more marketing.
>
> If it is useful I can re-run it hourly and send you the series so you can see whether the fix landed.
> That is $750 for the audit plus the first month of monitoring, and the free version costs nothing.
>
> — {name}

## Email B — RWA / institutional integrity (markets with volume but no book)

Subject: {market} shows {volume} of 24h volume against {depth} of resting depth

> Hi {first},
>
> Injective now carries tokenized equities, FX and 130+ RWA perp markets. I publish a monthly integrity
> read on them: depth inside 25 bps, spread, book concentration (HHI), oracle source per market, and
> volume-to-depth gaps.
>
> This month {market} is the clearest example: {volume} of 24h volume, {depth} of two-sided depth and
> {spread} bps of spread. That combination is worth understanding before anyone quotes it to a client.
>
> The free page is here: {site_url}. The paid tier is the per-market series plus the underlying JSON
> ({price}/mo), and bespoke diligence reports are {bespoke}.
>
> — {name}

## Rules

- Send 8 emails, not 80. Track replies in a sheet; the Phase 0 gate is **2 replies**.
- Attach the scorecard HTML (it prints to a clean one-page PDF from the browser).
- Never claim manipulation. State what the book shows, with the timestamp, and let the reader conclude.
- Re-snapshot before every send — a stale spread in an email about freshness kills the pitch.
