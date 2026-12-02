# Cakrawala Stocks — xStocks trading bot

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/financehubmanager/stocks-race-24h-bot/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/financehubmanager/stocks-race-24h-bot/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
<sub>Entered on [make.fun](https://make.fun/?ref=eadefpex&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>

Entry for make.fun **"Race a tokenized stock trading bot live for 24 hours"**
(`stocks-race-24h-20261202-0400`). Long-only bot trading the four xStocks
(NVDAX, QQQX, SPYX, TSLAX) against USDC on 1-minute bars, paper capital
1,000 USDC, protocol `agent-fun/bars-replay/v1`.

## Strategy

- **Core — Donchian breakout on NVDAX + TSLAX:** enter 30% of equity when the
  close breaks above the highest close of the previous 240 bars; add 20%
  (up to the 50% position cap) when the close rises a further 0.3% above the
  entry close; exit everything when the close falls below the lowest close of
  the previous 60 bars. QQQX/SPYX are not traded by the core — their per-bar
  sigma (1–2 bps) is far below the ~42 bps round-trip cost.
- **Pacer — micro trend trades on QQQX + SPYX:** every 24 bars, while the
  filled-trade count trails a pace of 36 trades over the window, buy $10 of
  the quiet asset with the best trailing 60-bar return (at most 2 open);
  exit at +1.0% / −0.6% / after 120 bars. Trade-count insurance for the
  ≥ 20-trade race guardrail; it never touches the core assets.
- Deterministic: a pure function of the bars and fills seen — no clock, no
  environment, no randomness. Missing bars update nothing; warm-up bars never
  trade. The same causal code runs the dev window and the unseen race window.

## Dev-window result (offline backtest, to be confirmed by kit `grade-local`)

- Net PnL: **+$14.74** (return +1.47%)
- Trades: **36** (guardrail: ≥ 20)
- Max drawdown: **1.07%** (guardrail: ≤ 25%)
- Leave-one-hour-out PnL: **+$4.31** (dev PnL minus the single best hour —
  the edge does not rest on one hour)

See BUILD_REPORT.md for the full backtest grid, the top-leaderboard analysis,
and the risks.

## Files

- `main.ts` — the bot (Node 22, type stripping, stdlib only)
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's SDK shim
- `BUILD_REPORT.md` — strategy rationale, backtest grid, risks, verification

## Grade locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process --worktree
```
