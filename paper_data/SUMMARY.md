# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T07:09:36Z. Bankroll cash (research-selected trades): 380.4760972515195. Open positions: 16. Pools on watchlist: 33.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4667 | 13% | -62.8% | -64 to -61 | -293527 |
| all momentum | 4695 | 13% | -62.6% | -64 to -61 | -294146 |
| control | 5466 | 6% | -19.5% | -20 to -19 | -106931 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 162 | 28% | -36.7% | -45 to -28 | -5960 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4674, 13%) | -19% (5466, 6%) | -13% (53, 28%) | -37% (162, 28%) |
| wide_sl50_tp100 | -62% (4674, 14%) | -20% (5466, 7%) | -13% (53, 32%) | -38% (162, 28%) |
| sl30_tp50 | -65% (4674, 15%) | -20% (5466, 7%) | -14% (53, 38%) | -37% (162, 29%) |
| sl50_tp50 | -65% (4674, 16%) | -20% (5466, 8%) | -15% (53, 42%) | -38% (162, 29%) |
| no_stop_tp100 | -62% (4674, 15%) | -20% (5466, 7%) | -13% (53, 32%) | -38% (162, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 143362. Outcomes:

- missed_window: 91211
- low_liquidity: 25530
- proven_liquidity_gone: 12196
- no_momentum: 5519
- research_failed: 4673
- simulated failed buy: 1895
- proven_low_volume: 1824
- proven_price_collapsed_or_parabolic: 192
- proven: 163
- proven_no_uptrend: 78
- dip: 53
- research_passed: 28

Warning: 1169 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
