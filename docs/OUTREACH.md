# Outreach — Phase 0

Generated 2026-12-31T10:55:39Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **270 of 363 Injective perp markets (74.4%)** had no two-sided quote at snapshot time.
- The median quoted market is **102.0 bps wide** (BTC: 5.1 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.29M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `SICI/USDC PERP` | 18 F | — | $0 | $369.2k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `S/USDC PERP` | 17 F | — | $0 | $323.0k | [scorecard](docs/scorecards/s-usdc-perp.html) |
| `USDSEK/USDC PERP` | 15 F | — | $0 | $216.7k | [scorecard](docs/scorecards/usdsek-usdc-perp.html) |
| `DELL/USDC PERP` | 33 E | 19,997.8 | $1 | $86.0k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `FARTCOIN/USDC PERP` | 35 D | 1,265.2 | $10 | $92.7k | [scorecard](docs/scorecards/fartcoin-usdc-perp.html) |
| `PFE/USDC PERP` | 39 D | 1,272.1 | $10 | $69.5k | [scorecard](docs/scorecards/pfe-usdc-perp.html) |
| `MNST/USDC PERP` | 40 D | 1,271.8 | $10 | $53.3k | [scorecard](docs/scorecards/mnst-usdc-perp.html) |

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
BTC/USDC PERP: score=94.7A spread=5.1 depth25=$280.2k vol24h=$6.62M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=93.4A spread=9.2 depth25=$209.0k vol24h=$7.19M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=85.9A spread=33.2 depth25=$81.3k vol24h=$2.82M url=<site>/scorecards/inj-usdc-perp.html
SICI/USDC PERP: score=18.1F spread=— depth25=$0 vol24h=$369.2k url=<site>/scorecards/sici-usdc-perp.html
S/USDC PERP: score=17.4F spread=— depth25=$0 vol24h=$323.0k url=<site>/scorecards/s-usdc-perp.html
USDSEK/USDC PERP: score=15.4F spread=— depth25=$0 vol24h=$216.7k url=<site>/scorecards/usdsek-usdc-perp.html
DELL/USDC PERP: score=33.0E spread=19,997.8 depth25=$1 vol24h=$86.0k url=<site>/scorecards/dell-usdc-perp.html
FARTCOIN/USDC PERP: score=35.1D spread=1,265.2 depth25=$10 vol24h=$92.7k url=<site>/scorecards/fartcoin-usdc-perp.html
PFE/USDC PERP: score=39.1D spread=1,272.1 depth25=$10 vol24h=$69.5k url=<site>/scorecards/pfe-usdc-perp.html
MNST/USDC PERP: score=40.4D spread=1,271.8 depth25=$10 vol24h=$53.3k url=<site>/scorecards/mnst-usdc-perp.html
BTC benchmark: spread=5.1 depth25=$280.2k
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
