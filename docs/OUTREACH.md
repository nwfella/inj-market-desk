# Outreach — Phase 0

Generated 2026-12-24T10:24:19Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **278 of 363 Injective perp markets (76.6%)** had no two-sided quote at snapshot time.
- The median quoted market is **70.1 bps wide** (BTC: 7.5 bps).
- **Median two-sided depth inside 25 bps: $50.** The whole venue holds $1.48M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 23 E | — | $0 | $1.08M | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `SICI/USDC PERP` | 23 E | — | $0 | $1.03M | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `XAG/USDC PERP` | 19 F | — | $0 | $468.6k | [scorecard](docs/scorecards/xag-usdc-perp.html) |
| `NATGAS/USDC PERP` | 32 E | 1,271.8 | $10 | $76.0k | [scorecard](docs/scorecards/natgas-usdc-perp.html) |
| `CRWD/USDC PERP` | 33 E | 1,272.3 | $10 | $98.3k | [scorecard](docs/scorecards/crwd-usdc-perp.html) |
| `HIMS/USDC PERP` | 33 E | 1,254.4 | $10 | $113.0k | [scorecard](docs/scorecards/hims-usdc-perp.html) |
| `MRNA/USDC PERP` | 34 E | 19,998.4 | $10 | $129.8k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |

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
BTC/USDC PERP: score=94.9A spread=7.5 depth25=$299.6k vol24h=$8.62M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=92.8A spread=10.2 depth25=$232.3k vol24h=$8.07M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=87.6A spread=26.4 depth25=$80.6k vol24h=$4.27M url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=23.1E spread=— depth25=$0 vol24h=$1.08M url=<site>/scorecards/usdhkd-usdc-perp.html
SICI/USDC PERP: score=23.1E spread=— depth25=$0 vol24h=$1.03M url=<site>/scorecards/sici-usdc-perp.html
XAG/USDC PERP: score=19.3F spread=— depth25=$0 vol24h=$468.6k url=<site>/scorecards/xag-usdc-perp.html
NATGAS/USDC PERP: score=31.8E spread=1,271.8 depth25=$10 vol24h=$76.0k url=<site>/scorecards/natgas-usdc-perp.html
CRWD/USDC PERP: score=32.6E spread=1,272.3 depth25=$10 vol24h=$98.3k url=<site>/scorecards/crwd-usdc-perp.html
HIMS/USDC PERP: score=33.1E spread=1,254.4 depth25=$10 vol24h=$113.0k url=<site>/scorecards/hims-usdc-perp.html
MRNA/USDC PERP: score=33.5E spread=19,998.4 depth25=$10 vol24h=$129.8k url=<site>/scorecards/mrna-usdc-perp.html
BTC benchmark: spread=7.5 depth25=$299.6k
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
