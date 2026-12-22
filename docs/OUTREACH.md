# Outreach — Phase 0

Generated 2026-12-22T01:26:04Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **278 of 363 Injective perp markets (76.6%)** had no two-sided quote at snapshot time.
- The median quoted market is **72.0 bps wide** (BTC: 8.9 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.40M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 20 E | — | $0 | $545.6k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `ADA/USDC PERP` | 17 F | — | $0 | $293.6k | [scorecard](docs/scorecards/ada-usdc-perp.html) |
| `GBPUSD/USDC PERP` | 17 F | — | $0 | $286.6k | [scorecard](docs/scorecards/gbpusd-usdc-perp.html) |
| `NBIS/USDC PERP` | 32 E | 1,272.1 | $10 | $92.3k | [scorecard](docs/scorecards/nbis-usdc-perp.html) |
| `GME/USDC PERP` | 34 E | 1,270.4 | $10 | $123.4k | [scorecard](docs/scorecards/gme-usdc-perp.html) |
| `ANT/USDC PERP` | 34 E | 2,822.4 | $111 | $63.5k | [scorecard](docs/scorecards/ant-usdc-perp.html) |
| `AMD/USDC PERP` | 35 E | 1,271.9 | $10 | $184.1k | [scorecard](docs/scorecards/amd-usdc-perp.html) |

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
BTC/USDC PERP: score=94.7A spread=8.9 depth25=$299.0k vol24h=$8.24M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=93.3A spread=10.2 depth25=$231.6k vol24h=$7.09M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=82.1A spread=10.8 depth25=$39.9k vol24h=$4.23M url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$545.6k url=<site>/scorecards/usdhkd-usdc-perp.html
ADA/USDC PERP: score=16.9F spread=— depth25=$0 vol24h=$293.6k url=<site>/scorecards/ada-usdc-perp.html
GBPUSD/USDC PERP: score=16.8F spread=— depth25=$0 vol24h=$286.6k url=<site>/scorecards/gbpusd-usdc-perp.html
NBIS/USDC PERP: score=32.4E spread=1,272.1 depth25=$10 vol24h=$92.3k url=<site>/scorecards/nbis-usdc-perp.html
GME/USDC PERP: score=33.5E spread=1,270.4 depth25=$10 vol24h=$123.4k url=<site>/scorecards/gme-usdc-perp.html
ANT/USDC PERP: score=33.8E spread=2,822.4 depth25=$111 vol24h=$63.5k url=<site>/scorecards/ant-usdc-perp.html
AMD/USDC PERP: score=34.7E spread=1,271.9 depth25=$10 vol24h=$184.1k url=<site>/scorecards/amd-usdc-perp.html
BTC benchmark: spread=8.9 depth25=$299.0k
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
