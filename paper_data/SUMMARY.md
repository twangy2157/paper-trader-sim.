# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T21:47:25Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 12. Pools on watchlist: 49.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7127 | 14% | -57.8% | -59 to -56 | -412524 |
| all momentum | 7165 | 14% | -57.6% | -59 to -56 | -413292 |
| control | 7755 | 7% | -18.6% | -19 to -18 | -145118 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 278 | 26% | -42.3% | -49 to -36 | -11791 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7144, 14%) | -19% (7755, 7%) | -11% (74, 27%) | -42% (278, 26%) |
| wide_sl50_tp100 | -57% (7144, 15%) | -19% (7755, 8%) | -8% (74, 32%) | -43% (278, 26%) |
| sl30_tp50 | -60% (7144, 15%) | -19% (7755, 8%) | -15% (74, 34%) | -43% (278, 26%) |
| sl50_tp50 | -60% (7144, 17%) | -19% (7755, 8%) | -14% (74, 39%) | -43% (278, 27%) |
| no_stop_tp100 | -57% (7144, 15%) | -19% (7755, 8%) | -9% (74, 32%) | -43% (278, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 206249. Outcomes:

- missed_window: 127413
- low_liquidity: 39377
- proven_liquidity_gone: 18587
- no_momentum: 7806
- research_failed: 7131
- simulated failed buy: 2697
- proven_low_volume: 2454
- proven: 279
- proven_price_collapsed_or_parabolic: 271
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1617 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
