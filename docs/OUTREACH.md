# Outreach — Phase 0

Generated 2026-12-01T11:51:41Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **317 of 363 Injective perp markets (87.3%)** had no two-sided quote at snapshot time.
- The median quoted market is **60.4 bps wide** (BTC: 9.2 bps).
- **Median two-sided depth inside 25 bps: $17.2k.** The whole venue holds $1.27M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDNOK/USDC PERP` | 23 E | — | $0 | $958.4k | [scorecard](docs/scorecards/usdnok-usdc-perp.html) |
| `INTC/USDC PERP` | 20 E | — | $0 | $583.5k | [scorecard](docs/scorecards/intc-usdc-perp.html) |
| `USTECH/USDC PERP` | 20 E | — | $0 | $582.4k | [scorecard](docs/scorecards/ustech-usdc-perp.html) |
| `EURUSD/USDC PERP` | 40 D | 19,999.6 | $100 | $371.8k | [scorecard](docs/scorecards/eurusd-usdc-perp.html) |
| `XAG/USDC PERP` | 41 D | 19,999.1 | $18 | $550.0k | [scorecard](docs/scorecards/xag-usdc-perp.html) |
| `FLOKI/USDC PERP` | 44 D | 739.9 | $11 | $166.8k | [scorecard](docs/scorecards/floki-usdc-perp.html) |
| `MU/USDC PERP` | 45 D | 19,999.4 | $10 | $546.3k | [scorecard](docs/scorecards/mu-usdc-perp.html) |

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
BTC/USDC PERP: score=85.9A spread=9.2 depth25=$141.1k vol24h=$1.32M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=84.8A spread=28.7 depth25=$151.3k vol24h=$1.36M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=64.3C spread=7.5 depth25=$2 vol24h=$1.94M url=<site>/scorecards/inj-usdc-perp.html
USDNOK/USDC PERP: score=22.9E spread=— depth25=$0 vol24h=$958.4k url=<site>/scorecards/usdnok-usdc-perp.html
INTC/USDC PERP: score=20.4E spread=— depth25=$0 vol24h=$583.5k url=<site>/scorecards/intc-usdc-perp.html
USTECH/USDC PERP: score=20.4E spread=— depth25=$0 vol24h=$582.4k url=<site>/scorecards/ustech-usdc-perp.html
EURUSD/USDC PERP: score=40.1D spread=19,999.6 depth25=$100 vol24h=$371.8k url=<site>/scorecards/eurusd-usdc-perp.html
XAG/USDC PERP: score=41.1D spread=19,999.1 depth25=$18 vol24h=$550.0k url=<site>/scorecards/xag-usdc-perp.html
FLOKI/USDC PERP: score=43.8D spread=739.9 depth25=$11 vol24h=$166.8k url=<site>/scorecards/floki-usdc-perp.html
MU/USDC PERP: score=45.0D spread=19,999.4 depth25=$10 vol24h=$546.3k url=<site>/scorecards/mu-usdc-perp.html
BTC benchmark: spread=9.2 depth25=$141.1k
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
