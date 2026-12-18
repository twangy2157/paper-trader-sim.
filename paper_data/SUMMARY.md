# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T14:41:24Z. Bankroll cash (research-selected trades): 257.20648743230527. Open positions: 29. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5745 | 14% | -60.8% | -62 to -59 | -349668 |
| all momentum | 5776 | 14% | -60.6% | -62 to -59 | -350311 |
| control | 6437 | 7% | -19.2% | -20 to -18 | -124055 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 201 | 24% | -41.4% | -49 to -34 | -8338 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5755, 14%) | -19% (6437, 7%) | -13% (63, 27%) | -41% (201, 24%) |
| wide_sl50_tp100 | -60% (5755, 15%) | -19% (6437, 7%) | -11% (63, 32%) | -42% (201, 24%) |
| sl30_tp50 | -63% (5755, 15%) | -19% (6437, 8%) | -15% (63, 35%) | -41% (201, 24%) |
| sl50_tp50 | -63% (5755, 17%) | -19% (6437, 8%) | -15% (63, 40%) | -42% (201, 25%) |
| no_stop_tp100 | -60% (5755, 15%) | -20% (6437, 7%) | -12% (63, 32%) | -42% (201, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 166476. Outcomes:

- missed_window: 104208
- low_liquidity: 30800
- proven_liquidity_gone: 14278
- no_momentum: 6494
- research_failed: 5757
- simulated failed buy: 2238
- proven_low_volume: 2085
- proven_price_collapsed_or_parabolic: 222
- proven: 202
- proven_no_uptrend: 95
- dip: 65
- research_passed: 32

Warning: 1362 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
