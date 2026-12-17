# Outreach — Phase 0

Generated 2026-12-17T21:13:35Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **265 of 363 Injective perp markets (73.0%)** had no two-sided quote at snapshot time.
- The median quoted market is **54.3 bps wide** (BTC: 58.0 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $988.8k within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 20 E | — | $0 | $544.2k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `MU/USDC PERP` | 20 F | — | $0 | $501.9k | [scorecard](docs/scorecards/mu-usdc-perp.html) |
| `DELL/USDC PERP` | 19 F | — | $0 | $427.7k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `COST/USDC PERP` | 32 E | 739.9 | $11 | $78.5k | [scorecard](docs/scorecards/cost-usdc-perp.html) |
| `MRNA/USDC PERP` | 35 E | 740.2 | $11 | $178.4k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `ANT/USDC PERP` | 37 D | 2,124.8 | $111 | $149.9k | [scorecard](docs/scorecards/ant-usdc-perp.html) |
| `XAU/USDC PERP` | 37 D | 740.0 | $10 | $349.0k | [scorecard](docs/scorecards/xau-usdc-perp.html) |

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
BTC/USDC PERP: score=81.2A spread=58.0 depth25=$45.0k vol24h=$8.41M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=83.4A spread=40.3 depth25=$45.1k vol24h=$7.09M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=89.4A spread=12.9 depth25=$80.5k vol24h=$4.32M url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$544.2k url=<site>/scorecards/usdhkd-usdc-perp.html
MU/USDC PERP: score=19.6F spread=— depth25=$0 vol24h=$501.9k url=<site>/scorecards/mu-usdc-perp.html
DELL/USDC PERP: score=18.8F spread=— depth25=$0 vol24h=$427.7k url=<site>/scorecards/dell-usdc-perp.html
COST/USDC PERP: score=32.1E spread=739.9 depth25=$11 vol24h=$78.5k url=<site>/scorecards/cost-usdc-perp.html
MRNA/USDC PERP: score=34.6E spread=740.2 depth25=$11 vol24h=$178.4k url=<site>/scorecards/mrna-usdc-perp.html
ANT/USDC PERP: score=36.6D spread=2,124.8 depth25=$111 vol24h=$149.9k url=<site>/scorecards/ant-usdc-perp.html
XAU/USDC PERP: score=36.8D spread=740.0 depth25=$10 vol24h=$349.0k url=<site>/scorecards/xau-usdc-perp.html
BTC benchmark: spread=58.0 depth25=$45.0k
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
