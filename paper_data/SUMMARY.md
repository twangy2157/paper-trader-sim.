# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-30T05:02:09Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 21. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7266 | 14% | -57.7% | -59 to -56 | -419585 |
| all momentum | 7304 | 14% | -57.5% | -59 to -56 | -420353 |
| control | 7861 | 7% | -18.6% | -19 to -18 | -147209 |
| dip buy | 75 | 27% | -11.2% | -25 to 2 | -844 |
| proven pools | 285 | 26% | -42.7% | -49 to -36 | -12189 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7283, 14%) | -19% (7861, 7%) | -11% (75, 27%) | -43% (285, 26%) |
| wide_sl50_tp100 | -57% (7283, 15%) | -19% (7861, 8%) | -8% (75, 32%) | -43% (285, 26%) |
| sl30_tp50 | -60% (7283, 16%) | -19% (7861, 8%) | -15% (75, 33%) | -43% (285, 26%) |
| sl50_tp50 | -60% (7283, 17%) | -19% (7861, 9%) | -14% (75, 39%) | -44% (285, 27%) |
| no_stop_tp100 | -57% (7283, 15%) | -19% (7861, 8%) | -9% (75, 32%) | -43% (285, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 210740. Outcomes:

- missed_window: 130188
- low_liquidity: 40379
- proven_liquidity_gone: 18978
- no_momentum: 7915
- research_failed: 7273
- simulated failed buy: 2726
- proven_low_volume: 2479
- proven: 289
- proven_price_collapsed_or_parabolic: 275
- proven_no_uptrend: 125
- dip: 75
- research_passed: 38

Warning: 1634 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
