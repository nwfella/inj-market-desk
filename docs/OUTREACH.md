# Outreach — Phase 0

Generated 2026-12-19T14:11:04Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **278 of 363 Injective perp markets (76.6%)** had no two-sided quote at snapshot time.
- The median quoted market is **63.4 bps wide** (BTC: 7.2 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.31M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `UNI/USDC PERP` | 20 E | — | $0 | $559.6k | [scorecard](docs/scorecards/uni-usdc-perp.html) |
| `ADA/USDC PERP` | 20 E | — | $0 | $546.0k | [scorecard](docs/scorecards/ada-usdc-perp.html) |
| `SKY/USDC PERP` | 20 E | — | $0 | $542.6k | [scorecard](docs/scorecards/sky-usdc-perp.html) |
| `MRNA/USDC PERP` | 31 E | 19,998.3 | $10 | $53.9k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `FLOKI/USDC PERP` | 33 E | 246.6 | $10 | $110.2k | [scorecard](docs/scorecards/floki-usdc-perp.html) |
| `GME/USDC PERP` | 40 D | 740.3 | $10 | $53.1k | [scorecard](docs/scorecards/gme-usdc-perp.html) |
| `IREN/USDC PERP` | 41 D | 740.0 | $10 | $71.5k | [scorecard](docs/scorecards/iren-usdc-perp.html) |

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
BTC/USDC PERP: score=94.8A spread=7.2 depth25=$295.3k vol24h=$9.50M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=93.7A spread=10.9 depth25=$246.8k vol24h=$7.46M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=86.3A spread=35.9 depth25=$100.2k vol24h=$4.29M url=<site>/scorecards/inj-usdc-perp.html
UNI/USDC PERP: score=20.2E spread=— depth25=$0 vol24h=$559.6k url=<site>/scorecards/uni-usdc-perp.html
ADA/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$546.0k url=<site>/scorecards/ada-usdc-perp.html
SKY/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$542.6k url=<site>/scorecards/sky-usdc-perp.html
MRNA/USDC PERP: score=30.7E spread=19,998.3 depth25=$10 vol24h=$53.9k url=<site>/scorecards/mrna-usdc-perp.html
FLOKI/USDC PERP: score=33.0E spread=246.6 depth25=$10 vol24h=$110.2k url=<site>/scorecards/floki-usdc-perp.html
GME/USDC PERP: score=40.4D spread=740.3 depth25=$10 vol24h=$53.1k url=<site>/scorecards/gme-usdc-perp.html
IREN/USDC PERP: score=41.4D spread=740.0 depth25=$10 vol24h=$71.5k url=<site>/scorecards/iren-usdc-perp.html
BTC benchmark: spread=7.2 depth25=$295.3k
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
