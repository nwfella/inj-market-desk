# Outreach — Phase 0

Generated 2026-12-17T16:35:31Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **306 of 363 Injective perp markets (84.3%)** had no two-sided quote at snapshot time.
- The median quoted market is **52.6 bps wide** (BTC: 50.0 bps).
- **Median two-sided depth inside 25 bps: $5.2k.** The whole venue holds $965.0k within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `MU/USDC PERP` | 20 E | — | $0 | $590.1k | [scorecard](docs/scorecards/mu-usdc-perp.html) |
| `AVGO/USDC PERP` | 20 E | — | $0 | $562.6k | [scorecard](docs/scorecards/avgo-usdc-perp.html) |
| `USDHKD/USDC PERP` | 20 E | — | $0 | $544.2k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `MRNA/USDC PERP` | 37 D | 740.3 | $10 | $213.0k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `INTC/USDC PERP` | 37 D | 19,986.2 | $1 | $411.9k | [scorecard](docs/scorecards/intc-usdc-perp.html) |
| `DELL/USDC PERP` | 39 D | 19,997.7 | $1 | $519.2k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `GME/USDC PERP` | 49 D | 71.5 | $18 | $106.8k | [scorecard](docs/scorecards/gme-usdc-perp.html) |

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
BTC/USDC PERP: score=82.5A spread=50.0 depth25=$49.3k vol24h=$8.43M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=83.4A spread=43.0 depth25=$49.3k vol24h=$7.09M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=82.9A spread=24.2 depth25=$24.4k vol24h=$4.32M url=<site>/scorecards/inj-usdc-perp.html
MU/USDC PERP: score=20.4E spread=— depth25=$0 vol24h=$590.1k url=<site>/scorecards/mu-usdc-perp.html
AVGO/USDC PERP: score=20.2E spread=— depth25=$0 vol24h=$562.6k url=<site>/scorecards/avgo-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$544.2k url=<site>/scorecards/usdhkd-usdc-perp.html
MRNA/USDC PERP: score=36.7D spread=740.3 depth25=$10 vol24h=$213.0k url=<site>/scorecards/mrna-usdc-perp.html
INTC/USDC PERP: score=37.1D spread=19,986.2 depth25=$1 vol24h=$411.9k url=<site>/scorecards/intc-usdc-perp.html
DELL/USDC PERP: score=38.9D spread=19,997.7 depth25=$1 vol24h=$519.2k url=<site>/scorecards/dell-usdc-perp.html
GME/USDC PERP: score=49.4D spread=71.5 depth25=$18 vol24h=$106.8k url=<site>/scorecards/gme-usdc-perp.html
BTC benchmark: spread=50.0 depth25=$49.3k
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
