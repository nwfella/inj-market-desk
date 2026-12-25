# Outreach — Phase 0

Generated 2026-12-25T22:55:28Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **278 of 363 Injective perp markets (76.6%)** had no two-sided quote at snapshot time.
- The median quoted market is **75.6 bps wide** (BTC: 7.4 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.53M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 20 E | — | $0 | $541.7k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `SICI/USDC PERP` | 20 F | — | $0 | $511.1k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `USTECH/USDC PERP` | 18 F | — | $0 | $390.3k | [scorecard](docs/scorecards/ustech-usdc-perp.html) |
| `NATGAS/USDC PERP` | 32 E | 1,259.8 | $10 | $90.2k | [scorecard](docs/scorecards/natgas-usdc-perp.html) |
| `PFE/USDC PERP` | 36 D | 1,271.7 | $10 | $56.7k | [scorecard](docs/scorecards/pfe-usdc-perp.html) |
| `SHAZ/USDC PERP` | 37 D | 1,271.9 | $10 | $88.3k | [scorecard](docs/scorecards/shaz-usdc-perp.html) |
| `NBIS/USDC PERP` | 41 D | 1,272.7 | $10 | $56.6k | [scorecard](docs/scorecards/nbis-usdc-perp.html) |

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
BTC/USDC PERP: score=95.4A spread=7.4 depth25=$337.0k vol24h=$8.55M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=92.9A spread=15.8 depth25=$257.3k vol24h=$7.24M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=88.7A spread=23.5 depth25=$100.2k vol24h=$2.03M url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$541.7k url=<site>/scorecards/usdhkd-usdc-perp.html
SICI/USDC PERP: score=19.7F spread=— depth25=$0 vol24h=$511.1k url=<site>/scorecards/sici-usdc-perp.html
USTECH/USDC PERP: score=18.4F spread=— depth25=$0 vol24h=$390.3k url=<site>/scorecards/ustech-usdc-perp.html
NATGAS/USDC PERP: score=32.4E spread=1,259.8 depth25=$10 vol24h=$90.2k url=<site>/scorecards/natgas-usdc-perp.html
PFE/USDC PERP: score=35.9D spread=1,271.7 depth25=$10 vol24h=$56.7k url=<site>/scorecards/pfe-usdc-perp.html
SHAZ/USDC PERP: score=37.3D spread=1,271.9 depth25=$10 vol24h=$88.3k url=<site>/scorecards/shaz-usdc-perp.html
NBIS/USDC PERP: score=40.6D spread=1,272.7 depth25=$10 vol24h=$56.6k url=<site>/scorecards/nbis-usdc-perp.html
BTC benchmark: spread=7.4 depth25=$337.0k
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
