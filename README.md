[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/shusay12/makefun-btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/shusay12/makefun-btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Entered on [make.fun](https://make.fun/bounty/btc-race-4h-20261201-1000)

# BTC scalp race — "Full core + count-capped smart filler"

A bot for the [BTC scalp race on 1-minute bars](https://make.fun/c/btc-race-4h-20261201-1000) bounty (agent-fun/bars-replay/v1, Node 22, standard library only plus the vendored kit shim in `vendor/`).

## How it works

Two legs, tuned on the frozen 24h dev window (1,440 one-minute cbBTC bars) with an exact-integer simulator that replays the kit harness's fill math and was verified byte-for-byte against `grade-local` on buy-and-hold (sim +$25.3151, grade-local +$25.315108):

1. **Core — buy and hold.** The full $1,000 of cbBTC bought on the first tradable bar and held to the harness flatten. The dev window trends hard up (+2.90% close to close) and buy-and-hold nets +$25.32. Every active baseline loses heavily on the same window (ema-cross −$74.32, rsi-bollinger −$13.57, adx-momentum −$53.91); short-horizon signals have no edge once the ~15 bps round-trip cost (4 bps fee + 2 bps slippage + pool impact, each side) is paid.
2. **Filler — bank the 20-trade guardrail as cheaply as possible.** Trim ~$102 of the core and buy the same quantity back a few bars later: sell into relative strength (close ≥ 5-bar mean) or after 6 bars, re-buy on a 5 bps dip below the trim price or after 6 bars. The filler costs ~$0.14 per cycle on this window (13 cycles: $25.32 → $23.46). It is **count-capped at 26 sent orders** and paced at most one trade per 6 bars: a fixed-rate filler would bleed all window long. The cap is a fixed strategy constant (the competition's guardrail is 20 trades); the bot never reads the date, the wall clock or the window length — it only counts its own filled orders and the bars it has seen. After the cap it just holds the core.

A rejected order does not count toward the cap and does not advance the trim state machine, so a rejected trim is retried, not lost. A rebuy whose trim proceeds fell below the minimum notional is abandoned so the cycle machine keeps flowing.

## Dev-window result (dev-phase evidence only — not a final result)

Local grading (`node cli/makefun.mjs grade-local --driver process` on the kit, two invocations, identical action logs):

| | Net PnL | Trades | Max drawdown | Rejections |
|---|---|---|---|---|
| Dev window (1,440 bars) | **+$23.46** | 27 | 3.3% | 0 |

Every 240-bar fold of the dev window also yields 27 trades, so the ≥20-trades guardrail holds on any 4-hour window like the race. Max drawdown stays far under the 25% limit. Fold PnL spread is wide (−$8.19 to +$10.76): the bot is a bet on the window's drift, and the dev PnL is not a prediction of the race PnL.

## Files

- `main.ts` — the bot (bars-replay/v1 entrypoint).
- `vendor/makefun-bars.ts` — the kit's SDK shim, copied byte-identical from the kit (`sdk/makefun-bars.ts`).
- `README.md`, `LICENSE`, `.gitignore`.

## Run locally

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

Deterministic: every decision is a pure function of the bars seen, the fills reported, the account, and the bot's own counters. No clock, no environment, no randomness, no network, no files. All money and price arithmetic is BigInt (the protocol's integer units), so two graded executions produce byte-identical action logs.

## License

MIT — see [LICENSE](LICENSE).
