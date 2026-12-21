# Outreach — Phase 0

Generated 2026-12-21T18:58:06Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **271 of 363 Injective perp markets (74.7%)** had no two-sided quote at snapshot time.
- The median quoted market is **64.6 bps wide** (BTC: 7.4 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.52M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 23 E | — | $0 | $1.09M | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `ADA/USDC PERP` | 19 F | — | $0 | $478.6k | [scorecard](docs/scorecards/ada-usdc-perp.html) |
| `NZDUSD/USDC PERP` | 19 F | — | $0 | $411.3k | [scorecard](docs/scorecards/nzdusd-usdc-perp.html) |
| `GME/USDC PERP` | 33 E | 1,272.2 | $10 | $122.5k | [scorecard](docs/scorecards/gme-usdc-perp.html) |
| `MRNA/USDC PERP` | 34 E | 1,272.4 | $11 | $158.1k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `ANT/USDC PERP` | 37 D | 2,611.8 | $111 | $146.9k | [scorecard](docs/scorecards/ant-usdc-perp.html) |
| `LUNC/USDC PERP` | 40 D | 1,272.3 | $10 | $50.1k | [scorecard](docs/scorecards/lunc-usdc-perp.html) |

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
BTC/USDC PERP: score=94.9A spread=7.4 depth25=$299.0k vol24h=$8.30M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=92.9A spread=9.5 depth25=$231.6k vol24h=$7.23M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=88.8A spread=24.5 depth25=$99.9k vol24h=$4.26M url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=23.1E spread=— depth25=$0 vol24h=$1.09M url=<site>/scorecards/usdhkd-usdc-perp.html
ADA/USDC PERP: score=19.4F spread=— depth25=$0 vol24h=$478.6k url=<site>/scorecards/ada-usdc-perp.html
NZDUSD/USDC PERP: score=18.6F spread=— depth25=$0 vol24h=$411.3k url=<site>/scorecards/nzdusd-usdc-perp.html
GME/USDC PERP: score=33.4E spread=1,272.2 depth25=$10 vol24h=$122.5k url=<site>/scorecards/gme-usdc-perp.html
MRNA/USDC PERP: score=34.2E spread=1,272.4 depth25=$11 vol24h=$158.1k url=<site>/scorecards/mrna-usdc-perp.html
ANT/USDC PERP: score=36.6D spread=2,611.8 depth25=$111 vol24h=$146.9k url=<site>/scorecards/ant-usdc-perp.html
LUNC/USDC PERP: score=40.2D spread=1,272.3 depth25=$10 vol24h=$50.1k url=<site>/scorecards/lunc-usdc-perp.html
BTC benchmark: spread=7.4 depth25=$299.0k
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
