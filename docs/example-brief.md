# Example brief — real output of `python3 main.py`

Run on the bundled fixture snapshot (`data/sample_snapshot.json`), 2026-12-08. Five of six checks fire, so the verdict is ACTIONABLE and five alerts are raised (a second run inside the 6h cooldown suppresses them — see the dedup note in `main.py`).

```
================================================================
DAILY SOLANA RESEARCH BRIEF
Run: 2026-12-08 00:15 UTC   Source: fixture snapshot (deterministic, offline)
================================================================

MARKET SNAPSHOT
  SOL price:      $214.85 (+6.20% 24h)
  24h volume:     $4,820,000,000 (30d median $2,010,000,000)
  DEX volume:     $1,240,000,000
  TVL:            $9,850,000,000 (+3.10% 24h)
  Active addrs:   4,210,000
  Transactions:   68,400,000
  Funding rate:   +0.021% (prev -0.012%)
  Social:         184,500 mentions, sentiment z=+2.60

DAILY CHECKS (in order)
  1. [HIT ] SOL 24h price move: +6.20%  (trigger: |move| >= 5%)
  2. [HIT ] Volume vs 30d median: 2.40x  (trigger: >= 2x median)
  3. [ok  ] TVL 24h swing: +3.10%  (trigger: |swing| >= 8%)
  4. [HIT ] Largest whale transfer (24h): $2,400,000  (trigger: >= $1,000,000)
  5. [HIT ] Perp funding-rate flip: -0.012% -> +0.021%  (trigger: sign change across 0)
  6. [HIT ] Social sentiment spike: z=+2.60 (184,500 mentions)  (trigger: |z| >= 2)

SIGNAL SCORE: 5 of 6 checks fired
VERDICT: ACTIONABLE — >=2 agreeing signals or one >3 sigma.

ALERTS
  ! ALERT [price_move] SOL 24h price move: +6.20% -> Telegram webhook + alerts.log
  ! ALERT [volume_spike] Volume vs 30d median: 2.40x -> Telegram webhook + alerts.log
  ! ALERT [whale_transfer] Largest whale transfer (24h): $2,400,000 -> Telegram webhook + alerts.log
  ! ALERT [funding_flip] Perp funding-rate flip: -0.012% -> +0.021% -> Telegram webhook + alerts.log
  ! ALERT [sentiment_spike] Social sentiment spike: z=+2.60 (184,500 mentions) -> Telegram webhook + alerts.log
  Daily digest: 18:00 UTC summarises all suppressed + fired signals.

FORMULA (as written to output/entry.txt):
DAILY SOLANA RESEARCH FORMULA. 06:00 UTC cron runs Python: 1) Pull CoinGecko price+volume, Birdeye DEX volume, DefiLlama TVL, Helius/Solscan on-chain (active addresses, tx count, whale >$1M), Santiment sentiment, Jupiter funding. 2) Rule-based scorer: SOL ±5% 24h, volume >2x 30d median, TVL swing >8%, funding flip, sentiment >2σ. 3) Alert only ≥2 agreeing signals or one >3σ; Telegram webhook + log. 4) Dedup: 6h cooldown per signal key, digest 18:00, no repeats. 5) Fail-safe: 30 calls/min, 3 retries with backoff, cached fallback, missing data flagged LOUD, never silent; free APIs only.

[entry.txt] 591 chars -> /output/entry.txt, /home/hatch/workspace/makefun-solana-research-formula-20261208/output/entry.txt
```
