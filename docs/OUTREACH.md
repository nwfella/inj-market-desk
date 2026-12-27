# Outreach — Phase 0

Generated 2026-12-27T14:38:27Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **313 of 363 Injective perp markets (86.2%)** had no two-sided quote at snapshot time.
- The median quoted market is **55.6 bps wide** (BTC: 8.4 bps).
- **Median two-sided depth inside 25 bps: $14.8k.** The whole venue holds $1.48M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `XAU/USDC PERP` | 21 E | — | $0 | $627.9k | [scorecard](docs/scorecards/xau-usdc-perp.html) |
| `USDHKD/USDC PERP` | 20 E | — | $0 | $541.7k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `ENA/USDC PERP` | 16 F | — | $0 | $242.1k | [scorecard](docs/scorecards/ena-usdc-perp.html) |
| `MSFT/USDC PERP` | 45 D | 148.2 | $4.1k | $71.1k | [scorecard](docs/scorecards/msft-usdc-perp.html) |
| `XAG/USDC PERP` | 51 C | 88.6 | $18 | $306.2k | [scorecard](docs/scorecards/xag-usdc-perp.html) |
| `JTO/USDC PERP` | 52 C | 61.2 | $50 | $112.5k | [scorecard](docs/scorecards/jto-usdc-perp.html) |
| `EGLD/USDC PERP` | 52 C | 54.1 | $50 | $111.6k | [scorecard](docs/scorecards/egld-usdc-perp.html) |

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
BTC/USDC PERP: score=94.4A spread=8.4 depth25=$304.5k vol24h=$8.53M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=93.3A spread=15.0 depth25=$253.1k vol24h=$7.08M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=86.1A spread=26.4 depth25=$85.2k vol24h=$4.37M url=<site>/scorecards/inj-usdc-perp.html
XAU/USDC PERP: score=20.7E spread=— depth25=$0 vol24h=$627.9k url=<site>/scorecards/xau-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$541.7k url=<site>/scorecards/usdhkd-usdc-perp.html
ENA/USDC PERP: score=16.0F spread=— depth25=$0 vol24h=$242.1k url=<site>/scorecards/ena-usdc-perp.html
MSFT/USDC PERP: score=44.6D spread=148.2 depth25=$4.1k vol24h=$71.1k url=<site>/scorecards/msft-usdc-perp.html
XAG/USDC PERP: score=50.6C spread=88.6 depth25=$18 vol24h=$306.2k url=<site>/scorecards/xag-usdc-perp.html
JTO/USDC PERP: score=52.0C spread=61.2 depth25=$50 vol24h=$112.5k url=<site>/scorecards/jto-usdc-perp.html
EGLD/USDC PERP: score=52.1C spread=54.1 depth25=$50 vol24h=$111.6k url=<site>/scorecards/egld-usdc-perp.html
BTC benchmark: spread=8.4 depth25=$304.5k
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
