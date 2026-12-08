# Outreach — Phase 0

Generated 2026-12-08T20:27:48Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **296 of 363 Injective perp markets (81.5%)** had no two-sided quote at snapshot time.
- The median quoted market is **64.8 bps wide** (BTC: 9.0 bps).
- **Median two-sided depth inside 25 bps: $8.1k.** The whole venue holds $1.49M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `XAU/USDC PERP` | 21 E | — | $0 | $669.1k | [scorecard](docs/scorecards/xau-usdc-perp.html) |
| `USTECH/USDC PERP` | 20 E | — | $0 | $576.0k | [scorecard](docs/scorecards/ustech-usdc-perp.html) |
| `US500/USDC PERP` | 20 E | — | $0 | $550.8k | [scorecard](docs/scorecards/us500-usdc-perp.html) |
| `MU/USDC PERP` | 38 D | 739.9 | $10 | $540.7k | [scorecard](docs/scorecards/mu-usdc-perp.html) |
| `CRV/USDC PERP` | 39 D | 172.3 | $0 | $263.1k | [scorecard](docs/scorecards/crv-usdc-perp.html) |
| `HPE/USDC PERP` | 41 D | 740.0 | $10 | $61.8k | [scorecard](docs/scorecards/hpe-usdc-perp.html) |
| `NATGAS/USDC PERP` | 41 D | 739.7 | $10 | $65.7k | [scorecard](docs/scorecards/natgas-usdc-perp.html) |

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
BTC/USDC PERP: score=94.9A spread=9.0 depth25=$314.3k vol24h=$7.72M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=89.6A spread=9.1 depth25=$247.7k vol24h=$7.05M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=85.1A spread=35.4 depth25=$79.9k vol24h=$4.29M url=<site>/scorecards/inj-usdc-perp.html
XAU/USDC PERP: score=21.1E spread=— depth25=$0 vol24h=$669.1k url=<site>/scorecards/xau-usdc-perp.html
USTECH/USDC PERP: score=20.3E spread=— depth25=$0 vol24h=$576.0k url=<site>/scorecards/ustech-usdc-perp.html
US500/USDC PERP: score=20.1E spread=— depth25=$0 vol24h=$550.8k url=<site>/scorecards/us500-usdc-perp.html
MU/USDC PERP: score=38.2D spread=739.9 depth25=$10 vol24h=$540.7k url=<site>/scorecards/mu-usdc-perp.html
CRV/USDC PERP: score=39.2D spread=172.3 depth25=$0 vol24h=$263.1k url=<site>/scorecards/crv-usdc-perp.html
HPE/USDC PERP: score=40.8D spread=740.0 depth25=$10 vol24h=$61.8k url=<site>/scorecards/hpe-usdc-perp.html
NATGAS/USDC PERP: score=41.1D spread=739.7 depth25=$10 vol24h=$65.7k url=<site>/scorecards/natgas-usdc-perp.html
BTC benchmark: spread=9.0 depth25=$314.3k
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
