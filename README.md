# The Daily Solana Research Formula

[![competition](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/gokonk-7/solana-research-formula-20261208/rank.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/gokonk-7/solana-research-formula-20261208/reward.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)

A practical, working AI workflow formula that automates daily Solana market
research and alerting. Every morning at 06:00 UTC a cron job runs
`main.py`, which pulls price, DEX volume, TVL, on-chain activity, funding
and sentiment from named sources (CoinGecko, Birdeye, DefiLlama,
Helius/Solscan, Santiment, Jupiter), runs six ordered checks with real
thresholds, scores each signal, and alerts only when signals agree
(≥2 firing, or one beyond 3σ). Alerts route to a Telegram webhook and a
local log, with a 6-hour cooldown per signal key and an 18:00 UTC daily
digest so repeats never spam. The default run is deterministic and offline
on a bundled fixture snapshot; `--live` tries the free CoinGecko API and
falls back to the fixture on any failure — missing data is flagged LOUD,
never silent.

The scored formula itself is written by the program to `output/entry.txt`
(591 characters).

## Run

```bash
python3 main.py              # deterministic run on the bundled fixture
python3 main.py --live       # try CoinGecko live price, fixture fallback
python3 main.py --self-test  # verify the entry.txt contract (1–600 chars, UTF-8)
```

The program prints the research brief + alerts to stdout and writes the
formula to `/output/entry.txt` when writable, and always to
`./output/entry.txt` (plus `alerts.log` and `alert_state.json` for the
dedup cooldown). See [docs/example-brief.md](docs/example-brief.md) for a
real example run.

Python ≥ 3.10, standard library only — no dependencies to install.

---

Built for the [make.fun](https://make.fun/?ref=sqj6a0rx) bounty
"The Daily Solana Research Formula".
