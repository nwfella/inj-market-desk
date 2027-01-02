# Outreach — Phase 0

Generated 2027-01-02T13:51:09Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **272 of 363 Injective perp markets (74.9%)** had no two-sided quote at snapshot time.
- The median quoted market is **109.0 bps wide** (BTC: 6.2 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.02M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `SICI/USDC PERP` | 19 F | — | $0 | $457.7k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `NEAR/USDC PERP` | 16 F | — | $0 | $271.7k | [scorecard](docs/scorecards/near-usdc-perp.html) |
| `USDSEK/USDC PERP` | 15 F | — | $0 | $216.8k | [scorecard](docs/scorecards/usdsek-usdc-perp.html) |
| `NATGAS/USDC PERP` | 31 E | 1,272.2 | $10 | $60.9k | [scorecard](docs/scorecards/natgas-usdc-perp.html) |
| `GMX/USDC PERP` | 31 E | 1,272.1 | $10 | $60.1k | [scorecard](docs/scorecards/gmx-usdc-perp.html) |
| `ETHFI/USDC PERP` | 33 E | 975.9 | $10 | $81.3k | [scorecard](docs/scorecards/ethfi-usdc-perp.html) |
| `ALGO/USDC PERP` | 34 E | 1,263.6 | $10 | $135.2k | [scorecard](docs/scorecards/algo-usdc-perp.html) |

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
BTC/USDC PERP: score=94.5A spread=6.2 depth25=$280.3k vol24h=$7.85M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=93.2A spread=7.2 depth25=$209.3k vol24h=$2.88M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=86.1A spread=39.4 depth25=$80.2k vol24h=$1.81M url=<site>/scorecards/inj-usdc-perp.html
SICI/USDC PERP: score=19.2F spread=— depth25=$0 vol24h=$457.7k url=<site>/scorecards/sici-usdc-perp.html
NEAR/USDC PERP: score=16.5F spread=— depth25=$0 vol24h=$271.7k url=<site>/scorecards/near-usdc-perp.html
USDSEK/USDC PERP: score=15.4F spread=— depth25=$0 vol24h=$216.8k url=<site>/scorecards/usdsek-usdc-perp.html
NATGAS/USDC PERP: score=31.1E spread=1,272.2 depth25=$10 vol24h=$60.9k url=<site>/scorecards/natgas-usdc-perp.html
GMX/USDC PERP: score=31.3E spread=1,272.1 depth25=$10 vol24h=$60.1k url=<site>/scorecards/gmx-usdc-perp.html
ETHFI/USDC PERP: score=33.3E spread=975.9 depth25=$10 vol24h=$81.3k url=<site>/scorecards/ethfi-usdc-perp.html
ALGO/USDC PERP: score=33.7E spread=1,263.6 depth25=$10 vol24h=$135.2k url=<site>/scorecards/algo-usdc-perp.html
BTC benchmark: spread=6.2 depth25=$280.3k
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
