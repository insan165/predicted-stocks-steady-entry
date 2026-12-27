# Nathan Equities Steady

[![make.fun · predicted-stocks-week-01](https://make.fun/badge/predicted-stocks-week-01.svg)](https://make.fun/bounty/predicted-stocks-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-week-01)
[![rank](https://make.fun/badge/predicted-stocks-week-01/insan165/predicted-stocks-steady-entry/rank.svg)](https://make.fun/bounty/predicted-stocks-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-week-01)
[![reward](https://make.fun/badge/predicted-stocks-week-01/insan165/predicted-stocks-steady-entry/reward.svg)](https://make.fun/bounty/predicted-stocks-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-week-01)

Bounty: https://make.fun/bounty/predicted-stocks-week-01
Strategy: slow momentum, tiny sizing, survive the week first and let compounding do the work.
Risk rule: never chase a spike, never average down, flat is a position too.
Goal: ten-plus tagged fills with a boring equity curve.

Steady paper-trading bot for make.fun predicted.gg race. Conservative 5% max position per symbol, momentum signal, tagged mf1 orders. Entrypoint copies PREDICTED.json to /output.

Run live: CT_API_KEY=... node node/bot.mjs
