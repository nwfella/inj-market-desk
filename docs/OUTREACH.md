# Outreach — Phase 0

Generated 2026-12-21T02:05:11Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **278 of 363 Injective perp markets (76.6%)** had no two-sided quote at snapshot time.
- The median quoted market is **76.2 bps wide** (BTC: 9.1 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.54M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 23 E | — | $0 | $1.09M | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `UNI/USDC PERP` | 20 F | — | $0 | $528.3k | [scorecard](docs/scorecards/uni-usdc-perp.html) |
| `RENDER/USDC PERP` | 19 F | — | $0 | $463.3k | [scorecard](docs/scorecards/render-usdc-perp.html) |
| `DELL/USDC PERP` | 34 E | 19,997.7 | $1 | $101.0k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `EGLD/USDC PERP` | 34 E | 571.8 | $1 | $147.3k | [scorecard](docs/scorecards/egld-usdc-perp.html) |
| `ANT/USDC PERP` | 38 D | 3,108.7 | $111 | $254.2k | [scorecard](docs/scorecards/ant-usdc-perp.html) |
| `XPD/USDC PERP` | 41 D | 739.9 | $10 | $70.3k | [scorecard](docs/scorecards/xpd-usdc-perp.html) |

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
BTC/USDC PERP: score=94.7A spread=9.1 depth25=$297.5k vol24h=$3.91M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=93.2A spread=10.6 depth25=$228.5k vol24h=$2.34M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=87.6A spread=18.0 depth25=$79.8k vol24h=$1.31M url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=23.1E spread=— depth25=$0 vol24h=$1.09M url=<site>/scorecards/usdhkd-usdc-perp.html
UNI/USDC PERP: score=19.9F spread=— depth25=$0 vol24h=$528.3k url=<site>/scorecards/uni-usdc-perp.html
RENDER/USDC PERP: score=19.2F spread=— depth25=$0 vol24h=$463.3k url=<site>/scorecards/render-usdc-perp.html
DELL/USDC PERP: score=33.6E spread=19,997.7 depth25=$1 vol24h=$101.0k url=<site>/scorecards/dell-usdc-perp.html
EGLD/USDC PERP: score=33.9E spread=571.8 depth25=$1 vol24h=$147.3k url=<site>/scorecards/egld-usdc-perp.html
ANT/USDC PERP: score=38.2D spread=3,108.7 depth25=$111 vol24h=$254.2k url=<site>/scorecards/ant-usdc-perp.html
XPD/USDC PERP: score=41.3D spread=739.9 depth25=$10 vol24h=$70.3k url=<site>/scorecards/xpd-usdc-perp.html
BTC benchmark: spread=9.1 depth25=$297.5k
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
