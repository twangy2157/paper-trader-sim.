# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-15T12:04:14Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 14. Pools on watchlist: 22.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5435 | 13% | -61.2% | -63 to -60 | -333167 |
| all momentum | 5466 | 13% | -61.0% | -63 to -59 | -333809 |
| control | 6134 | 7% | -19.3% | -20 to -18 | -118985 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 190 | 25% | -40.4% | -48 to -33 | -7692 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5445, 13%) | -19% (6134, 7%) | -13% (63, 27%) | -40% (190, 25%) |
| wide_sl50_tp100 | -61% (5445, 15%) | -20% (6134, 7%) | -11% (63, 32%) | -41% (190, 26%) |
| sl30_tp50 | -64% (5445, 15%) | -19% (6134, 8%) | -15% (63, 35%) | -40% (190, 26%) |
| sl50_tp50 | -63% (5445, 17%) | -20% (6134, 8%) | -15% (63, 40%) | -41% (190, 26%) |
| no_stop_tp100 | -61% (5445, 15%) | -20% (6134, 7%) | -12% (63, 32%) | -41% (190, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 157804. Outcomes:

- missed_window: 98793
- low_liquidity: 29188
- proven_liquidity_gone: 13467
- no_momentum: 6181
- research_failed: 5446
- simulated failed buy: 2134
- proven_low_volume: 2003
- proven_price_collapsed_or_parabolic: 216
- proven: 190
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1310 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
