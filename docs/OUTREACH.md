# Outreach — Phase 0

Generated 2026-12-09T20:59:10Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **295 of 363 Injective perp markets (81.3%)** had no two-sided quote at snapshot time.
- The median quoted market is **58.4 bps wide** (BTC: 8.6 bps).
- **Median two-sided depth inside 25 bps: $6.3k.** The whole venue holds $1.56M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `SICI/USDC PERP` | 20 F | — | $0 | $508.5k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `USDNOK/USDC PERP` | 19 F | — | $0 | $418.0k | [scorecard](docs/scorecards/usdnok-usdc-perp.html) |
| `SKY/USDC PERP` | 16 F | — | $0 | $256.7k | [scorecard](docs/scorecards/sky-usdc-perp.html) |
| `MRNA/USDC PERP` | 34 E | 740.3 | $11 | $162.8k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `EURUSD/USDC PERP` | 36 D | 19,999.6 | $18 | $119.4k | [scorecard](docs/scorecards/eurusd-usdc-perp.html) |
| `XAG/USDC PERP` | 40 D | 19,999.2 | $18 | $337.3k | [scorecard](docs/scorecards/xag-usdc-perp.html) |
| `IO/USDC PERP` | 41 D | 740.0 | $10 | $56.6k | [scorecard](docs/scorecards/io-usdc-perp.html) |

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
BTC/USDC PERP: score=94.7A spread=8.6 depth25=$315.5k vol24h=$8.57M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=92.5A spread=15.3 depth25=$249.3k vol24h=$6.16M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=86.0A spread=38.0 depth25=$100.1k vol24h=$4.30M url=<site>/scorecards/inj-usdc-perp.html
SICI/USDC PERP: score=19.7F spread=— depth25=$0 vol24h=$508.5k url=<site>/scorecards/sici-usdc-perp.html
USDNOK/USDC PERP: score=18.7F spread=— depth25=$0 vol24h=$418.0k url=<site>/scorecards/usdnok-usdc-perp.html
SKY/USDC PERP: score=16.3F spread=— depth25=$0 vol24h=$256.7k url=<site>/scorecards/sky-usdc-perp.html
MRNA/USDC PERP: score=34.3E spread=740.3 depth25=$11 vol24h=$162.8k url=<site>/scorecards/mrna-usdc-perp.html
EURUSD/USDC PERP: score=36.1D spread=19,999.6 depth25=$18 vol24h=$119.4k url=<site>/scorecards/eurusd-usdc-perp.html
XAG/USDC PERP: score=39.5D spread=19,999.2 depth25=$18 vol24h=$337.3k url=<site>/scorecards/xag-usdc-perp.html
IO/USDC PERP: score=40.6D spread=740.0 depth25=$10 vol24h=$56.6k url=<site>/scorecards/io-usdc-perp.html
BTC benchmark: spread=8.6 depth25=$315.5k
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
