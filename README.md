> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# ETF Dollar-Cost Averaging Quant Strategy — Unified Main Repository

![License](https://img.shields.io/badge/License-MIT-blue) ![Python](https://img.shields.io/badge/Python-3.8+-green) ![Status](https://img.shields.io/badge/Status-v3.3定稿-brightgreen)

> A complete quantitative system for monthly A-share ETF dollar-cost averaging + score-based tiers + rebalancing rotation.
> Production scripts / backtest engine / research records / data cache / domain rules are all managed in one place.
> Validated through 25+ rounds of systematic backtesting (dual-period out-of-sample + randomized controls + parameter plateau tests + engine audit).

## The Strategy in One Sentence

**5 ETFs, 70/30 block isolation, three actions at the start of every month (tiered DCA / score rotation / premium gate), no take-profit point.**

## Portfolio and Rules

| Block | Holdings | Monthly budget (10k monthly income) | Mechanism |
|------|------|--------|------|
| Basic allocation 70% | Nasdaq ETF (513100) + Dividend Low-Vol ETF (512890) + Soybean Meal ETF (159985) | 2,333 yuan each | Equal-amount DCA + 30% score rotation (soybean meal does not participate in rotation; commodity insurance) |
| Cyclical satellite 30% | AI ETF (159819) + Gold ETF (518880) | 1,500 yuan each | S3 tiers + 15% score rotation |

### Three Things to Do at the Start of Every Month

```
① DCA   New money goes in by score tier (cyclical satellite)
        ≥90 pts→3x │ ≥70 pts→2x │ ≥50 pts→1x │ <50 pts→0.25x
        Score = MA60 deviation (50) + 60-day momentum (30) + BOLL position (20) (contrarian indicator; high score = oversold)

② Rotation   When the score gap ≥5, move allocation from the lower scorer to the higher scorer (rebalancing discipline)
        Basic allocation moves 30% of holdings (Nasdaq vs Dividend Low-Vol only); cyclical satellite moves 15% of holdings
        Mechanism: relative-strength switching and harvesting within the same asset class (rebalancing premium)

③ Gate   When the Nasdaq premium >8%, switch to off-exchange subscription (fills at NAV, not a stop-buy)
```

## Repository Structure

```
etf-quant/
├── strategy/            # Production scripts (the only entry point for running)
│   ├── final_strategy.py        # Daily report (called by the 11:00 cron job; --refresh-data does an incremental cache refresh)
│   └── etf_quant_strategy.py    # Market data / index / premium toolkit (contains disproven legacy strategies, kept only for the record)
├── research/            # Backtest engine and research scripts
│   ├── engine/          # Core engine
│   │   ├── backtest_core.py     # ★ Unified engine (correct costs/warm-up/trade log/three-ledger conservation audit/premium gate with two bounds)
│   │   ├── explore_more.py      # Experiment driver layer (thin wrapper, no longer holds a copy of the engine)
│   │   ├── mixed_optimize.py    # Mixed-scenario engine (parameterized for existing + new capital)
│   │   ├── engine_audit.py      # Three-ledger conservation audit A-G (includes regression cases for known bugs)
│   │   ├── pool_orthogonal.py   # Orthogonal decomposition of pool definitions
│   │   ├── reserve_engine.py    # Cash-reserve engine
│   │   ├── freq_test.py         # DCA frequency comparison (with dual-tier minimum-commission sensitivity)
│   │   └── fetch_ohlcv.py       # Data fetching (repo cache/incremental update/full re-pull when dividends are detected)
│   └── momentum/        # Momentum rotation research series (replication/disproof of external strategies)
├── data/
│   └── ic_cache/        # Forward-adjusted OHLCV cache (Tencent; maintained incrementally by fetch_ohlcv)
├── rules/               # Copy of dev-harness domain rules (authoritative source at E:/dev-harness/domains/etf-quant/)
├── docs/
│   ├── 01-策略体系.md
│   ├── 02-验证报告.md           # includes the post-correction re-validation section (authoritative numbers), 2026-08-21
│   ├── 03-执行手册.md
│   └── 04-最终方案-v3.3.md      # premium gate removed + soybean meal kept at 1x
└── README.md
```

## Quick Start

```bash
# Daily report (auto-called by the 11:00 cron job)
C:/Anaconda3/python strategy/final_strategy.py --monthly-budget 3000

# Data update (incremental: only pull the tail of stale symbols; if overlapping prices disagree (dividend recalculation), automatically do a full re-pull)
C:/Anaconda3/python research/engine/fetch_ohlcv.py

# Engine audit (must run before releasing a new engine; seven checks A-G + regression cases for known bugs)
C:/Anaconda3/python research/engine/engine_audit.py
```

## Key Results at a Glance (post-fix engine baseline as of 2026-08-21; see the correction section in docs/02)

- Old 4-pool: pure DCA 17.2%/1.85 → rotation 20.8%/2.52 (**rotation gain +3.6pp**); sub-window 19.4%/2.17
- v3.3 current portfolio (gate removed): 19.11%/-6.6%/2.91 (finalized 2026-08-21 with real premium data)
- Reasonable annualized expectation unchanged at 8-12% (backtests include the exceptional 2025 market), out-of-sample Calmar expectation ~1.7
- 16 disproven directions unchanged (to avoid duplicate research); after the fix the momentum gap is even wider (ours 2.51 vs momentum 1.02)
- Engine audit: three-ledger conservation (cash ledger / share ledger / wealth conservation) + no look-ahead bias + bug regression cases
- ⚠️ 2026-08-21 fixed 4 engine bugs including the sell-cost sign; older figures such as 2.55/2.60 are void — the correction table in docs/02 is authoritative

## Disclaimer

This repository is for quantitative research and learning only and does not constitute investment advice. Historical backtests do not represent future returns.

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
