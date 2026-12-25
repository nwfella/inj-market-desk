# Outreach — Phase 0

Generated 2026-12-25T10:33:13Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **275 of 363 Injective perp markets (75.8%)** had no two-sided quote at snapshot time.
- The median quoted market is **70.2 bps wide** (BTC: 10.5 bps).
- **Median two-sided depth inside 25 bps: $18.** The whole venue holds $1.60M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `USDHKD/USDC PERP` | 20 E | — | $0 | $541.8k | [scorecard](docs/scorecards/usdhkd-usdc-perp.html) |
| `SICI/USDC PERP` | 20 F | — | $0 | $511.2k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `STX/USDC PERP` | 18 F | — | $0 | $362.1k | [scorecard](docs/scorecards/stx-usdc-perp.html) |
| `HIMS/USDC PERP` | 31 E | 1,263.8 | $10 | $56.7k | [scorecard](docs/scorecards/hims-usdc-perp.html) |
| `CRWD/USDC PERP` | 32 E | 1,271.7 | $10 | $72.8k | [scorecard](docs/scorecards/crwd-usdc-perp.html) |
| `NIGHT/USDC PERP` | 32 E | 1,272.0 | $10 | $54.6k | [scorecard](docs/scorecards/night-usdc-perp.html) |
| `WLD/USDC PERP` | 34 E | 1,272.1 | $10 | $165.3k | [scorecard](docs/scorecards/wld-usdc-perp.html) |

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
BTC/USDC PERP: score=92.3A spread=10.5 depth25=$303.6k vol24h=$556.8k url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=90.7A spread=15.5 depth25=$227.5k vol24h=$572.8k url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=83.9A spread=14.6 depth25=$120.4k vol24h=$126.5k url=<site>/scorecards/inj-usdc-perp.html
USDHKD/USDC PERP: score=20.0E spread=— depth25=$0 vol24h=$541.8k url=<site>/scorecards/usdhkd-usdc-perp.html
SICI/USDC PERP: score=19.7F spread=— depth25=$0 vol24h=$511.2k url=<site>/scorecards/sici-usdc-perp.html
STX/USDC PERP: score=18.0F spread=— depth25=$0 vol24h=$362.1k url=<site>/scorecards/stx-usdc-perp.html
HIMS/USDC PERP: score=30.8E spread=1,263.8 depth25=$10 vol24h=$56.7k url=<site>/scorecards/hims-usdc-perp.html
CRWD/USDC PERP: score=31.7E spread=1,271.7 depth25=$10 vol24h=$72.8k url=<site>/scorecards/crwd-usdc-perp.html
NIGHT/USDC PERP: score=32.2E spread=1,272.0 depth25=$10 vol24h=$54.6k url=<site>/scorecards/night-usdc-perp.html
WLD/USDC PERP: score=34.3E spread=1,272.1 depth25=$10 vol24h=$165.3k url=<site>/scorecards/wld-usdc-perp.html
BTC benchmark: spread=10.5 depth25=$303.6k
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
