# Outreach — Phase 0

Generated 2026-12-06T23:22:56Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **311 of 363 Injective perp markets (85.7%)** had no two-sided quote at snapshot time.
- The median quoted market is **81.3 bps wide** (BTC: 9.5 bps).
- **Median two-sided depth inside 25 bps: $8.2k.** The whole venue holds $1.24M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 20 E | — | $0 | $540.7k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `AVGO/USDC PERP` | 18 F | — | $0 | $377.5k | [scorecard](docs/scorecards/avgo-usdc-perp.html) |
| `XAG/USDC PERP` | 18 F | — | $0 | $366.7k | [scorecard](docs/scorecards/xag-usdc-perp.html) |
| `MU/USDC PERP` | 43 D | 19,999.5 | $10 | $316.6k | [scorecard](docs/scorecards/mu-usdc-perp.html) |
| `DELL/USDC PERP` | 44 D | 19,998.9 | $10 | $373.3k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `PEPE/USDC PERP` | 50 D | 84.2 | $70 | $201.3k | [scorecard](docs/scorecards/pepe-usdc-perp.html) |
| `TAO/USDC PERP` | 51 C | 50.3 | $1 | $96.6k | [scorecard](docs/scorecards/tao-usdc-perp.html) |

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
BTC/USDC PERP: score=94.6A spread=9.5 depth25=$294.1k vol24h=$2.71M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=88.4A spread=16.8 depth25=$236.3k vol24h=$4.22M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=89.2A spread=19.6 depth25=$100.3k vol24h=$3.85M url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$540.7k url=<site>/scorecards/usdhkd-usdc-perp.html
AVGO/USDC PERP: score=18.2F spread=— depth25=$0 vol24h=$377.5k url=<site>/scorecards/avgo-usdc-perp.html
XAG/USDC PERP: score=18.0F spread=— depth25=$0 vol24h=$366.7k url=<site>/scorecards/xag-usdc-perp.html
MU/USDC PERP: score=43.3D spread=19,999.5 depth25=$10 vol24h=$316.6k url=<site>/scorecards/mu-usdc-perp.html
DELL/USDC PERP: score=43.9D spread=19,998.9 depth25=$10 vol24h=$373.3k url=<site>/scorecards/dell-usdc-perp.html
PEPE/USDC PERP: score=49.6D spread=84.2 depth25=$70 vol24h=$201.3k url=<site>/scorecards/pepe-usdc-perp.html
TAO/USDC PERP: score=51.3C spread=50.3 depth25=$1 vol24h=$96.6k url=<site>/scorecards/tao-usdc-perp.html
BTC benchmark: spread=9.5 depth25=$294.1k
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
