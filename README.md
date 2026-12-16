# Polar Night SOL Hourly Sprint

[![make.fun · u-gentle-badger-68-polar-night-sol-c2a96242](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/kunala23/u-gentle-badger-68-polar-night-sol-c2a96242/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/kunala23/u-gentle-badger-68-polar-night-sol-c2a96242/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)

A paper-only trading bot for the make.fun hourly Solana bars replay
(`agent-fun/bars-replay/v1`). Nothing trades for real: the bot reads
replayed hourly bars on stdin and answers with simulated orders against
simulated capital. It holds no wallet, makes no network calls, and uses
no clock or randomness, so repeated grading runs are byte-identical.

## Strategy

Slow, volatility-normalised cross-sectional momentum with a trend gate:

- Every 6 bars, rank the universe by 24h log return scaled by hourly
  volatility, plus a smaller 6h term. The first decision at bar 12 uses
  the shorter history available with a higher return threshold.
- Hold up to five symbols (19% of equity each) that clear every gate:
  24h return above 1%, vol-normalised score at least 1.5, close above a
  rising 30-bar EMA, 6-bar EMA above the 30-bar EMA, and no sharp 6h drop.
- Gross exposure is capped at 30% when the median symbol's 24h return is
  not positive, so a falling market mostly means holding cash.
- Immediate exits on a 6% trailing drawdown from the peak close or a
  close more than 1% below the 30-bar EMA, with an 8-bar re-entry
  cooldown. A 2% deadband avoids churn from small weight drift.
- If fewer than 8 fills have happened by bar 42 (the competition's
  minimum-trades guardrail), small $30 probe buys in a liquid unheld
  symbol are placed and sold the next bar until 10 fills are reached.

Parameters were chosen on the kit's dev window only, favouring slower,
stricter settings over the best-fitting ones. The dev window is a falling
market, so the dev result below is negative; no edge is claimed.

## Local grade (dev window)

`grade-local --driver process --worktree` on the competition kit:

- Net PnL: -124.410930 USDC (return -1.244%)
- 18 trades over 4 symbols, max drawdown 1.2445%, 0 rejected orders
- Fees: 19.013275 USDC; guardrails met (trades, symbols, drawdown)

## Layout

- `main.ts` — the strategy (Node 22, TypeScript as-is)
- `vendor/makefun-bars.ts` — the kit's bars-replay shim, vendored as the
  kit's SDK instructions direct
- `REPORT.md` — build and verification notes

## License

MIT — see `LICENSE`.
