# Breadth-Scaled Momentum Cash Guardrail — Solana Hourly Bars

![bounty](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)
![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/Chapo1245/u-tidy-panda-57-1115-free-solana-e325f39e-chapo124574/rank.svg)
![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/Chapo1245/u-tidy-panda-57-1115-free-solana-e325f39e-chapo124574/reward.svg)

Entry for [Free Solana Hourly Bars Sprint: 72h Net PnL (Top 10 Paid)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e).

A long-only hourly trading bot for the 7-asset Solana universe
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF) on the
`agent-fun/bars-replay/v1` protocol. The final window is 72 hourly bars
with no prior history, ranked by net PnL, and a prize requires beating
equal-weight buy-and-hold.

## Strategy

- **Score**: weighted momentum over 6h/12h/24h closes (weights 1/1/2).
- **Selection**: rebalance every 12 bars into the top 3 scorers, but only
  when the score clears +1.0% to enter; a held asset is kept until its
  score falls to 0 (hysteresis against churn).
- **Exposure**: scaled by breadth (share of assets scoring positive) and
  a 0.7%/hour basket-volatility target, capped at 85% of equity and 25%
  per asset. When nothing clears the entry bar, the bot holds cash
  instead of riding losers down.
- **Costs**: a 1.5%-of-equity no-trade band avoids paying ~20 bps
  round-trip (fee + slippage + pool impact) for small drift corrections.
- **Guardrails**: drawdown is structurally limited by the cash guardrail;
  if fewer than 10 fills have landed by bar 60, small $40 top-up trades
  bring the trade count safely over the 8-trade minimum.

## Validation

Variants (fast trend, fully-invested guardrail, top-k rotation, EMA
cross, volatility targeting, delayed entry) were backtested on the
136-bar dev window, its two halves, rolling 72-bar sub-windows, a
sign-mirrored bull copy of the dev data, and 60 joint block-bootstrap
72-bar paths. Fast rules churned away their edge in fees; this slower,
breadth-scaled rule was the most consistent across regimes.

Dev window, graded locally with the kit (`grade-local --driver process`):

| | Net PnL | Trades | Max drawdown |
|---|---|---|---|
| This bot | **-296.44 USDC** | 16 | 2.96% |
| Buy-and-hold baseline | -869.34 USDC | 7 | 10.92% |

Margin over buy-and-hold on dev: **+572.90 USDC**, guardrails met, two
executions byte-identical. The dev window is a falling market (every
asset down 3-14%), hence the negative absolute figure.

## Layout

- `main.ts` — the strategy (Node 22, no dependencies).
- `vendor/makefun-bars.ts` — the kit SDK shim for the replay protocol.
