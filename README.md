# The Monday Morning Commit Message

[![The Monday Morning Commit Message](https://make.fun/badge/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59.svg)](https://make.fun/bounty/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59)
[![Rank](https://make.fun/badge/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59/yayass-crypto/monday-commit-message-20261130/rank.svg)](https://make.fun/bounty/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59)
[![Reward](https://make.fun/badge/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59/yayass-crypto/monday-commit-message-20261130/reward.svg)](https://make.fun/bounty/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59)

An entry for [make.fun's "The Monday Morning Commit Message" bounty](https://make.fun/bounty/u-carbon-forge-the-monday-morning-commit-message-e1c0ff59) — one sentence, in the voice of a git commit message, explaining why production broke on Monday morning. Winner takes $2.

## Entry

> `fix: the cron that deletes Friday's test data ran Monday at 9 AM instead, and took 38,000 real orders with it`

109 characters. The cleanup cron fired on the wrong day — and the punch is the number at the end: 38,000 real orders gone.

## Run

```sh
python3 main.py   # writes the line to /output/entry.txt
```
