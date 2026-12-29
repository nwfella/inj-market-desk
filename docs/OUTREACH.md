# Outreach — Phase 0

Generated 2026-12-29T23:38:54Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **269 of 363 Injective perp markets (74.1%)** had no two-sided quote at snapshot time.
- The median quoted market is **107.1 bps wide** (BTC: 5.2 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.18M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDNOK/USDC PERP` | 23 E | — | $0 | $930.7k | [scorecard](docs/scorecards/usdnok-usdc-perp.html) |
| `SNOW/USDC PERP` | 15 F | — | $0 | $201.3k | [scorecard](docs/scorecards/snow-usdc-perp.html) |
| `GBPUSD/USDC PERP` | 15 F | — | $0 | $198.9k | [scorecard](docs/scorecards/gbpusd-usdc-perp.html) |
| `GRASS/USDC PERP` | 31 E | 996.3 | $10 | $57.4k | [scorecard](docs/scorecards/grass-usdc-perp.html) |
| `MRNA/USDC PERP` | 32 E | 19,998.4 | $10 | $78.1k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `INTC/USDC PERP` | 33 E | 19,986.1 | $1 | $90.1k | [scorecard](docs/scorecards/intc-usdc-perp.html) |
| `TRX/USDC PERP` | 34 E | 1,272.0 | $10 | $56.7k | [scorecard](docs/scorecards/trx-usdc-perp.html) |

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
BTC/USDC PERP: score=95.5A spread=5.2 depth25=$324.0k vol24h=$2.49M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=92.4A spread=5.8 depth25=$139.5k vol24h=$3.36M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=85.0A spread=39.8 depth25=$80.2k vol24h=$1.44M url=<site>/scorecards/inj-usdc-perp.html
USDNOK/USDC PERP: score=22.7E spread=— depth25=$0 vol24h=$930.7k url=<site>/scorecards/usdnok-usdc-perp.html
SNOW/USDC PERP: score=15.0F spread=— depth25=$0 vol24h=$201.3k url=<site>/scorecards/snow-usdc-perp.html
GBPUSD/USDC PERP: score=15.0F spread=— depth25=$0 vol24h=$198.9k url=<site>/scorecards/gbpusd-usdc-perp.html
GRASS/USDC PERP: score=30.9E spread=996.3 depth25=$10 vol24h=$57.4k url=<site>/scorecards/grass-usdc-perp.html
MRNA/USDC PERP: score=31.9E spread=19,998.4 depth25=$10 vol24h=$78.1k url=<site>/scorecards/mrna-usdc-perp.html
INTC/USDC PERP: score=33.2E spread=19,986.1 depth25=$1 vol24h=$90.1k url=<site>/scorecards/intc-usdc-perp.html
TRX/USDC PERP: score=33.5E spread=1,272.0 depth25=$10 vol24h=$56.7k url=<site>/scorecards/trx-usdc-perp.html
BTC benchmark: spread=5.2 depth25=$324.0k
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
