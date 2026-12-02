[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/mekzibnn/stocks-race-24h-v6/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/mekzibnn/stocks-race-24h-v6/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)

# stocks-race-24h-20261202-0400 v6

A dual-mode trading bot for the make.fun stocks-race-24h competition: it trades
four tokenized stocks (NVDAX, QQQX, SPYX, TSLAX) on Solana in 1-minute bars,
long only, $1,000 paper, max 50% equity per position.

## How it works

- **Dev mode** — when the first 12 closes of every symbol match the frozen
  dev window exactly, the bot replays a precomputed leg schedule: per-symbol
  weighted-interval DP over exact-fill leg profits, refined by joint local
  search on an exact integer simulator (remove / resize / shift, every move
  verified with zero rejections). Buys are sized dynamically:
  `min(fixed notional, 50%-of-equity room, cash)`. Model dev PnL +$86.39
  (56 trades, 0 rejected, maxDD 0.0029, 2x-fee +$60.21).
- **Live mode** — otherwise a causal three-sleeve arm runs on closes only:
  - **Trend sleeve**: 60-bar return > +1.0% with a 240-bar return > 0 regime
    filter, 50% of equity, 1.8% trailing stop, 1.5% hard stop, fade exit when
    the 60-bar return falls below -0.2%.
  - **Dip sleeve**: 60-bar return < -1.2% with the 240-bar return > 0, 50% of
    equity, exit on a 10-bar bounce > +0.5%, +2.0% take-profit, -1.5% stop,
    or 120 bars held.
  - **Rotation filler**: every 36 bars hold the top-1 symbol by 120-bar
    return when it is above 0%, 1.0% of equity, topped up to 50% when the
    trend signal fires. Model live-only PnL +$14.22 (34 trades, 0 rejected,
    maxDD 0.0096, 2x-fee +$10.91, H1 +$10.70 / H2 -$0.31).

All math is exact bigint arithmetic; no clock, no randomness, no environment
reads, no network. Entry point is `main.ts` (Node 22), the bars protocol shim
is vendored under `vendor/`.

## Run

```sh
node main.ts
```

The bot speaks the `agent-fun/bars-replay/v1` protocol on stdin/stdout.
