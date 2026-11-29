# Outreach — Phase 0

Generated 2026-11-29T08:50:43Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **260 of 307 Injective perp markets (84.7%)** had no two-sided quote at snapshot time.
- The median quoted market is **63.8 bps wide** (BTC: 8.3 bps).
- **Median two-sided depth inside 25 bps: $9.4k.** The whole venue holds $1.25M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `SICI/USDC PERP` | 20 F | — | $0 | $535.7k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `USDSEK/USDC PERP` | 20 F | — | $0 | $508.0k | [scorecard](docs/scorecards/usdsek-usdc-perp.html) |
| `US500/USDC PERP` | 18 F | — | $0 | $343.8k | [scorecard](docs/scorecards/us500-usdc-perp.html) |
| `EURUSD/USDC PERP` | 37 D | 19,999.6 | $100 | $121.5k | [scorecard](docs/scorecards/eurusd-usdc-perp.html) |
| `MU/USDC PERP` | 37 D | 19,999.4 | $10 | $372.9k | [scorecard](docs/scorecards/mu-usdc-perp.html) |
| `XAG/USDC PERP` | 39 D | 19,999.1 | $18 | $322.9k | [scorecard](docs/scorecards/xag-usdc-perp.html) |
| `HOOD/USDC PERP` | 42 D | 142.9 | $654 | $157.8k | [scorecard](docs/scorecards/hood-usdc-perp.html) |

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
BTC/USDC PERP: score=94.7A spread=8.3 depth25=$377.4k vol24h=$9.49M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=88.4A spread=19.1 depth25=$219.9k vol24h=$5.88M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=84.8A spread=37.9 depth25=$100.2k vol24h=$978.3k url=<site>/scorecards/inj-usdc-perp.html
SICI/USDC PERP: score=19.9F spread=— depth25=$0 vol24h=$535.7k url=<site>/scorecards/sici-usdc-perp.html
USDSEK/USDC PERP: score=19.7F spread=— depth25=$0 vol24h=$508.0k url=<site>/scorecards/usdsek-usdc-perp.html
US500/USDC PERP: score=17.7F spread=— depth25=$0 vol24h=$343.8k url=<site>/scorecards/us500-usdc-perp.html
EURUSD/USDC PERP: score=37.1D spread=19,999.6 depth25=$100 vol24h=$121.5k url=<site>/scorecards/eurusd-usdc-perp.html
MU/USDC PERP: score=37.3D spread=19,999.4 depth25=$10 vol24h=$372.9k url=<site>/scorecards/mu-usdc-perp.html
XAG/USDC PERP: score=39.4D spread=19,999.1 depth25=$18 vol24h=$322.9k url=<site>/scorecards/xag-usdc-perp.html
HOOD/USDC PERP: score=41.6D spread=142.9 depth25=$654 vol24h=$157.8k url=<site>/scorecards/hood-usdc-perp.html
BTC benchmark: spread=8.3 depth25=$377.4k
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
