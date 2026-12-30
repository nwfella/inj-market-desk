# Outreach — Phase 0

Generated 2026-12-30T06:27:36Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **269 of 363 Injective perp markets (74.1%)** had no two-sided quote at snapshot time.
- The median quoted market is **114.2 bps wide** (BTC: 9.4 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $833.3k within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDNOK/USDC PERP` | 23 E | — | $0 | $1.35M | [scorecard](docs/scorecards/usdnok-usdc-perp.html) |
| `XAU/USDC PERP` | 20 E | — | $0 | $540.6k | [scorecard](docs/scorecards/xau-usdc-perp.html) |
| `USTECH/USDC PERP` | 19 F | — | $0 | $435.0k | [scorecard](docs/scorecards/ustech-usdc-perp.html) |
| `SKL/USDC PERP` | 31 E | 1,271.7 | $10 | $55.1k | [scorecard](docs/scorecards/skl-usdc-perp.html) |
| `HIMS/USDC PERP` | 32 E | 1,262.0 | $10 | $78.9k | [scorecard](docs/scorecards/hims-usdc-perp.html) |
| `NATGAS/USDC PERP` | 32 E | 1,257.7 | $10 | $87.9k | [scorecard](docs/scorecards/natgas-usdc-perp.html) |
| `POPCAT/USDC PERP` | 33 E | 1,272.2 | $10 | $119.5k | [scorecard](docs/scorecards/popcat-usdc-perp.html) |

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
BTC/USDC PERP: score=88.5A spread=9.4 depth25=$53.9k vol24h=$3.17M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=87.3A spread=10.1 depth25=$39.4k vol24h=$3.75M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=87.3A spread=33.1 depth25=$100.0k vol24h=$869.7k url=<site>/scorecards/inj-usdc-perp.html
USDNOK/USDC PERP: score=23.1E spread=— depth25=$0 vol24h=$1.35M url=<site>/scorecards/usdnok-usdc-perp.html
XAU/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$540.6k url=<site>/scorecards/xau-usdc-perp.html
USTECH/USDC PERP: score=18.9F spread=— depth25=$0 vol24h=$435.0k url=<site>/scorecards/ustech-usdc-perp.html
SKL/USDC PERP: score=31.0E spread=1,271.7 depth25=$10 vol24h=$55.1k url=<site>/scorecards/skl-usdc-perp.html
HIMS/USDC PERP: score=31.9E spread=1,262.0 depth25=$10 vol24h=$78.9k url=<site>/scorecards/hims-usdc-perp.html
NATGAS/USDC PERP: score=32.3E spread=1,257.7 depth25=$10 vol24h=$87.9k url=<site>/scorecards/natgas-usdc-perp.html
POPCAT/USDC PERP: score=33.4E spread=1,272.2 depth25=$10 vol24h=$119.5k url=<site>/scorecards/popcat-usdc-perp.html
BTC benchmark: spread=9.4 depth25=$53.9k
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
