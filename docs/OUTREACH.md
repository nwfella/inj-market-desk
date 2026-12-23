# Outreach — Phase 0

Generated 2026-12-23T02:20:47Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **267 of 363 Injective perp markets (73.6%)** had no two-sided quote at snapshot time.
- The median quoted market is **68.7 bps wide** (BTC: 10.0 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.58M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDNOK/USDC PERP` | 21 E | — | $0 | $705.4k | [scorecard](docs/scorecards/usdnok-usdc-perp.html) |
| `ABNB/USDC PERP` | 16 F | — | $0 | $223.1k | [scorecard](docs/scorecards/abnb-usdc-perp.html) |
| `AVGO/USDC PERP` | 15 F | — | $0 | $214.5k | [scorecard](docs/scorecards/avgo-usdc-perp.html) |
| `CRWD/USDC PERP` | 30 E | 1,272.3 | $10 | $50.8k | [scorecard](docs/scorecards/crwd-usdc-perp.html) |
| `NATGAS/USDC PERP` | 33 E | 1,272.2 | $10 | $100.1k | [scorecard](docs/scorecards/natgas-usdc-perp.html) |
| `MRNA/USDC PERP` | 35 D | 19,998.4 | $10 | $214.5k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `DELL/USDC PERP` | 36 D | 19,997.7 | $1 | $181.3k | [scorecard](docs/scorecards/dell-usdc-perp.html) |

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
BTC/USDC PERP: score=94.6A spread=10.0 depth25=$298.7k vol24h=$8.39M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=93.2A spread=17.2 depth25=$269.3k vol24h=$6.51M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=89.4A spread=25.1 depth25=$120.4k vol24h=$4.29M url=<site>/scorecards/inj-usdc-perp.html
USDNOK/USDC PERP: score=21.3E spread=— depth25=$0 vol24h=$705.4k url=<site>/scorecards/usdnok-usdc-perp.html
ABNB/USDC PERP: score=15.6F spread=— depth25=$0 vol24h=$223.1k url=<site>/scorecards/abnb-usdc-perp.html
AVGO/USDC PERP: score=15.4F spread=— depth25=$0 vol24h=$214.5k url=<site>/scorecards/avgo-usdc-perp.html
CRWD/USDC PERP: score=30.5E spread=1,272.3 depth25=$10 vol24h=$50.8k url=<site>/scorecards/crwd-usdc-perp.html
NATGAS/USDC PERP: score=32.7E spread=1,272.2 depth25=$10 vol24h=$100.1k url=<site>/scorecards/natgas-usdc-perp.html
MRNA/USDC PERP: score=35.2D spread=19,998.4 depth25=$10 vol24h=$214.5k url=<site>/scorecards/mrna-usdc-perp.html
DELL/USDC PERP: score=35.5D spread=19,997.7 depth25=$1 vol24h=$181.3k url=<site>/scorecards/dell-usdc-perp.html
BTC benchmark: spread=10.0 depth25=$298.7k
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
