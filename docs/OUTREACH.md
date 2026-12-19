# Outreach — Phase 0

Generated 2026-12-19T02:11:13Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **276 of 363 Injective perp markets (76.0%)** had no two-sided quote at snapshot time.
- The median quoted market is **62.8 bps wide** (BTC: 10.0 bps).
- **Median two-sided depth inside 25 bps: $60.** The whole venue holds $1.47M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDNOK/USDC PERP` | 20 F | — | $0 | $534.4k | [scorecard](docs/scorecards/usdnok-usdc-perp.html) |
| `SICI/USDC PERP` | 20 F | — | $0 | $501.3k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `SKY/USDC PERP` | 18 F | — | $0 | $388.4k | [scorecard](docs/scorecards/sky-usdc-perp.html) |
| `GME/USDC PERP` | 32 E | 740.2 | $10 | $80.3k | [scorecard](docs/scorecards/gme-usdc-perp.html) |
| `MRNA/USDC PERP` | 32 E | 19,998.3 | $10 | $87.5k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `EURUSD/USDC PERP` | 38 D | 19,999.6 | $18 | $242.0k | [scorecard](docs/scorecards/eurusd-usdc-perp.html) |
| `IREN/USDC PERP` | 40 D | 740.2 | $10 | $51.4k | [scorecard](docs/scorecards/iren-usdc-perp.html) |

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
BTC/USDC PERP: score=94.2A spread=10.0 depth25=$294.0k vol24h=$7.33M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=92.4A spread=17.9 depth25=$244.8k vol24h=$4.91M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=78.1B spread=37.1 depth25=$100.2k vol24h=$83.9k url=<site>/scorecards/inj-usdc-perp.html
USDNOK/USDC PERP: score=19.9F spread=— depth25=$0 vol24h=$534.4k url=<site>/scorecards/usdnok-usdc-perp.html
SICI/USDC PERP: score=19.6F spread=— depth25=$0 vol24h=$501.3k url=<site>/scorecards/sici-usdc-perp.html
SKY/USDC PERP: score=18.3F spread=— depth25=$0 vol24h=$388.4k url=<site>/scorecards/sky-usdc-perp.html
GME/USDC PERP: score=32.1E spread=740.2 depth25=$10 vol24h=$80.3k url=<site>/scorecards/gme-usdc-perp.html
MRNA/USDC PERP: score=32.3E spread=19,998.3 depth25=$10 vol24h=$87.5k url=<site>/scorecards/mrna-usdc-perp.html
EURUSD/USDC PERP: score=38.4D spread=19,999.6 depth25=$18 vol24h=$242.0k url=<site>/scorecards/eurusd-usdc-perp.html
IREN/USDC PERP: score=40.3D spread=740.2 depth25=$10 vol24h=$51.4k url=<site>/scorecards/iren-usdc-perp.html
BTC benchmark: spread=10.0 depth25=$294.0k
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
