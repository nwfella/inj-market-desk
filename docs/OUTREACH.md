# Outreach — Phase 0

Generated 2026-12-15T05:08:34Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **296 of 363 Injective perp markets (81.5%)** had no two-sided quote at snapshot time.
- The median quoted market is **50.7 bps wide** (BTC: 10.5 bps).
- **Median two-sided depth inside 25 bps: $5.8k.** The whole venue holds $1.60M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 23 E | — | $0 | $1.09M | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `XAU/USDC PERP` | 20 F | — | $0 | $514.0k | [scorecard](docs/scorecards/xau-usdc-perp.html) |
| `SICI/USDC PERP` | 20 F | — | $0 | $506.5k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `RKLB/USDC PERP` | 35 E | 738.0 | $10 | $179.3k | [scorecard](docs/scorecards/rklb-usdc-perp.html) |
| `DELL/USDC PERP` | 37 D | 19,997.4 | $1 | $267.6k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `EURUSD/USDC PERP` | 40 D | 19,999.6 | $18 | $427.1k | [scorecard](docs/scorecards/eurusd-usdc-perp.html) |
| `BX/USDC PERP` | 43 D | 740.7 | $10 | $102.1k | [scorecard](docs/scorecards/bx-usdc-perp.html) |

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
BTC/USDC PERP: score=95.3A spread=10.5 depth25=$368.1k vol24h=$6.85M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=92.5A spread=10.1 depth25=$216.6k vol24h=$3.36M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=84.4A spread=20.0 depth25=$99.9k vol24h=$234.4k url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=23.1E spread=— depth25=$0 vol24h=$1.09M url=<site>/scorecards/usdhkd-usdc-perp.html
XAU/USDC PERP: score=19.7F spread=— depth25=$0 vol24h=$514.0k url=<site>/scorecards/xau-usdc-perp.html
SICI/USDC PERP: score=19.7F spread=— depth25=$0 vol24h=$506.5k url=<site>/scorecards/sici-usdc-perp.html
RKLB/USDC PERP: score=34.7E spread=738.0 depth25=$10 vol24h=$179.3k url=<site>/scorecards/rklb-usdc-perp.html
DELL/USDC PERP: score=36.7D spread=19,997.4 depth25=$1 vol24h=$267.6k url=<site>/scorecards/dell-usdc-perp.html
EURUSD/USDC PERP: score=40.3D spread=19,999.6 depth25=$18 vol24h=$427.1k url=<site>/scorecards/eurusd-usdc-perp.html
BX/USDC PERP: score=42.6D spread=740.7 depth25=$10 vol24h=$102.1k url=<site>/scorecards/bx-usdc-perp.html
BTC benchmark: spread=10.5 depth25=$368.1k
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
