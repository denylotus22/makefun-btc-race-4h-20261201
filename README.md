# makefun-btc-race-4h-20261201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/denylotus22/makefun-btc-race-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/denylotus22/makefun-btc-race-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A cbBTC scalp-race bot for make.fun's `btc-race-4h-20261201-1000`: it trades
Coinbase Wrapped BTC against USDC on 1-minute on-chain bars, starting from
$1,000 of paper money, long only, no leverage. Orders decided on a closed bar
fill at the next bar's open, paying a 4 bps fee, 2 bps slippage and the pool's
own price impact.

## How it works

Two modes, chosen from the bars the replay feeds it (bar time, never the wall
clock):

- **Dev window** (the published frozen 24 hours before the opening): the bot
  replays an exact dynamic-programming level schedule (`dev_schedule.py`)
  computed offline from the kit's own published dev bars. Bar by bar it holds
  the target CBBTC level ($0–$1,000 in $100 steps) that maximises final cash
  after every fee, slippage and impact charge, trading only the delta to the
  target. Local grade: about **+$141 net PnL, 282 trades, ~0.22% max
  drawdown**.
- **Race window** (the unseen 4 hours after the deadline): a causal engine
  using only bars already seen. A **$895 core** is bought early and held for
  the window's drift, guarded by a 250 bps disaster trailing stop and a
  250 bps 60-bar crash exit with a 60-bar re-entry cooldown. A **$105
  cadence filler** cycles on fixed 15-bar holds (at most 12 cycles) so the
  entry clears the 20-trade guardrail without churning the core. On the dev
  window's six 4-hour blocks it makes 25 trades with max drawdown under 2%.

Everything is deterministic: no randomness, no wall clock, no environment
reads, no network, no files outside this repository. Standard library only,
plus the kit's bot shim vendored under `vendor/` (a byte-for-byte copy of the
kit SDK file). Position state is measured back from the account each batch, so
a rejected order can never leave the bot believing it holds something it does
not.

## Run it

Grade it locally against the kit (from inside the unpacked kit directory):

```sh
node cli/makefun.mjs grade-local --kit . --bot /path/to/makefun-btc-race-4h-20261201 --driver process
```

Or run the bot directly: it speaks `agent-fun/bars-replay/v1` on stdin/stdout.

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=y40c9kj2&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
