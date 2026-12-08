# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-08T07:05:11Z. Bankroll cash (research-selected trades): 346.7171027288113. Open positions: 15. Pools on watchlist: 25.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 29 | 28% | -22.4% | -44 to 0 | -653 |
| momentum, not picked | 4908 | 13% | -62.4% | -64 to -61 | -306593 |
| all momentum | 4937 | 13% | -62.1% | -64 to -60 | -307246 |
| control | 5692 | 6% | -19.4% | -20 to -18 | -111077 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 168 | 27% | -39.0% | -47 to -31 | -6560 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4916, 13%) | -19% (5692, 6%) | -15% (55, 27%) | -39% (168, 27%) |
| wide_sl50_tp100 | -62% (4916, 14%) | -20% (5692, 7%) | -15% (55, 31%) | -40% (168, 27%) |
| sl30_tp50 | -65% (4916, 15%) | -20% (5692, 7%) | -16% (55, 36%) | -39% (168, 28%) |
| sl50_tp50 | -65% (4916, 16%) | -20% (5692, 8%) | -18% (55, 40%) | -40% (168, 28%) |
| no_stop_tp100 | -62% (4916, 15%) | -20% (5692, 7%) | -16% (55, 31%) | -41% (168, 27%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 147425. Outcomes:

- missed_window: 93328
- low_liquidity: 26472
- proven_liquidity_gone: 12574
- no_momentum: 5743
- research_failed: 4914
- simulated failed buy: 1965
- proven_low_volume: 1892
- proven_price_collapsed_or_parabolic: 201
- proven: 170
- proven_no_uptrend: 82
- dip: 55
- research_passed: 29

Warning: 1210 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
