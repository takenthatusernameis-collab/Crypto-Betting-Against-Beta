# ACTIVE PAPER STATUS — BAB $100 USDT

**🟢 ACTIVE · PAPER ONLY · NO LIVE ORDERS**

**Correct workflow:** [Open active workflow](https://github.com/takenthatusernameis-collab/Crypto-Betting-Against-Beta/actions/workflows/bab-paper-cycle.yml)

- Account: `mexc-usdt-forward-bab-100usdt-v1`
- Strategy generation: `crypto-bab-low-beta-long-high-beta-short-v1`
- Starting capital: **100.00000000 USDT**
- Account state: **INITIALIZED — FORWARD PAPER**
- Last report build: 2026-11-29 04:02:16 UTC
- Latest workflow run: [46222702003](https://github.com/takenthatusernameis-collab/Crypto-Betting-Against-Beta/actions/runs/46222702003) · run #21, attempt 1 · success · schedule
- Latest processed daily candle: 2026-11-28 00:00:00 UTC
- Latest account event: 2026-11-29 04:01:44 UTC
- Primary execution journal: [PAPER_TRADE_JOURNAL.md](PAPER_TRADE_JOURNAL.md)


## MEXC market-data coverage

- Coverage state: **READY**
- Active USDT-settled trading contracts: 1090
- Contracts with at least 60 aligned daily beta returns: 907
- Contracts excluded for insufficient rolling history: 183
- Latest completed daily bar (UTC ms): 1795824000000
- Portfolio decision status: `PAIR_REBUILT`

The full eligible USDT cross-section must pass the rolling-history, ticker and latest-bar gates before a daily portfolio decision.
The portfolio remains a paper simulation; all fills are simulated and no exchange orders are submitted.
\n### BAB daily ranking preview\n\nResearch ranks include assets excluded from executable sizing; execution eligibility is shown separately in exclusions.\n\n**Lowest-beta long candidates**\n- AKE_USDT: β(BTC)=-2.9004161256567014\n- SOXS_USDT: β(BTC)=-2.3286965318256367\n- SKDD_USDT: β(BTC)=-1.7018580409541153\n\n**Highest-beta short candidates**\n- SI_USDT: β(BTC)=4.3675152744359345\n- MSTU_USDT: β(BTC)=3.800089948879846\n- CATE_USDT: β(BTC)=3.1481156809262867
## Current performance

| Metric | Value |
|---|---:|
| Initial capital | 100.00000000 USDT |
| **NAV** | **106.56696020 USDT** |
| Total return | +6.567% |
| Cash | 106.54696020 USDT |
| Unrealized P&L | +0.02000000 USDT |
| Fees paid | 0.22003980 USDT |
| Confirmed funding | +0.00000000 USDT |
| Gross exposure | 1.963× NAV |
| Net exposure | 0.020× NAV |
| Current drawdown from risk-window peak | +0.000% |
| Lifetime / cross-session maximum drawdown | -19.604% |
| Worst risk-session maximum drawdown | -15.927% |
| Sharpe ratio | Unavailable — At least 30 daily returns are required |
| Sortino ratio | Unavailable — Requires at least 20 daily returns and 5 negative daily returns |
| Annualized daily volatility | Unavailable — At least 30 daily returns are required |

### Maximum drawdown by risk session

| Session start (UTC) | Starting NAV | Latest NAV | Max drawdown | Marks |
|---|---:|---:|---:|---:|
| 2026-11-26 00:00:00 UTC | 100.00000000 | 100.00000000 | +0.000% | 9 |
| 2026-11-26 22:22:32 UTC | 99.86839680 | 99.78739680 | -0.081% | 1 |
| 2026-11-27 00:00:00 UTC | 95.38639680 | 95.38639680 | +0.000% | 1 |
| 2026-11-27 02:20:07 UTC | 95.62560740 | 88.96560740 | -15.927% | 3 |
| 2026-11-28 00:00:00 UTC | 101.49560740 | 101.49560740 | +0.000% | 1 |
| 2026-11-28 02:19:14 UTC | 100.88824620 | 106.16424620 | +0.000% | 4 |
| 2026-11-29 00:00:00 UTC | 106.70224620 | 106.70224620 | +0.000% | 1 |
| 2026-11-29 04:01:56 UTC | 106.56696020 | 106.56696020 | +0.000% | 1 |

## Open positions

| Symbol | Side | Quantity | Entry price | Mark | Notional (USDT) |
|---|---|---:|---:|---:|---:|
| SOXS_USDT | long | 2 | 52.83 | 52.84 | 105.680000 |
| MSTU_USDT | short | 11 | 9.41 | 9.41 | 103.510000 |

## Primary path — equal exposure

The live forward-paper strategy sizes the long and short legs independently toward equal USDT notional (approximately 1× NAV per leg before lot rounding).

![Equal-exposure strategy equity curve](equal_exposure_equity_curve.svg)

## Alternative path — volatility-weighted sizing

This chart is a **visual-only counterfactual**, not an executed account. It reuses the primary strategy’s exact selected symbols, sides and rebalance timestamps; only the notional split changes. No alternative trade journal is created.

At each rebalance, the quieter leg receives the larger share using inverse 30-completed-day realized volatility. The leverage overlay is the ratio of equal-exposure pair volatility to the inverse-volatility pair’s base estimated volatility. It increases modeled gross exposure only when the alternative has lower estimated volatility. Estimates use only data available at that rebalance.

- Latest long / short allocation: **37.5% / 62.5%** of alternative gross notional.
- Latest volatility-matching leverage multiplier: **1.077×**.
- Estimated base volatility reduction before leverage: **+7.17%**.
- Volatility observations used: **30**; status: `RISK_MATCHED_INVERSE_VOLATILITY`.

![Inverse-volatility alternative equity curve](alternative_path_equity_curve.svg)

**Model limitations:** the counterfactual scales observed primary entry/exit fees and funding by shadow notional. It does not model additional nonlinear market impact, depth constraints, liquidation limits or exchange leverage caps for larger hypothetical exposure. It is not an executable leverage recommendation.

## Next workflow action

The complete eligible USDT cross-section passed the rolling-history and execution-data gates for the latest daily decision. The next ranking occurs after a new completed UTC daily candle.

The daily decision watermark is maintained by the persistent paper state. A new ranking is performed only after the next completed UTC daily candle and a passing rolling-window and execution-data gate.

## Historical separation

The v3 $50 USDT generation and its preliminary snapshots are archived and excluded from this account’s NAV, returns, equity curves and metrics. The immutable event ledger remains intact.

## Alternative-path reconstruction notes

- No reconstruction warnings.

This is the compact live status page. The former detailed v3 report is retained under `archive/2026-11-18/` for audit purposes only.
