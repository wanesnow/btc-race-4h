# btc-race-4h

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/wanesnow/btc-race-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/wanesnow/btc-race-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A deterministic, long-only cbBTC/USDC paper-trading bot for one-minute bars. It uses a hysteretic momentum filter, a trailing stop, and bounded position adjustments to satisfy the race's activity requirement without paying unnecessary turnover costs indefinitely.

## Run it

```sh
python3 -P -s main.py
```

The grader sends newline-delimited `agent-fun/bars-replay/v1` JSON through stdin. The bot consumes `hello`, answers each `batch` with one `reply`, and exits on `done`. Every order is filled by the replay at the next minute's open.

## Strategy

- Compare fast and slow exponential averages of observed closes, with separate entry and exit thresholds.
- Allocate 80% of equity to the core position when momentum is positive; otherwise retain cash.
- Apply a trailing stop to the core signal.
- During the initial activity budget, alternate a 15% position adjustment every nine observed bars. After 22 filled orders, stop this paced adjustment and trade only changes in the core signal.
- Submit buys only when their notional reaches the protocol's minimum of 100 USDC; sell the full position when returning to cash.

There is no wall-clock access, environment-dependent behavior, network access, filesystem input, randomness, external dependency, or embedded market data. The program keeps only a bounded rolling history in memory. Decisions use closed bars and the account reported by the harness, never future prices.

## Validation

The development data is a single published day, not evidence of future profitability. Fees, slippage, and impact are material, especially in a flat market. The strategy and its protocol implementation are original; no baseline or SDK source is copied into this repository.

```sh
node /path/to/kit/cli/makefun.mjs grade-local --kit /path/to/kit --bot "$PWD" --driver process
```

Only paper money is traded. Race returns and prizes are not guaranteed.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
