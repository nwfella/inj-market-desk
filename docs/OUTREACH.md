# Outreach — Phase 0

Generated 2026-12-20T00:58:31Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **275 of 363 Injective perp markets (75.8%)** had no two-sided quote at snapshot time.
- The median quoted market is **149.7 bps wide** (BTC: 5.5 bps).
- **Median two-sided depth inside 25 bps: $12.** The whole venue holds $1.52M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `SICI/USDC PERP` | 20 F | — | $0 | $501.4k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `ADA/USDC PERP` | 18 F | — | $0 | $370.5k | [scorecard](docs/scorecards/ada-usdc-perp.html) |
| `FIL/USDC PERP` | 18 F | — | $0 | $343.8k | [scorecard](docs/scorecards/fil-usdc-perp.html) |
| `DELL/USDC PERP` | 34 E | 19,997.8 | $1 | $100.9k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `NATGAS/USDC PERP` | 41 D | 740.1 | $10 | $57.5k | [scorecard](docs/scorecards/natgas-usdc-perp.html) |
| `SHAZ/USDC PERP` | 41 D | 739.8 | $10 | $60.4k | [scorecard](docs/scorecards/shaz-usdc-perp.html) |
| `MELI/USDC PERP` | 41 D | 739.6 | $10 | $65.3k | [scorecard](docs/scorecards/meli-usdc-perp.html) |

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
BTC/USDC PERP: score=95.1A spread=5.5 depth25=$295.3k vol24h=$9.78M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=93.9A spread=5.8 depth25=$232.1k vol24h=$8.67M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=86.9A spread=32.1 depth25=$101.2k vol24h=$5.40M url=<site>/scorecards/inj-usdc-perp.html
SICI/USDC PERP: score=19.6F spread=— depth25=$0 vol24h=$501.4k url=<site>/scorecards/sici-usdc-perp.html
ADA/USDC PERP: score=18.1F spread=— depth25=$0 vol24h=$370.5k url=<site>/scorecards/ada-usdc-perp.html
FIL/USDC PERP: score=17.7F spread=— depth25=$0 vol24h=$343.8k url=<site>/scorecards/fil-usdc-perp.html
DELL/USDC PERP: score=33.6E spread=19,997.8 depth25=$1 vol24h=$100.9k url=<site>/scorecards/dell-usdc-perp.html
NATGAS/USDC PERP: score=40.6D spread=740.1 depth25=$10 vol24h=$57.5k url=<site>/scorecards/natgas-usdc-perp.html
SHAZ/USDC PERP: score=40.8D spread=739.8 depth25=$10 vol24h=$60.4k url=<site>/scorecards/shaz-usdc-perp.html
MELI/USDC PERP: score=41.1D spread=739.6 depth25=$10 vol24h=$65.3k url=<site>/scorecards/meli-usdc-perp.html
BTC benchmark: spread=5.5 depth25=$295.3k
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
