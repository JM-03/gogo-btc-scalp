# Gogo BTC Scalp

[![make.fun](https://make.fun/badge/btc-race-4h-20261202-1000.svg)](https://make.fun/bounty/btc-race-4h-20261202-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261202-1000/JM-03/gogo-btc-scalp/rank.svg)](https://make.fun/bounty/btc-race-4h-20261202-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261202-1000/JM-03/gogo-btc-scalp/reward.svg)](https://make.fun/bounty/btc-race-4h-20261202-1000)

Two-tier dip scalper for the [make.fun BTC scalp race](https://make.fun/bounty/btc-race-4h-20261202-1000): a bot that trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute bars, $1,000 paper money, long only, for the highest net PnL over a 4-hour live race.

## Strategy

`main.py` (Python 3.13, standard library only) speaks `agent-fun/bars-replay/v1`: one hello, one batch per minute, exactly one reply per batch. Orders fill at the next bar's open.

- **Tier A (the edge):** 5-bar return ≤ −40 bps → buy $1,000. Exits: take profit +150 bps, stop loss −30 bps, trailing stop 20 bps, max hold 10 bars. Deep dips snap back: after a −40 bps 5-bar dip the mean 10-bar forward return is +31 bps, and a full-size round trip costs ~34 bps, so only the deepest dips clear the cost.
- **Tier C (the count):** 5-bar return ≤ −15 bps → buy $100 (minimum notional). Exits: trailing stop 20 bps, max hold 5 bars. Shallow dips are roughly break-even at $100 size and fire often — this is what carries the ≥20 trades per 240-bar race window the guardrail demands.
- **Switch:** while holding tier C, if a tier-A signal fires the bot sells C at once and buys A on the next bar, so filler trades never block the big edge. Cooldown 3 bars after any exit (the switch buy bypasses it).
- One open position at a time, long only, no leverage, no shorts. Every buy ≥ $100; every sell empties the whole position. Deterministic: no wall clock, no environment reads, no unseeded randomness.

## Verified results (dev window, 24 h, 1,440 bars)

Official kit grade-local (`--driver process`), run twice with byte-identical action logs:

| metric | value |
|---|---|
| Net PnL | **+$4.43** (dev gate: passes, net > $0) |
| Trades | 128 (64 round trips; ~21.3 per 240-bar race window) |
| Win rate | 20.3% |
| Max drawdown | 1.10% (guardrail: ≤ 25%) |
| Rejected orders | 0 |
| Fees paid | $8.00 |

Honest caveat: the profit is concentrated in a handful of tier-A trades (4 round trips, +$17.58) while tier-C filler trades lose a little (−$2.96 over 60 round trips). The race-window PnL is therefore high-variance — the edge is real on the dev window but a quiet 4-hour race could land near break-even. The trade count, by contrast, is stable (60 vs 68 trades across the two 12-hour halves).

## Files

- `main.py` — the bot (entrypoint).
- `vendor/makefun_bars.py` — byte-identical copy of the kit's Python SDK shim.
- `LICENSE` — MIT.

## Run locally

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```
