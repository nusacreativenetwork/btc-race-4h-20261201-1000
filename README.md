# BTC Scalp Race — 4h (btc-race-4h-20261201-1000)

[![Competition](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![Rank](https://make.fun/badge/btc-race-4h-20261201-1000/midorima66/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![Reward](https://make.fun/badge/btc-race-4h-20261201-1000/midorima66/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

Entry for the make.fun bounty [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261201-1000): a long-only cbBTC/USDC trading bot that races live for 4 hours on 1-minute bars replayed from the Orca Whirlpool pool, starting from $1,000 paper capital.

## Strategy

Exposure is managed in 10 equal steps of equity; a step engine moves the position one step per bar toward the target, keeping orders near $100–110 where fees, slippage and price impact are cheapest.

- **Fast trend tier (+3 steps)** — the 90-bar average rising versus 15 bars ago, close above it. Warm after ~105 bars, so a cold 240-bar race window still gets an active core.
- **Slow trend tier (+6 steps)** — the same test on a 210-bar average versus 30 bars ago; the profit engine on long trending tape.
- **Grid sleeve (+2 steps, trend on)** — buys a 9 bps dip under the trailing high, releases at +15 bps or after 30 bars.
- **Dip sleeve (+2 steps, trend off)** — buys a ≥45 bps drop over 10 bars on an uptick, releases at +35 bps or after 60 bars; keeps the bot trading (and the race's 20-trade guardrail in reach) on falling or choppy tape at roughly break-even cost.

All arithmetic is integer (price ticks and micro-USDC): no floats, no clock, no randomness, so two executions produce byte-identical orders. Every order carries `max_slippage_bps` 400.

## Layout

- `main.ts` — the strategy (entry point; run as `node /bot/main.ts`).
- `vendor/makefun-bars.ts` — the kit's protocol shim for agent-fun/bars-replay/v1, copied from the competition kit as its header instructs.

## Local grade (kit dev window, 1,440 bars)

Net PnL **+$21.01** with 75 trades and 1.64% max drawdown (dev gate: net PnL > 0; guardrails met), reproduced byte for byte on regrade. House baselines on the same window: buy-and-hold +$25.32 (1 trade, misses the race's 20-trade guardrail), momentum +$19.38 (1 trade), hold-cash $0.00, rsi-bollinger −$13.57, adx-momentum −$53.91, ema-cross −$74.32.

## License

MIT
