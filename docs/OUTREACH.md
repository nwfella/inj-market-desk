# Outreach — Phase 0

Generated 2026-12-22T08:54:18Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **280 of 363 Injective perp markets (77.1%)** had no two-sided quote at snapshot time.
- The median quoted market is **70.2 bps wide** (BTC: 10.6 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.31M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDSEK/USDC PERP` | 23 E | — | $0 | $959.5k | [scorecard](docs/scorecards/usdsek-usdc-perp.html) |
| `MU/USDC PERP` | 18 F | — | $0 | $325.4k | [scorecard](docs/scorecards/mu-usdc-perp.html) |
| `AVGO/USDC PERP` | 17 F | — | $0 | $296.5k | [scorecard](docs/scorecards/avgo-usdc-perp.html) |
| `NBIS/USDC PERP` | 31 E | 1,271.2 | $10 | $52.7k | [scorecard](docs/scorecards/nbis-usdc-perp.html) |
| `CRWD/USDC PERP` | 31 E | 1,254.9 | $10 | $56.8k | [scorecard](docs/scorecards/crwd-usdc-perp.html) |
| `SHAZ/USDC PERP` | 32 E | 392.0 | $10 | $84.3k | [scorecard](docs/scorecards/shaz-usdc-perp.html) |
| `IO/USDC PERP` | 33 E | 1,223.7 | $10 | $98.0k | [scorecard](docs/scorecards/io-usdc-perp.html) |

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
BTC/USDC PERP: score=94.5A spread=10.6 depth25=$299.0k vol24h=$3.67M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=89.4A spread=16.3 depth25=$131.5k vol24h=$2.38M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=64.1C spread=0.20 depth25=$1.0k vol24h=$697.7k url=<site>/scorecards/inj-usdc-perp.html
USDSEK/USDC PERP: score=22.9E spread=— depth25=$0 vol24h=$959.5k url=<site>/scorecards/usdsek-usdc-perp.html
MU/USDC PERP: score=17.5F spread=— depth25=$0 vol24h=$325.4k url=<site>/scorecards/mu-usdc-perp.html
AVGO/USDC PERP: score=17.0F spread=— depth25=$0 vol24h=$296.5k url=<site>/scorecards/avgo-usdc-perp.html
NBIS/USDC PERP: score=30.6E spread=1,271.2 depth25=$10 vol24h=$52.7k url=<site>/scorecards/nbis-usdc-perp.html
CRWD/USDC PERP: score=30.8E spread=1,254.9 depth25=$10 vol24h=$56.8k url=<site>/scorecards/crwd-usdc-perp.html
SHAZ/USDC PERP: score=32.3E spread=392.0 depth25=$10 vol24h=$84.3k url=<site>/scorecards/shaz-usdc-perp.html
IO/USDC PERP: score=32.6E spread=1,223.7 depth25=$10 vol24h=$98.0k url=<site>/scorecards/io-usdc-perp.html
BTC benchmark: spread=10.6 depth25=$299.0k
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
