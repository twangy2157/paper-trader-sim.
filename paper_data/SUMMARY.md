# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T07:20:11Z. Bankroll cash (research-selected trades): 380.4760972515195. Open positions: 11. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4669 | 13% | -62.8% | -65 to -61 | -293728 |
| all momentum | 4697 | 13% | -62.6% | -64 to -61 | -294347 |
| control | 5471 | 6% | -19.5% | -20 to -19 | -107080 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 162 | 28% | -36.7% | -45 to -28 | -5960 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4676, 13%) | -19% (5471, 6%) | -13% (53, 28%) | -37% (162, 28%) |
| wide_sl50_tp100 | -62% (4676, 14%) | -20% (5471, 7%) | -13% (53, 32%) | -38% (162, 28%) |
| sl30_tp50 | -65% (4676, 15%) | -20% (5471, 7%) | -14% (53, 38%) | -37% (162, 29%) |
| sl50_tp50 | -65% (4676, 16%) | -20% (5471, 8%) | -15% (53, 42%) | -38% (162, 29%) |
| no_stop_tp100 | -62% (4676, 15%) | -20% (5471, 7%) | -13% (53, 32%) | -38% (162, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 143390. Outcomes:

- missed_window: 91230
- low_liquidity: 25537
- proven_liquidity_gone: 12196
- no_momentum: 5519
- research_failed: 4675
- simulated failed buy: 1895
- proven_low_volume: 1824
- proven_price_collapsed_or_parabolic: 192
- proven: 163
- proven_no_uptrend: 78
- dip: 53
- research_passed: 28

Warning: 1169 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
