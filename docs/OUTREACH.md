# Outreach — Phase 0

Generated 2026-12-31T02:42:53Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **304 of 363 Injective perp markets (83.7%)** had no two-sided quote at snapshot time.
- The median quoted market is **68.5 bps wide** (BTC: 44.6 bps).
- **Median two-sided depth inside 25 bps: $4.2k.** The whole venue holds $742.8k within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 20 E | — | $0 | $563.6k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `SICI/USDC PERP` | 20 F | — | $0 | $490.9k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `XAU/USDC PERP` | 19 F | — | $0 | $412.5k | [scorecard](docs/scorecards/xau-usdc-perp.html) |
| `MRNA/USDC PERP` | 33 E | 19,998.5 | $10 | $94.9k | [scorecard](docs/scorecards/mrna-usdc-perp.html) |
| `TAO/USDC PERP` | 50 D | 80.6 | $52 | $195.3k | [scorecard](docs/scorecards/tao-usdc-perp.html) |
| `XAG/USDC PERP` | 51 C | 68.8 | $18 | $150.7k | [scorecard](docs/scorecards/xag-usdc-perp.html) |
| `REZ/USDC PERP` | 51 C | 48.0 | $24 | $62.1k | [scorecard](docs/scorecards/rez-usdc-perp.html) |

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
BTC/USDC PERP: score=59.8C spread=44.6 depth25=$300 vol24h=$10.71M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=80.8A spread=11.6 depth25=$7.2k vol24h=$7.06M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=88.2A spread=22.7 depth25=$79.9k vol24h=$2.39M url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=20.2E spread=— depth25=$0 vol24h=$563.6k url=<site>/scorecards/usdhkd-usdc-perp.html
SICI/USDC PERP: score=19.5F spread=— depth25=$0 vol24h=$490.9k url=<site>/scorecards/sici-usdc-perp.html
XAU/USDC PERP: score=18.6F spread=— depth25=$0 vol24h=$412.5k url=<site>/scorecards/xau-usdc-perp.html
MRNA/USDC PERP: score=32.6E spread=19,998.5 depth25=$10 vol24h=$94.9k url=<site>/scorecards/mrna-usdc-perp.html
TAO/USDC PERP: score=49.9D spread=80.6 depth25=$52 vol24h=$195.3k url=<site>/scorecards/tao-usdc-perp.html
XAG/USDC PERP: score=50.7C spread=68.8 depth25=$18 vol24h=$150.7k url=<site>/scorecards/xag-usdc-perp.html
REZ/USDC PERP: score=51.1C spread=48.0 depth25=$24 vol24h=$62.1k url=<site>/scorecards/rez-usdc-perp.html
BTC benchmark: spread=44.6 depth25=$300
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
