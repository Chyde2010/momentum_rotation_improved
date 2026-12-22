# Momentum Rotation Improved
## Enhanced Large-Cap Momentum Strategy — Paper Trading Portfolio

> Improved version of the Large-Cap US Momentum Rotation Strategy.
> Running in parallel with `momentum_rotation_test` to compare performance.
> Updated automatically every day at 08:15 UTC via GitHub Actions.

**Last updated:** 2026-12-22 15:49 UTC

---

## Three Improvements Over Baseline

| # | Improvement | Purpose |
|---|-------------|---------|
| 1 | **Market Regime Filter** — SPY 200-day SMA | Reduces drawdown in bear markets |
| 2 | **Composite Momentum Signal** — weighted 1/3/6/12-month | More robust signal than 12-month only |
| 3 | **Volatility Filter** — excludes top 20% most volatile | Removes names that crash hardest |

---

## Current Market Regime

**🔴 REDUCED — SPY below 200-SMA, 50% position sizes, rest in cash**

The regime filter checks SPY against its 200-day moving average daily.
When below, position sizes are halved and the rest is held in cash.

---

## Portfolio Performance

| Metric | Value |
|--------|-------|
| Starting NAV | $10,000.00 |
| Current NAV | $8,780.95 |
| Total return | -12.19% |
| CAGR (annualised) | -24.48% |
| Sharpe ratio | -2.007 |
| Max drawdown | -14.6% |
| Total trades | 37 |
| Days running | 169 |
| Last rebalance | 2026-12-02 |
| Current regime | REDUCED |

---

## Current Holdings

| Symbol | Entry Date | Entry Price | Current Price | Value | Unrealised | Composite Momentum |
|--------|-----------|------------|--------------|-------|------------|-------------------|
| AMGN | 2026-11-02 | $466.28 | $470.17 | $1,410.51 | +0.8% | +29.92% |
| GILD | 2026-11-02 | $170.00 | $160.69 | $1,446.21 | -5.5% | +32.21% |
| BDX | 2026-12-02 | $213.43 | $207.60 | $1,453.20 | -2.7% | +36.22% |
| REGN | 2026-12-02 | $977.83 | $1033.07 | $1,033.07 | +5.7% | +33.06% |
| CSX | 2026-12-02 | $52.04 | $48.44 | $1,501.49 | -6.9% | +25.80% |

**Cash:** $1,936.47
*(Cash above normal levels indicates regime filter is active)*

---

## Recent Trades (last 10)

| Date | Action | Symbol | Shares | Price | Value | Composite Momentum |
|------|--------|--------|--------|-------|-------|-------------------|
| 2026-11-02 | SELL | TMO | 2 | $685.83 | $1,371.66 | +27.66% |
| 2026-11-02 | BUY | AMGN | 3 | $466.28 | $1,398.84 | +41.82% |
| 2026-11-02 | BUY | XOM | 9 | $180.78 | $1,627.07 | +35.57% |
| 2026-11-02 | BUY | GILD | 9 | $170.00 | $1,530.05 | +34.60% |
| 2026-12-02 | SELL | TXN | 6 | $295.00 | $1,770.00 | +44.19% |
| 2026-12-02 | SELL | MRK | 11 | $141.10 | $1,552.10 | +45.01% |
| 2026-12-02 | SELL | XOM | 9 | $162.11 | $1,458.99 | +35.57% |
| 2026-12-02 | BUY | BDX | 7 | $213.43 | $1,494.01 | +36.22% |
| 2026-12-02 | BUY | REGN | 1 | $977.83 | $977.83 | +33.06% |
| 2026-12-02 | BUY | CSX | 31 | $52.04 | $1,613.24 | +25.80% |


---

## NAV History (last 10 days)

| Date | NAV | Daily Return | Holdings | Regime |
|------|-----|-------------|----------|--------|
| 2026-12-07 | $9,117.08 | -0.37% | 5 | REDUCED |
| 2026-12-08 | $9,057.81 | -0.65% | 5 | REDUCED |
| 2026-12-09 | $8,999.64 | -0.64% | 5 | REDUCED |
| 2026-12-11 | $8,999.64 | +0.00% | 5 | REDUCED |
| 2026-12-15 | $8,774.64 | -2.50% | 5 | REDUCED |
| 2026-12-16 | $8,774.64 | +0.00% | 5 | REDUCED |
| 2026-12-17 | $8,662.64 | -1.28% | 5 | REDUCED |
| 2026-12-18 | $8,685.71 | +0.27% | 5 | REDUCED |
| 2026-12-21 | $8,734.97 | +0.57% | 5 | REDUCED |
| 2026-12-22 | $8,780.95 | +0.53% | 5 | REDUCED |


---

## Composite Momentum Formula

Score = (1M return × 10%) + (3M return × 20%) + (6M return × 30%) + (12M return × 40%)

Weights reflect academic evidence that longer-term momentum is more predictive
but shorter-term signals add useful information at the margin.

---

## Comparison With Baseline

Both strategies start with $10,000 on the same date.
Check `momentum_rotation_test` for the baseline results.

Expected differences when improvements are working:
- **Lower drawdown** during bear markets (regime filter)
- **Different stock selection** (composite vs 12M, vol filter)
- **Cash allocation** visible when regime is REDUCED

---

## Repository Structure

```
momentum_rotation_improved/
├── .github/workflows/momentum_improved_update.yml
├── data/
│   ├── portfolio.csv
│   ├── nav_snapshots.csv
│   ├── trade_log.csv
│   └── state.json
├── src/momentum_improved_update.py
├── requirements.txt
└── README.md
```

---

*Paper trading only. Not investment advice. No real capital deployed.*
