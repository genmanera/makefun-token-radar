[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/genmanera/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/genmanera/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

# token-radar

Token launch radar for [make.fun's Build the best token launch radar bounty](https://make.fun/bounty/token-radar-01) ($1,325 in USDC). It reads a frozen DefiLlama snapshot of 758 protocols, finds the ones that record no token, ranks them by what their launch would be worth, and hands in a static dashboard with a farm plan for each one.

## The model (radar-2)

Implied value is comps-calibrated, and every number in it comes from the snapshot itself:

- **Category multiple** — the median mcap / TVL of the live-token protocols in the same category (at least 3 comps), else the global median, clamped to [0.05, 1.00]. The dashboard shows the full calibration table.
- **Growth** — `1 + clamp(change_7d, -60, 120) / 100 x 0.5`
- **Maturity** — `0.6 + min(age_days, 1095) / 1095 x 0.4` (age unknown: 365 days)
- **Chain breadth** — `1 + 0.04 x min(chains - 1, 5)`

`implied = round(tvl_usd x catMultiple x growthMult x maturityMult x chainMult)`

No protocol name is special-cased. The board covers the whole 40-protocol watchlist plus 158 more rankable pre-token protocols (198 rows), and sets the 24 biggest live-token protocols aside with their market caps shown.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path to snapshot.json>
```

`main.ts` (Node 22, standard library only) writes `board.json`, `data.js`, `dashboard/` and `screenshots/` to the output directory, then `dossier.json` via the vendored `vendor/makefun-board.ts`. The dashboard is a static page with no network: search, category / chain / size filters, sorting, a detail view per protocol (model breakdown, live comps, farm plan), a live-token view and the model itself.

## What "pre-token" means

A protocol *records no token* when DefiLlama carries no market cap, CoinGecko id or symbol for it. That is the record, never proof it has none. Wrapped, staked and bridged products of a token that already trades are set aside by the same rule that built the watchlist. Implied value is this entry's own claim, never one make.fun makes.
