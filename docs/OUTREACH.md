# Outreach — Phase 0

Generated 2026-12-26T20:54:18Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **277 of 363 Injective perp markets (76.3%)** had no two-sided quote at snapshot time.
- The median quoted market is **144.0 bps wide** (BTC: 5.1 bps).
- **Median two-sided depth inside 25 bps: $49.** The whole venue holds $1.38M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 20 E | — | $0 | $541.6k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `ALGO/USDC PERP` | 19 F | — | $0 | $474.6k | [scorecard](docs/scorecards/algo-usdc-perp.html) |
| `TRX/USDC PERP` | 19 F | — | $0 | $472.1k | [scorecard](docs/scorecards/trx-usdc-perp.html) |
| `NATGAS/USDC PERP` | 33 E | 1,272.1 | $10 | $123.6k | [scorecard](docs/scorecards/natgas-usdc-perp.html) |
| `DELL/USDC PERP` | 34 E | 19,997.8 | $1 | $101.8k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `MEW/USDC PERP` | 34 E | 1,271.9 | $10 | $167.6k | [scorecard](docs/scorecards/mew-usdc-perp.html) |
| `CRWV/USDC PERP` | 40 D | 1,271.8 | $10 | $53.9k | [scorecard](docs/scorecards/crwv-usdc-perp.html) |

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
BTC/USDC PERP: score=95.3A spread=5.1 depth25=$303.4k vol24h=$8.80M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=94.4A spread=3.8 depth25=$227.8k vol24h=$7.30M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=86.4A spread=25.8 depth25=$79.8k vol24h=$4.41M url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$541.6k url=<site>/scorecards/usdhkd-usdc-perp.html
ALGO/USDC PERP: score=19.3F spread=— depth25=$0 vol24h=$474.6k url=<site>/scorecards/algo-usdc-perp.html
TRX/USDC PERP: score=19.3F spread=— depth25=$0 vol24h=$472.1k url=<site>/scorecards/trx-usdc-perp.html
NATGAS/USDC PERP: score=33.4E spread=1,272.1 depth25=$10 vol24h=$123.6k url=<site>/scorecards/natgas-usdc-perp.html
DELL/USDC PERP: score=33.6E spread=19,997.8 depth25=$1 vol24h=$101.8k url=<site>/scorecards/dell-usdc-perp.html
MEW/USDC PERP: score=34.4E spread=1,271.9 depth25=$10 vol24h=$167.6k url=<site>/scorecards/mew-usdc-perp.html
CRWV/USDC PERP: score=40.4D spread=1,271.8 depth25=$10 vol24h=$53.9k url=<site>/scorecards/crwv-usdc-perp.html
BTC benchmark: spread=5.1 depth25=$303.4k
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
