# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-08T06:12:32Z. Bankroll cash (research-selected trades): 346.7171027288113. Open positions: 28. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 29 | 28% | -22.4% | -44 to 0 | -653 |
| momentum, not picked | 4894 | 13% | -62.3% | -64 to -61 | -305354 |
| all momentum | 4923 | 13% | -62.1% | -64 to -60 | -306008 |
| control | 5680 | 6% | -19.4% | -20 to -18 | -110747 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 168 | 27% | -39.0% | -47 to -31 | -6560 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4902, 13%) | -19% (5680, 6%) | -15% (55, 27%) | -39% (168, 27%) |
| wide_sl50_tp100 | -62% (4902, 14%) | -20% (5680, 7%) | -15% (55, 31%) | -40% (168, 27%) |
| sl30_tp50 | -65% (4902, 15%) | -20% (5680, 7%) | -16% (55, 36%) | -39% (168, 28%) |
| sl50_tp50 | -64% (4902, 16%) | -20% (5680, 8%) | -18% (55, 40%) | -40% (168, 28%) |
| no_stop_tp100 | -62% (4902, 15%) | -20% (5680, 7%) | -16% (55, 31%) | -41% (168, 27%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 147270. Outcomes:

- missed_window: 93232
- low_liquidity: 26458
- proven_liquidity_gone: 12552
- no_momentum: 5736
- research_failed: 4910
- simulated failed buy: 1962
- proven_low_volume: 1886
- proven_price_collapsed_or_parabolic: 201
- proven: 168
- proven_no_uptrend: 81
- dip: 55
- research_passed: 29

Warning: 1209 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
