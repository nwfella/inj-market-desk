# Outreach — Phase 0

Generated 2026-12-20T06:20:10Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **276 of 363 Injective perp markets (76.0%)** had no two-sided quote at snapshot time.
- The median quoted market is **115.3 bps wide** (BTC: 8.8 bps).
- **Median two-sided depth inside 25 bps: $11.** The whole venue holds $1.45M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `SICI/USDC PERP` | 20 F | — | $0 | $501.4k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `USDHKD/USDC PERP` | 17 F | — | $0 | $273.8k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `TRX/USDC PERP` | 16 F | — | $0 | $255.6k | [scorecard](docs/scorecards/trx-usdc-perp.html) |
| `DELL/USDC PERP` | 34 E | 19,997.8 | $1 | $100.9k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `NOT/USDC PERP` | 40 D | 740.3 | $10 | $53.4k | [scorecard](docs/scorecards/not-usdc-perp.html) |
| `ETC/USDC PERP` | 42 D | 740.0 | $10 | $85.7k | [scorecard](docs/scorecards/etc-usdc-perp.html) |
| `S/USDC PERP` | 42 D | 739.8 | $10 | $85.5k | [scorecard](docs/scorecards/s-usdc-perp.html) |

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
BTC/USDC PERP: score=94.7A spread=8.8 depth25=$295.3k vol24h=$15.78M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=92.8A spread=11.0 depth25=$232.1k vol24h=$13.49M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=86.4A spread=35.3 depth25=$101.2k vol24h=$8.26M url=<site>/scorecards/inj-usdc-perp.html
SICI/USDC PERP: score=19.6F spread=— depth25=$0 vol24h=$501.4k url=<site>/scorecards/sici-usdc-perp.html
USDHKD/USDC PERP: score=16.6F spread=— depth25=$0 vol24h=$273.8k url=<site>/scorecards/usdhkd-usdc-perp.html
TRX/USDC PERP: score=16.2F spread=— depth25=$0 vol24h=$255.6k url=<site>/scorecards/trx-usdc-perp.html
DELL/USDC PERP: score=33.6E spread=19,997.8 depth25=$1 vol24h=$100.9k url=<site>/scorecards/dell-usdc-perp.html
NOT/USDC PERP: score=40.4D spread=740.3 depth25=$10 vol24h=$53.4k url=<site>/scorecards/not-usdc-perp.html
ETC/USDC PERP: score=41.9D spread=740.0 depth25=$10 vol24h=$85.7k url=<site>/scorecards/etc-usdc-perp.html
S/USDC PERP: score=42.0D spread=739.8 depth25=$10 vol24h=$85.5k url=<site>/scorecards/s-usdc-perp.html
BTC benchmark: spread=8.8 depth25=$295.3k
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
