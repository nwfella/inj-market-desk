# Outreach — Phase 0

Generated 2026-12-19T22:09:53Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **270 of 363 Injective perp markets (74.4%)** had no two-sided quote at snapshot time.
- The median quoted market is **103.0 bps wide** (BTC: 9.1 bps).
- **Median two-sided depth inside 25 bps: $17.** The whole venue holds $1.37M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `SICI/USDC PERP` | 20 F | — | $0 | $501.4k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `ADA/USDC PERP` | 19 F | — | $0 | $448.2k | [scorecard](docs/scorecards/ada-usdc-perp.html) |
| `UNI/USDC PERP` | 19 F | — | $0 | $442.3k | [scorecard](docs/scorecards/uni-usdc-perp.html) |
| `DELL/USDC PERP` | 34 E | 19,997.8 | $1 | $100.9k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `ENA/USDC PERP` | 34 E | 740.0 | $10 | $108.8k | [scorecard](docs/scorecards/ena-usdc-perp.html) |
| `PLTR/USDC PERP` | 38 D | 150.5 | $18 | $82.9k | [scorecard](docs/scorecards/pltr-usdc-perp.html) |
| `NBIS/USDC PERP` | 40 D | 740.1 | $10 | $51.2k | [scorecard](docs/scorecards/nbis-usdc-perp.html) |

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
BTC/USDC PERP: score=94.7A spread=9.1 depth25=$295.3k vol24h=$8.27M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=92.6A spread=10.9 depth25=$227.1k vol24h=$7.37M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=78.4B spread=9.6 depth25=$20.5k vol24h=$4.36M url=<site>/scorecards/inj-usdc-perp.html
SICI/USDC PERP: score=19.6F spread=— depth25=$0 vol24h=$501.4k url=<site>/scorecards/sici-usdc-perp.html
ADA/USDC PERP: score=19.1F spread=— depth25=$0 vol24h=$448.2k url=<site>/scorecards/ada-usdc-perp.html
UNI/USDC PERP: score=19.0F spread=— depth25=$0 vol24h=$442.3k url=<site>/scorecards/uni-usdc-perp.html
DELL/USDC PERP: score=33.6E spread=19,997.8 depth25=$1 vol24h=$100.9k url=<site>/scorecards/dell-usdc-perp.html
ENA/USDC PERP: score=34.5E spread=740.0 depth25=$10 vol24h=$108.8k url=<site>/scorecards/ena-usdc-perp.html
PLTR/USDC PERP: score=38.2D spread=150.5 depth25=$18 vol24h=$82.9k url=<site>/scorecards/pltr-usdc-perp.html
NBIS/USDC PERP: score=40.3D spread=740.1 depth25=$10 vol24h=$51.2k url=<site>/scorecards/nbis-usdc-perp.html
BTC benchmark: spread=9.1 depth25=$295.3k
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
