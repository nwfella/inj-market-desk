# Outreach — Phase 0

Generated 2026-12-09T05:46:25Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **297 of 363 Injective perp markets (81.8%)** had no two-sided quote at snapshot time.
- The median quoted market is **58.2 bps wide** (BTC: 5.7 bps).
- **Median two-sided depth inside 25 bps: $5.3k.** The whole venue holds $1.59M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 20 E | — | $0 | $546.2k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `SICI/USDC PERP` | 20 F | — | $0 | $501.6k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `EURUSD/USDC PERP` | 16 F | — | $0 | $241.2k | [scorecard](docs/scorecards/eurusd-usdc-perp.html) |
| `VVV/USDC PERP` | 41 D | 739.6 | $10 | $56.5k | [scorecard](docs/scorecards/vvv-usdc-perp.html) |
| `APE/USDC PERP` | 41 D | 740.2 | $10 | $55.7k | [scorecard](docs/scorecards/ape-usdc-perp.html) |
| `MU/USDC PERP` | 41 D | 740.0 | $10 | $64.7k | [scorecard](docs/scorecards/mu-usdc-perp.html) |
| `ORCL/USDC PERP` | 42 D | 739.4 | $10 | $83.7k | [scorecard](docs/scorecards/orcl-usdc-perp.html) |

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
BTC/USDC PERP: score=94.9A spread=5.7 depth25=$314.3k vol24h=$9.61M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=89.6A spread=8.4 depth25=$247.3k vol24h=$8.92M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=88.2A spread=31.7 depth25=$108.5k vol24h=$6.71M url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$546.2k url=<site>/scorecards/usdhkd-usdc-perp.html
SICI/USDC PERP: score=19.6F spread=— depth25=$0 vol24h=$501.6k url=<site>/scorecards/sici-usdc-perp.html
EURUSD/USDC PERP: score=16.0F spread=— depth25=$0 vol24h=$241.2k url=<site>/scorecards/eurusd-usdc-perp.html
VVV/USDC PERP: score=40.6D spread=739.6 depth25=$10 vol24h=$56.5k url=<site>/scorecards/vvv-usdc-perp.html
APE/USDC PERP: score=40.6D spread=740.2 depth25=$10 vol24h=$55.7k url=<site>/scorecards/ape-usdc-perp.html
MU/USDC PERP: score=41.0D spread=740.0 depth25=$10 vol24h=$64.7k url=<site>/scorecards/mu-usdc-perp.html
ORCL/USDC PERP: score=41.9D spread=739.4 depth25=$10 vol24h=$83.7k url=<site>/scorecards/orcl-usdc-perp.html
BTC benchmark: spread=5.7 depth25=$314.3k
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
