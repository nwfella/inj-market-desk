# Outreach — Phase 0

Generated 2026-12-30T15:10:49Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **316 of 363 Injective perp markets (87.1%)** had no two-sided quote at snapshot time.
- The median quoted market is **68.0 bps wide** (BTC: 10.0 bps).
- **Median two-sided depth inside 25 bps: $9.2k.** The whole venue holds $1.33M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDNOK/USDC PERP` | 22 E | — | $0 | $867.8k | [scorecard](docs/scorecards/usdnok-usdc-perp.html) |
| `XAU/USDC PERP` | 20 E | — | $0 | $540.6k | [scorecard](docs/scorecards/xau-usdc-perp.html) |
| `SICI/USDC PERP` | 20 F | — | $0 | $521.4k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `MRNA/USDC PERP` | 36 D | 19,998.5 | $10 | $236.3k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `ZRO/USDC PERP` | 52 C | 64.3 | $413 | $166.0k | [scorecard](docs/scorecards/zro-usdc-perp.html) |
| `DOGE/USDC PERP` | 53 C | 66.6 | $200 | $264.8k | [scorecard](docs/scorecards/doge-usdc-perp.html) |
| `REZ/USDC PERP` | 53 C | 39.6 | $50 | $62.0k | [scorecard](docs/scorecards/rez-usdc-perp.html) |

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
BTC/USDC PERP: score=95.0A spread=10.0 depth25=$328.0k vol24h=$10.15M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=92.3A spread=17.6 depth25=$207.0k vol24h=$6.63M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=85.7A spread=34.0 depth25=$80.1k vol24h=$2.45M url=<site>/scorecards/inj-usdc-perp.html
USDNOK/USDC PERP: score=22.4E spread=— depth25=$0 vol24h=$867.8k url=<site>/scorecards/usdnok-usdc-perp.html
XAU/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$540.6k url=<site>/scorecards/xau-usdc-perp.html
SICI/USDC PERP: score=19.8F spread=— depth25=$0 vol24h=$521.4k url=<site>/scorecards/sici-usdc-perp.html
MRNA/USDC PERP: score=35.6D spread=19,998.5 depth25=$10 vol24h=$236.3k url=<site>/scorecards/mrna-usdc-perp.html
ZRO/USDC PERP: score=52.1C spread=64.3 depth25=$413 vol24h=$166.0k url=<site>/scorecards/zro-usdc-perp.html
DOGE/USDC PERP: score=52.9C spread=66.6 depth25=$200 vol24h=$264.8k url=<site>/scorecards/doge-usdc-perp.html
REZ/USDC PERP: score=53.2C spread=39.6 depth25=$50 vol24h=$62.0k url=<site>/scorecards/rez-usdc-perp.html
BTC benchmark: spread=10.0 depth25=$328.0k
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
