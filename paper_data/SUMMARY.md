# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-05T22:26:30Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 12. Pools on watchlist: 33.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4638 | 13% | -62.9% | -65 to -61 | -292054 |
| all momentum | 4665 | 13% | -62.6% | -64 to -61 | -292632 |
| control | 5439 | 6% | -19.4% | -20 to -18 | -105989 |
| dip buy | 51 | 27% | -13.9% | -30 to 3 | -713 |
| proven pools | 158 | 28% | -36.5% | -45 to -28 | -5786 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4644, 13%) | -19% (5439, 6%) | -14% (51, 27%) | -37% (158, 28%) |
| wide_sl50_tp100 | -63% (4644, 14%) | -20% (5439, 7%) | -14% (51, 31%) | -38% (158, 28%) |
| sl30_tp50 | -65% (4644, 15%) | -20% (5439, 7%) | -16% (51, 35%) | -36% (158, 29%) |
| sl50_tp50 | -65% (4644, 16%) | -20% (5439, 8%) | -17% (51, 39%) | -37% (158, 29%) |
| no_stop_tp100 | -62% (4644, 15%) | -20% (5439, 7%) | -13% (51, 31%) | -38% (158, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 142617. Outcomes:

- missed_window: 90800
- low_liquidity: 25387
- proven_liquidity_gone: 12106
- no_momentum: 5490
- research_failed: 4642
- simulated failed buy: 1879
- proven_low_volume: 1808
- proven_price_collapsed_or_parabolic: 190
- proven: 159
- proven_no_uptrend: 78
- dip: 51
- research_passed: 27

Warning: 1161 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
