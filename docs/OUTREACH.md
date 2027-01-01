# Outreach — Phase 0

Generated 2027-01-01T17:25:47Z from `data/latest.json`. Do not hand-edit; regenerate with
`python build_site.py`.

## The three numbers to lead with

- **273 of 363 Injective perp markets (75.2%)** had no two-sided quote at snapshot time.
- The median quoted market is **108.4 bps wide** (BTC: 5.5 bps).
- **Median two-sided depth inside 25 bps: $50.** The whole venue holds $1.30M within 25 bps.

## Target list — volume is arriving, book is not

| Market | Score | Spread bps | Depth ≤25 bps | 24h volume | Scorecard |
|---|---|---|---|---|---|
| `ANT/USDC PERP` | 22 E | — | $0 | $747.2k | [scorecard](docs/scorecards/ant-usdc-perp.html) |
| `NEAR/USDC PERP` | 19 F | — | $0 | $464.0k | [scorecard](docs/scorecards/near-usdc-perp.html) |
| `SICI/USDC PERP` | 19 F | — | $0 | $457.6k | [scorecard](docs/scorecards/sici-usdc-perp.html) |
| `GMX/USDC PERP` | 32 E | 1,272.1 | $10 | $64.2k | [scorecard](docs/scorecards/gmx-usdc-perp.html) |
| `SCR/USDC PERP` | 32 E | 1,257.8 | $10 | $77.0k | [scorecard](docs/scorecards/scr-usdc-perp.html) |
| `ENJ/USDC PERP` | 32 E | 1,267.7 | $10 | $73.5k | [scorecard](docs/scorecards/enj-usdc-perp.html) |
| `CRV/USDC PERP` | 33 E | 1,271.3 | $10 | $96.8k | [scorecard](docs/scorecards/crv-usdc-perp.html) |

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
BTC/USDC PERP: score=94.6A spread=5.5 depth25=$280.4k vol24h=$14.62M url=<site>/scorecards/btc-usdc-perp.html
ETH/USDC PERP: score=93.1A spread=11.7 depth25=$208.8k vol24h=$8.45M url=<site>/scorecards/eth-usdc-perp.html
INJ/USDC PERP: score=85.1A spread=38.5 depth25=$80.2k vol24h=$4.32M url=<site>/scorecards/inj-usdc-perp.html
ANT/USDC PERP: score=21.6E spread=— depth25=$0 vol24h=$747.2k url=<site>/scorecards/ant-usdc-perp.html
NEAR/USDC PERP: score=19.2F spread=— depth25=$0 vol24h=$464.0k url=<site>/scorecards/near-usdc-perp.html
SICI/USDC PERP: score=19.2F spread=— depth25=$0 vol24h=$457.6k url=<site>/scorecards/sici-usdc-perp.html
GMX/USDC PERP: score=31.5E spread=1,272.1 depth25=$10 vol24h=$64.2k url=<site>/scorecards/gmx-usdc-perp.html
SCR/USDC PERP: score=31.8E spread=1,257.8 depth25=$10 vol24h=$77.0k url=<site>/scorecards/scr-usdc-perp.html
ENJ/USDC PERP: score=31.8E spread=1,267.7 depth25=$10 vol24h=$73.5k url=<site>/scorecards/enj-usdc-perp.html
CRV/USDC PERP: score=32.7E spread=1,271.3 depth25=$10 vol24h=$96.8k url=<site>/scorecards/crv-usdc-perp.html
BTC benchmark: spread=5.5 depth25=$280.4k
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
