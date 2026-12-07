# Outreach — Phase 0

Generated 2026-12-07T08:11:52Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **303 of 363 Injective perp markets (83.5%)** had no two-sided quote at snapshot time.
- The median quoted market is **65.5 bps wide** (BTC: 8.7 bps).
- **Median two-sided depth inside 25 bps: $6.5k.** The whole venue holds $1.33M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `SICI/USDC PERP` | 22 E | — | $0 | $850.4k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `USDHKD/USDC PERP` | 20 E | — | $0 | $540.8k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `AVGO/USDC PERP` | 18 F | — | $0 | $377.5k | [scorecard](docs/scorecards/avgo-usdc-perp.html) |
| `MU/USDC PERP` | 43 D | 19,999.4 | $10 | $316.7k | [scorecard](docs/scorecards/mu-usdc-perp.html) |
| `NATGAS/USDC PERP` | 44 D | 740.0 | $10 | $146.0k | [scorecard](docs/scorecards/natgas-usdc-perp.html) |
| `PENGU/USDC PERP` | 45 D | 740.0 | $10 | $203.6k | [scorecard](docs/scorecards/pengu-usdc-perp.html) |
| `A/USDC PERP` | 46 D | 740.0 | $10 | $288.7k | [scorecard](docs/scorecards/a-usdc-perp.html) |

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
BTC/USDC PERP: score=94.7A spread=8.7 depth25=$294.1k vol24h=$3.65M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=88.5A spread=15.4 depth25=$236.3k vol24h=$2.44M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=90.0A spread=5.8 depth25=$79.8k vol24h=$4.75M url=<site>/scorecards/inj-usdc-perp.html
SICI/USDC PERP: score=22.3E spread=— depth25=$0 vol24h=$850.4k url=<site>/scorecards/sici-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$540.8k url=<site>/scorecards/usdhkd-usdc-perp.html
AVGO/USDC PERP: score=18.2F spread=— depth25=$0 vol24h=$377.5k url=<site>/scorecards/avgo-usdc-perp.html
MU/USDC PERP: score=43.3D spread=19,999.4 depth25=$10 vol24h=$316.7k url=<site>/scorecards/mu-usdc-perp.html
NATGAS/USDC PERP: score=43.6D spread=740.0 depth25=$10 vol24h=$146.0k url=<site>/scorecards/natgas-usdc-perp.html
PENGU/USDC PERP: score=44.8D spread=740.0 depth25=$10 vol24h=$203.6k url=<site>/scorecards/pengu-usdc-perp.html
A/USDC PERP: score=45.7D spread=740.0 depth25=$10 vol24h=$288.7k url=<site>/scorecards/a-usdc-perp.html
BTC benchmark: spread=8.7 depth25=$294.1k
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
