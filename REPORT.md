# REPORT — Polar Night SOL Hourly Sprint

Slug: `u-gentle-badger-68-polar-night-sol-c2a96242`
Closes: 18 Dec 2026 00:00 UTC (07:00 WIB). Entry fee: $0 (verified by coordinator).

## Paper-only confirmation

Confirmed from the kit's `competition.yaml` / `RULES.txt` before building:

- "Nothing trades for real. The house bars scorer ranks bots by paper Net PnL"
- Harness `agent-fun/bars-replay/v1` in a sandbox with no network; the bot
  speaks a line protocol on stdin/stdout over replayed hourly bars.
- Simulated capital: 10,000 USDC (`quote_units: "10000000000"`, scale 6).
- Dev window is a recorded historical window (136 hourly bars × 7 symbols:
  FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF); the final window is
  3 whole UTC days recorded after entries close.
- Fees/slippage are modelled (fee 10 bps, slippage 5 bps, latency 1 bar,
  max weight 25%, no shorts, no leverage). No wallet, deposit, real funds,
  or live orders are required to enter or to run. (The kit's optional
  side-market betting section was not used.)
- Guardrails: at least 8 trades, max drawdown ≤ 25%; a prize requires
  beating the buy-and-hold baseline on the final window.

No human-only steps. Build-only: no bundle, submit, payment, claim,
comment, bet, or X post was made by this builder.

## Strategy

Authored fresh in `main.ts` (only the kit SDK shim is vendored, as its
header directs: `vendor/makefun-bars.ts`). Slow volatility-normalised
cross-sectional momentum with a trend gate, rebalanced every 6 bars,
up to 5 symbols at 19% each, gross capped at 30% when the median 24h
return is not positive, immediate trailing/trend exits with cooldown,
2% deadband, and a $30 probe mechanism from bar 42 to satisfy the
8-trade minimum if the bot otherwise stays in cash. Deterministic:
no clock, environment, network, or randomness.

Tuning used the dev window only (plus dev-derived resampled scenarios
for robustness sanity checks), favouring slower/stricter settings over
best-fitting ones. No edge is claimed: the dev window is a falling
market and the dev result is negative.

## Local grade (dev window)

Command: `node cli/makefun.mjs grade-local --kit . --bot <repo> --driver process --worktree`
(process driver because Docker is unavailable on this machine; the server
grades in its Docker sandbox, so `result_sha256` will differ there.)

- Status: finished, two executions reproduced byte for byte (L1 regrade)
- Net PnL: **-124.410930 USDC** (return -1.2441093%)
- 90% interval: -210.723943 .. -48.127543 USDC
- 18 trades over 4 symbols, win rate 0.2222, 0 rejected orders
- Max drawdown: 1.2445066%; exposure 4.175%; Sharpe -0.1673
- Fees: 19.013275 USDC (at 2× fees, net PnL -143.282561 USDC)
- Guardrails: met (trades ok, symbols ok, drawdown ok)
- action_log_sha256: `799faefbb0705ad2bd28915cbfa16d1be802024b71ad08ffe0c46bfb827565aa`

An earlier, looser parameter set graded -234.97 USDC on dev; the stricter
gates (score ≥ 1.5, 24h return > 1%, rising-EMA requirement, 30% weak-
market gross cap) improved the dev result to the figure above.

## Files

- `main.ts` — strategy
- `vendor/makefun-bars.ts` — kit SDK shim (vendored per kit instructions)
- `README.md` — with the competition's three live make.fun badges
- `LICENSE` — MIT
- `REPORT.md` — this file
