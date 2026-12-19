# Outreach — Phase 0

Generated 2026-12-19T07:55:21Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **276 of 363 Injective perp markets (76.0%)** had no two-sided quote at snapshot time.
- The median quoted market is **60.1 bps wide** (BTC: 10.8 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.33M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `UNI/USDC PERP` | 21 E | — | $0 | $617.8k | [scorecard](docs/scorecards/uni-usdc-perp.html) |
| `ADA/USDC PERP` | 20 E | — | $0 | $553.3k | [scorecard](docs/scorecards/ada-usdc-perp.html) |
| `SKY/USDC PERP` | 20 E | — | $0 | $552.9k | [scorecard](docs/scorecards/sky-usdc-perp.html) |
| `GME/USDC PERP` | 32 E | 740.3 | $10 | $79.8k | [scorecard](docs/scorecards/gme-usdc-perp.html) |
| `MRNA/USDC PERP` | 32 E | 19,998.3 | $10 | $87.5k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `EURUSD/USDC PERP` | 38 D | 19,999.6 | $18 | $242.1k | [scorecard](docs/scorecards/eurusd-usdc-perp.html) |
| `JPM/USDC PERP` | 41 D | 739.8 | $10 | $56.1k | [scorecard](docs/scorecards/jpm-usdc-perp.html) |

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
BTC/USDC PERP: score=94.4A spread=10.8 depth25=$293.5k vol24h=$9.35M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=92.8A spread=18.4 depth25=$269.9k vol24h=$6.64M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=86.8A spread=32.2 depth25=$100.2k vol24h=$1.23M url=<site>/scorecards/inj-usdc-perp.html
UNI/USDC PERP: score=20.7E spread=— depth25=$0 vol24h=$617.8k url=<site>/scorecards/uni-usdc-perp.html
ADA/USDC PERP: score=20.1E spread=— depth25=$0 vol24h=$553.3k url=<site>/scorecards/ada-usdc-perp.html
SKY/USDC PERP: score=20.1E spread=— depth25=$0 vol24h=$552.9k url=<site>/scorecards/sky-usdc-perp.html
GME/USDC PERP: score=32.1E spread=740.3 depth25=$10 vol24h=$79.8k url=<site>/scorecards/gme-usdc-perp.html
MRNA/USDC PERP: score=32.3E spread=19,998.3 depth25=$10 vol24h=$87.5k url=<site>/scorecards/mrna-usdc-perp.html
EURUSD/USDC PERP: score=38.4D spread=19,999.6 depth25=$18 vol24h=$242.1k url=<site>/scorecards/eurusd-usdc-perp.html
JPM/USDC PERP: score=40.6D spread=739.8 depth25=$10 vol24h=$56.1k url=<site>/scorecards/jpm-usdc-perp.html
BTC benchmark: spread=10.8 depth25=$293.5k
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
