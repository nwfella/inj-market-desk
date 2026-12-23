# Outreach — Phase 0

Generated 2026-12-23T09:59:47Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **270 of 363 Injective perp markets (74.4%)** had no two-sided quote at snapshot time.
- The median quoted market is **66.8 bps wide** (BTC: 5.3 bps).
- **Median two-sided depth inside 25 bps: $27.** The whole venue holds $1.39M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 20 E | — | $0 | $545.5k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `ABNB/USDC PERP` | 16 F | — | $0 | $223.1k | [scorecard](docs/scorecards/abnb-usdc-perp.html) |
| `SNOW/USDC PERP` | 15 F | — | $0 | $213.1k | [scorecard](docs/scorecards/snow-usdc-perp.html) |
| `W/USDC PERP` | 31 E | 1,255.6 | $10 | $52.5k | [scorecard](docs/scorecards/w-usdc-perp.html) |
| `NATGAS/USDC PERP` | 32 E | 1,265.5 | $10 | $88.8k | [scorecard](docs/scorecards/natgas-usdc-perp.html) |
| `DELL/USDC PERP` | 33 E | 19,997.7 | $1 | $92.5k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `INTC/USDC PERP` | 34 E | 19,985.9 | $1 | $120.4k | [scorecard](docs/scorecards/intc-usdc-perp.html) |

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
BTC/USDC PERP: score=95.3A spread=5.3 depth25=$303.5k vol24h=$10.79M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=94.4A spread=7.2 depth25=$260.3k vol24h=$10.20M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=86.5A spread=34.2 depth25=$100.2k vol24h=$5.74M url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$545.5k url=<site>/scorecards/usdhkd-usdc-perp.html
ABNB/USDC PERP: score=15.6F spread=— depth25=$0 vol24h=$223.1k url=<site>/scorecards/abnb-usdc-perp.html
SNOW/USDC PERP: score=15.3F spread=— depth25=$0 vol24h=$213.1k url=<site>/scorecards/snow-usdc-perp.html
W/USDC PERP: score=30.7E spread=1,255.6 depth25=$10 vol24h=$52.5k url=<site>/scorecards/w-usdc-perp.html
NATGAS/USDC PERP: score=32.3E spread=1,265.5 depth25=$10 vol24h=$88.8k url=<site>/scorecards/natgas-usdc-perp.html
DELL/USDC PERP: score=33.3E spread=19,997.7 depth25=$1 vol24h=$92.5k url=<site>/scorecards/dell-usdc-perp.html
INTC/USDC PERP: score=34.2E spread=19,985.9 depth25=$1 vol24h=$120.4k url=<site>/scorecards/intc-usdc-perp.html
BTC benchmark: spread=5.3 depth25=$303.5k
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
