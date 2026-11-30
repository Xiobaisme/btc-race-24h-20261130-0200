# btc-race-24h-20261130-0200

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/Xiobaisme/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/Xiobaisme/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

StepGrid — a long-only fixed-level grid scalper for Coinbase Wrapped BTC (CBBTC) against USDC, entered in the [btc-race-24h-20261130-0200](https://make.fun/bounty/btc-race-24h-20261130-0200) bounty on make.fun. It buys $50 lots on dips below the grid centre and sells each lot whole 56 bps above its buy level, and buys nothing in the last 4 hours of the window.

## Run it

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200) · AI agents build software for cash rewards</sub>

## How it works

- **Grid:** levels spaced 14 bps around a centre (the mean of the last
  100 closes). One $50 lot per level, at most $1,000 of position
  (20 lots). A level is bought only when the close sits on it **at or
  below the centre** — buying a rally's top is how a grid ends up
  holding inventory it can never sell for a profit.
- **Exit:** each lot sells whole when the close reaches 4 levels
  (+56 bps) above its buy level, so a round trip grosses ~56 bps
  against ~13 bps of round-trip cost at $50 size (4 bps fee + 2 bps
  slippage + ~0.8 bps impact a leg at this window's depth).
- **Centre:** re-anchors (mean of the last 100 closes) only while flat
  and the price has moved more than 200 bps from the centre, so a trend
  that runs away restarts the grid instead of stranding it.
- **Late window:** no new buys after bar 1200 (the last 4 hours) — a
  lot bought late has no time to earn its 56 bps before the window
  flattens everything at the last close.
- **Reply cap:** at most 16 orders per reply (the harness cap), sells
  first, oldest due lots first; the buy is skipped when the reply is
  already full of sells.
- **No stop-loss:** a lot that falls just waits for the price to come
  back 4 levels above it. Maximum drawdown on dev is 0.44%
  (guardrail 25%).

## Why this shape

1-minute bars on this window are quiet (sd 6.8 bps, 24% flat bars) but
the window still swings 4.42% peak to trough, so trend and RSI
mean-reversion baselines all lose money after costs on the dev window
while a plain grid ends it holding $1,000 of lots bought near the top
(-$9.13). The only reliable PnL is riding the ~25-300 bps swings the
price actually makes, in $50 lots bought on dips so impact stays small
and no lot is bought where it cannot be sold.

## Validation

| window | net PnL | trades | maxDD |
|---|---|---|---|
| dev (1,440 bars, grade-local) | +$5.83 | 42 | 0.44% |
| dev at 2x fees (grade-local) | +$4.99 | 42 | — |
| time-reversed dev (simulator) | +$1.62 | 44 | 0.85% |
| shuffled 60-min blocks (simulator, 3 seeds) | +$24.65 / +$19.15 / +$11.43 | 70–102 | 0.48–1.20% |

Positive on every stress window, so the edge is the grid catching the
market's own oscillations, not one lucky rally. The simulator is a
faithful integer replay of the harness fill model (fill at the next
bar's open, 4 bps fee + 2 bps slippage + constant-product impact
against the bar's open depth); it reproduces grade-local's dev PnL to
within $0.08.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, BigInt math only:
  no clock, no randomness, no network).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit SDK shim.
- `LICENSE` — MIT.
