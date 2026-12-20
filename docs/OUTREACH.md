# Outreach — Phase 0

Generated 2026-12-20T18:23:14Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **274 of 363 Injective perp markets (75.5%)** had no two-sided quote at snapshot time.
- The median quoted market is **120.5 bps wide** (BTC: 6.8 bps).
- **Median two-sided depth inside 25 bps: $14.** The whole venue holds $1.54M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `UNI/USDC PERP` | 18 F | — | $0 | $375.9k | [scorecard](docs/scorecards/uni-usdc-perp.html) |
| `STX/USDC PERP` | 18 F | — | $0 | $341.5k | [scorecard](docs/scorecards/stx-usdc-perp.html) |
| `POL/USDC PERP` | 18 F | — | $0 | $334.1k | [scorecard](docs/scorecards/pol-usdc-perp.html) |
| `DELL/USDC PERP` | 34 E | 19,997.7 | $1 | $100.9k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `ANT/USDC PERP` | 37 D | 3,048.1 | $111 | $170.6k | [scorecard](docs/scorecards/ant-usdc-perp.html) |
| `PONS/USDC PERP` | 41 D | 739.4 | $10 | $58.4k | [scorecard](docs/scorecards/pons-usdc-perp.html) |
| `EGLD/USDC PERP` | 41 D | 739.9 | $10 | $60.7k | [scorecard](docs/scorecards/egld-usdc-perp.html) |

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
BTC/USDC PERP: score=95.3A spread=6.8 depth25=$327.5k vol24h=$8.46M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=94.0A spread=7.1 depth25=$258.5k vol24h=$7.11M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=88.2A spread=37.9 depth25=$134.8k vol24h=$4.43M url=<site>/scorecards/inj-usdc-perp.html
UNI/USDC PERP: score=18.2F spread=— depth25=$0 vol24h=$375.9k url=<site>/scorecards/uni-usdc-perp.html
STX/USDC PERP: score=17.7F spread=— depth25=$0 vol24h=$341.5k url=<site>/scorecards/stx-usdc-perp.html
POL/USDC PERP: score=17.6F spread=— depth25=$0 vol24h=$334.1k url=<site>/scorecards/pol-usdc-perp.html
DELL/USDC PERP: score=33.6E spread=19,997.7 depth25=$1 vol24h=$100.9k url=<site>/scorecards/dell-usdc-perp.html
ANT/USDC PERP: score=37.0D spread=3,048.1 depth25=$111 vol24h=$170.6k url=<site>/scorecards/ant-usdc-perp.html
PONS/USDC PERP: score=40.7D spread=739.4 depth25=$10 vol24h=$58.4k url=<site>/scorecards/pons-usdc-perp.html
EGLD/USDC PERP: score=40.9D spread=739.9 depth25=$10 vol24h=$60.7k url=<site>/scorecards/egld-usdc-perp.html
BTC benchmark: spread=6.8 depth25=$327.5k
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
