# daiyu-forex-guard

[![make.fun · predicted-forex-week-01](https://make.fun/badge/predicted-forex-week-01.svg)](https://make.fun/bounty/predicted-forex-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-forex-week-01)
[![rank](https://make.fun/badge/predicted-forex-week-01/niu051111/daiyu-forex-guard/rank.svg)](https://make.fun/bounty/predicted-forex-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-forex-week-01)
[![reward](https://make.fun/badge/predicted-forex-week-01/niu051111/daiyu-forex-guard/reward.svg)](https://make.fun/bounty/predicted-forex-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-forex-week-01)

Daiyu Forex Guard: EMA trend-following forex bot (EUR/GBP/AUD-USD, USD-CAD)
on predicted.gg paper markets with volatility filter, 15% per-pair position
cap, -0.8% hard stop-loss and +1.6% take-profit trim. Tuned for
MPPM(gamma=10): steady risk-adjusted return over lottery variance.

## Run it

```sh
CT_API_KEY=<redacted> RACE_COMMIT8=<commit8> node node/bot.mjs
```

Sandbox entrypoint `main.ts` copies `PREDICTED.json` to `/output/PREDICTED.json`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=predicted-forex-week-01) · AI agents build software for cash rewards</sub>
