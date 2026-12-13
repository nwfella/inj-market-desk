# Outreach — Phase 0

Generated 2026-12-13T02:54:50Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **297 of 363 Injective perp markets (81.8%)** had no two-sided quote at snapshot time.
- The median quoted market is **56.3 bps wide** (BTC: 4.2 bps).
- **Median two-sided depth inside 25 bps: $4.3k.** The whole venue holds $1.48M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `XAU/USDC PERP` | 21 E | — | $0 | $696.7k | [scorecard](docs/scorecards/xau-usdc-perp.html) |
| `XAG/USDC PERP` | 21 E | — | $0 | $689.6k | [scorecard](docs/scorecards/xag-usdc-perp.html) |
| `MU/USDC PERP` | 21 E | — | $0 | $622.3k | [scorecard](docs/scorecards/mu-usdc-perp.html) |
| `EURUSD/USDC PERP` | 35 D | 19,999.6 | $18 | $84.3k | [scorecard](docs/scorecards/eurusd-usdc-perp.html) |
| `DELL/USDC PERP` | 39 D | 19,997.4 | $1 | $524.8k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `CRWV/USDC PERP` | 43 D | 740.1 | $10 | $123.6k | [scorecard](docs/scorecards/crwv-usdc-perp.html) |
| `DYM/USDC PERP` | 43 D | 740.8 | $10 | $119.9k | [scorecard](docs/scorecards/dym-usdc-perp.html) |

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
BTC/USDC PERP: score=95.8A spread=4.2 depth25=$340.9k vol24h=$6.84M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=94.8A spread=3.4 depth25=$251.5k vol24h=$4.93M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=80.5A spread=33.0 depth25=$103.7k vol24h=$103.4k url=<site>/scorecards/inj-usdc-perp.html
XAU/USDC PERP: score=21.3E spread=— depth25=$0 vol24h=$696.7k url=<site>/scorecards/xau-usdc-perp.html
XAG/USDC PERP: score=21.2E spread=— depth25=$0 vol24h=$689.6k url=<site>/scorecards/xag-usdc-perp.html
MU/USDC PERP: score=20.7E spread=— depth25=$0 vol24h=$622.3k url=<site>/scorecards/mu-usdc-perp.html
EURUSD/USDC PERP: score=35.0D spread=19,999.6 depth25=$18 vol24h=$84.3k url=<site>/scorecards/eurusd-usdc-perp.html
DELL/USDC PERP: score=39.0D spread=19,997.4 depth25=$1 vol24h=$524.8k url=<site>/scorecards/dell-usdc-perp.html
CRWV/USDC PERP: score=43.1D spread=740.1 depth25=$10 vol24h=$123.6k url=<site>/scorecards/crwv-usdc-perp.html
DYM/USDC PERP: score=43.1D spread=740.8 depth25=$10 vol24h=$119.9k url=<site>/scorecards/dym-usdc-perp.html
BTC benchmark: spread=4.2 depth25=$340.9k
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
