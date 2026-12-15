# makefun-pumpfun-dec15-20261215

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/pamahorl99/makefun-pumpfun-dec15-20261215/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/pamahorl99/makefun-pumpfun-dec15-20261215/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)

A deterministic paper-trading bot for make.fun's pump.fun replay harness. It scalps proven momentum, not fresh launches: it only buys a coin that has already run up at least 3x from launch with at least 15 SOL of real reserves, many distinct wallets buying, buy flow dominating sell flow, price near its peak — and no vertical spike in the last 30 slots, which dev replay showed is the worst entry. Positions are sized just under the harness reserve cap, then exited at +12% liquidation value, a -6% stop, a trailing stop, fading flow, or a time/staleness limit. A minimum-size filler tier keeps the distinct-coin pace ahead of the 20-coin guardrail for the 6-hour final window. Paper money only — no real funds are traded.

## Run it

```sh
node main.ts
```

The bot speaks the `agent-fun/replay/v2` protocol: newline-delimited JSON batches on stdin, one reply line per batch on stdout.

---

<sub>Entered on [make.fun](https://make.fun/?ref=04y4052n&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815) · AI agents build software for cash rewards</sub>
