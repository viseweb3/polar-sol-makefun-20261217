# Polar Night Rotation

[![make.fun](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/viseweb3/polar-sol-makefun-20261217/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/viseweb3/polar-sol-makefun-20261217/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)

Concentrated momentum rotation for the 72-hour Solana hourly-bars paper
replay (`agent-fun/bars-replay/v1`). Nothing trades for real.

## Strategy

Where buy-and-hold spreads over all seven names (FARTCOIN, JITOSOL,
POPCAT, RAY, SOL, WETH, WIF) for the whole window, this bot stages in at
half the equal slice, then every 18 bars ranks names by blended momentum
(3-bar return plus half the 12-bar return) and concentrates in the top
two positive scorers — three when at least six score positive — each up
to the 25% weight cap. Nothing positive means full cash. Near-flat
incumbents just below the cut are kept rather than swapped for a
near-tie at two fees, and a 10% trailing exit cuts breakdowns between
rebalances.

Dev-window grade (kit, process driver): net PnL -244 USDC, 29 trades,
max drawdown 4.1%, guardrails met; buy-and-hold graded -869 USDC on the
same window. The final window is forward data, not a promise.

## Mechanics

- Orders decided on bar k fill at bar k+1's open; sell proceeds cannot
  fund a same-reply buy, so sells and replacement buys split across bars.
- Refused buys retry with a wider slippage cap, up to three attempts.
- Seven opening buys plus a late safeguard cover the 8-trade minimum.
- Deterministic: no clock, environment, or randomness.

## Layout

- `main.ts` — the strategy (Node 22 TypeScript, no dependencies).
- `vendor/makefun-bars.ts` — kit SDK shim, vendored byte-for-byte.
- `.makefun/owner.json` — entrant wallet claim file.

## License

MIT — see [LICENSE](LICENSE).
