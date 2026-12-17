# Outreach — Phase 0

Generated 2026-12-17T09:51:01Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **270 of 363 Injective perp markets (74.4%)** had no two-sided quote at snapshot time.
- The median quoted market is **64.3 bps wide** (BTC: 8.0 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.57M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `MU/USDC PERP` | 21 E | — | $0 | $634.8k | [scorecard](docs/scorecards/mu-usdc-perp.html) |
| `ADA/USDC PERP` | 20 E | — | $0 | $554.1k | [scorecard](docs/scorecards/ada-usdc-perp.html) |
| `USDHKD/USDC PERP` | 20 E | — | $0 | $544.2k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `MRNA/USDC PERP` | 33 E | 19,998.2 | $10 | $104.3k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `SCR/USDC PERP` | 34 E | 733.1 | $10 | $152.0k | [scorecard](docs/scorecards/scr-usdc-perp.html) |
| `EURUSD/USDC PERP` | 36 D | 19,999.6 | $18 | $99.3k | [scorecard](docs/scorecards/eurusd-usdc-perp.html) |
| `XAU/USDC PERP` | 37 D | 735.4 | $10 | $348.9k | [scorecard](docs/scorecards/xau-usdc-perp.html) |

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
BTC/USDC PERP: score=95.0A spread=8.0 depth25=$311.5k vol24h=$9.15M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=93.5A spread=11.4 depth25=$261.9k vol24h=$8.02M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=89.5A spread=19.2 depth25=$99.9k vol24h=$3.00M url=<site>/scorecards/inj-usdc-perp.html
MU/USDC PERP: score=20.8E spread=— depth25=$0 vol24h=$634.8k url=<site>/scorecards/mu-usdc-perp.html
ADA/USDC PERP: score=20.1E spread=— depth25=$0 vol24h=$554.1k url=<site>/scorecards/ada-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$544.2k url=<site>/scorecards/usdhkd-usdc-perp.html
MRNA/USDC PERP: score=32.8E spread=19,998.2 depth25=$10 vol24h=$104.3k url=<site>/scorecards/mrna-usdc-perp.html
SCR/USDC PERP: score=34.1E spread=733.1 depth25=$10 vol24h=$152.0k url=<site>/scorecards/scr-usdc-perp.html
EURUSD/USDC PERP: score=35.5D spread=19,999.6 depth25=$18 vol24h=$99.3k url=<site>/scorecards/eurusd-usdc-perp.html
XAU/USDC PERP: score=36.8D spread=735.4 depth25=$10 vol24h=$348.9k url=<site>/scorecards/xau-usdc-perp.html
BTC benchmark: spread=8.0 depth25=$311.5k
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
