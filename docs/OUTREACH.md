# Outreach — Phase 0

Generated 2026-12-30T21:24:33Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **304 of 363 Injective perp markets (83.7%)** had no two-sided quote at snapshot time.
- The median quoted market is **68.0 bps wide** (BTC: 9.7 bps).
- **Median two-sided depth inside 25 bps: $4.2k.** The whole venue holds $861.4k within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDNOK/USDC PERP` | 22 E | — | $0 | $867.8k | [scorecard](docs/scorecards/usdnok-usdc-perp.html) |
| `XAU/USDC PERP` | 21 E | — | $0 | $691.7k | [scorecard](docs/scorecards/xau-usdc-perp.html) |
| `SICI/USDC PERP` | 20 F | — | $0 | $521.4k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `MRNA/USDC PERP` | 34 E | 19,998.5 | $10 | $161.4k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `DELL/USDC PERP` | 36 D | 19,997.8 | $1 | $185.3k | [scorecard](docs/scorecards/dell-usdc-perp.html) |
| `INTC/USDC PERP` | 37 D | 19,985.9 | $1 | $269.1k | [scorecard](docs/scorecards/intc-usdc-perp.html) |
| `CRCL/USDC PERP` | 47 D | 87.4 | $18 | $102.2k | [scorecard](docs/scorecards/crcl-usdc-perp.html) |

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
BTC/USDC PERP: score=88.7A spread=9.7 depth25=$58.1k vol24h=$10.57M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=90.8A spread=10.9 depth25=$107.1k vol24h=$6.92M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=87.0A spread=31.9 depth25=$79.9k vol24h=$2.41M url=<site>/scorecards/inj-usdc-perp.html
USDNOK/USDC PERP: score=22.4E spread=— depth25=$0 vol24h=$867.8k url=<site>/scorecards/usdnok-usdc-perp.html
XAU/USDC PERP: score=21.2E spread=— depth25=$0 vol24h=$691.7k url=<site>/scorecards/xau-usdc-perp.html
SICI/USDC PERP: score=19.8F spread=— depth25=$0 vol24h=$521.4k url=<site>/scorecards/sici-usdc-perp.html
MRNA/USDC PERP: score=34.3E spread=19,998.5 depth25=$10 vol24h=$161.4k url=<site>/scorecards/mrna-usdc-perp.html
DELL/USDC PERP: score=35.6D spread=19,997.8 depth25=$1 vol24h=$185.3k url=<site>/scorecards/dell-usdc-perp.html
INTC/USDC PERP: score=36.8D spread=19,985.9 depth25=$1 vol24h=$269.1k url=<site>/scorecards/intc-usdc-perp.html
CRCL/USDC PERP: score=46.8D spread=87.4 depth25=$18 vol24h=$102.2k url=<site>/scorecards/crcl-usdc-perp.html
BTC benchmark: spread=9.7 depth25=$58.1k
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
