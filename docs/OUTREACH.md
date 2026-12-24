# Outreach — Phase 0

Generated 2026-12-24T02:39:22Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **274 of 363 Injective perp markets (75.5%)** had no two-sided quote at snapshot time.
- The median quoted market is **69.1 bps wide** (BTC: 7.4 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.44M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `SICI/USDC PERP` | 23 E | — | $0 | $1.03M | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `USDHKD/USDC PERP` | 20 E | — | $0 | $542.5k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `AMD/USDC PERP` | 17 F | — | $0 | $321.6k | [scorecard](docs/scorecards/amd-usdc-perp.html) |
| `CRWD/USDC PERP` | 32 E | 1,268.4 | $10 | $69.4k | [scorecard](docs/scorecards/crwd-usdc-perp.html) |
| `NATGAS/USDC PERP` | 32 E | 1,271.8 | $10 | $81.0k | [scorecard](docs/scorecards/natgas-usdc-perp.html) |
| `CRWV/USDC PERP` | 32 E | 1,271.8 | $10 | $82.5k | [scorecard](docs/scorecards/crwv-usdc-perp.html) |
| `MRVL/USDC PERP` | 33 E | 1,272.6 | $10 | $120.2k | [scorecard](docs/scorecards/mrvl-usdc-perp.html) |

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
BTC/USDC PERP: score=95.0A spread=7.4 depth25=$303.0k vol24h=$9.96M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=93.8A spread=9.2 depth25=$260.3k vol24h=$10.37M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=89.4A spread=19.5 depth25=$100.1k vol24h=$6.43M url=<site>/scorecards/inj-usdc-perp.html
SICI/USDC PERP: score=23.1E spread=— depth25=$0 vol24h=$1.03M url=<site>/scorecards/sici-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$542.5k url=<site>/scorecards/usdhkd-usdc-perp.html
AMD/USDC PERP: score=17.4F spread=— depth25=$0 vol24h=$321.6k url=<site>/scorecards/amd-usdc-perp.html
CRWD/USDC PERP: score=31.5E spread=1,268.4 depth25=$10 vol24h=$69.4k url=<site>/scorecards/crwd-usdc-perp.html
NATGAS/USDC PERP: score=32.0E spread=1,271.8 depth25=$10 vol24h=$81.0k url=<site>/scorecards/natgas-usdc-perp.html
CRWV/USDC PERP: score=32.1E spread=1,271.8 depth25=$10 vol24h=$82.5k url=<site>/scorecards/crwv-usdc-perp.html
MRVL/USDC PERP: score=33.3E spread=1,272.6 depth25=$10 vol24h=$120.2k url=<site>/scorecards/mrvl-usdc-perp.html
BTC benchmark: spread=7.4 depth25=$303.0k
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
