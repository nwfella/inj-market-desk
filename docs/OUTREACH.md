# Outreach — Phase 0

Generated 2026-12-22T21:58:06Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **276 of 363 Injective perp markets (76.0%)** had no two-sided quote at snapshot time.
- The median quoted market is **70.1 bps wide** (BTC: 10.0 bps).
- **Median two-sided depth inside 25 bps: $14.** The whole venue holds $1.40M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDNOK/USDC PERP` | 21 E | — | $0 | $705.5k | [scorecard](docs/scorecards/usdnok-usdc-perp.html) |
| `XAG/USDC PERP` | 18 F | — | $0 | $338.1k | [scorecard](docs/scorecards/xag-usdc-perp.html) |
| `ALGO/USDC PERP` | 16 F | — | $0 | $266.0k | [scorecard](docs/scorecards/algo-usdc-perp.html) |
| `NATGAS/USDC PERP` | 31 E | 1,260.0 | $10 | $65.9k | [scorecard](docs/scorecards/natgas-usdc-perp.html) |
| `EGLD/USDC PERP` | 34 E | 1,272.0 | $10 | $144.4k | [scorecard](docs/scorecards/egld-usdc-perp.html) |
| `FIL/USDC PERP` | 35 E | 1,271.9 | $10 | $197.7k | [scorecard](docs/scorecards/fil-usdc-perp.html) |
| `MRNA/USDC PERP` | 35 D | 19,998.4 | $10 | $226.2k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |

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
BTC/USDC PERP: score=94.6A spread=10.0 depth25=$298.7k vol24h=$8.38M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=93.0A spread=18.1 depth25=$274.8k vol24h=$6.34M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=88.3A spread=33.1 depth25=$120.4k vol24h=$4.29M url=<site>/scorecards/inj-usdc-perp.html
USDNOK/USDC PERP: score=21.3E spread=— depth25=$0 vol24h=$705.5k url=<site>/scorecards/usdnok-usdc-perp.html
XAG/USDC PERP: score=17.6F spread=— depth25=$0 vol24h=$338.1k url=<site>/scorecards/xag-usdc-perp.html
ALGO/USDC PERP: score=16.4F spread=— depth25=$0 vol24h=$266.0k url=<site>/scorecards/algo-usdc-perp.html
NATGAS/USDC PERP: score=31.3E spread=1,260.0 depth25=$10 vol24h=$65.9k url=<site>/scorecards/natgas-usdc-perp.html
EGLD/USDC PERP: score=33.9E spread=1,272.0 depth25=$10 vol24h=$144.4k url=<site>/scorecards/egld-usdc-perp.html
FIL/USDC PERP: score=34.9E spread=1,271.9 depth25=$10 vol24h=$197.7k url=<site>/scorecards/fil-usdc-perp.html
MRNA/USDC PERP: score=35.3D spread=19,998.4 depth25=$10 vol24h=$226.2k url=<site>/scorecards/mrna-usdc-perp.html
BTC benchmark: spread=10.0 depth25=$298.7k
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
