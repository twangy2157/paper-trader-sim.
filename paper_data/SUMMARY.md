# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-12T06:55:12Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 38. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5185 | 13% | -61.6% | -63 to -60 | -319685 |
| all momentum | 5215 | 13% | -61.3% | -63 to -60 | -320373 |
| control | 5941 | 7% | -19.4% | -20 to -18 | -116015 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 183 | 25% | -40.2% | -48 to -33 | -7378 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5194, 13%) | -19% (5941, 7%) | -13% (61, 28%) | -40% (183, 25%) |
| wide_sl50_tp100 | -61% (5194, 15%) | -20% (5941, 7%) | -11% (61, 33%) | -40% (183, 26%) |
| sl30_tp50 | -64% (5194, 15%) | -20% (5941, 8%) | -16% (61, 36%) | -40% (183, 26%) |
| sl50_tp50 | -64% (5194, 16%) | -20% (5941, 8%) | -15% (61, 41%) | -41% (183, 26%) |
| no_stop_tp100 | -61% (5194, 15%) | -20% (5941, 7%) | -12% (61, 33%) | -40% (183, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 153559. Outcomes:

- missed_window: 96725
- low_liquidity: 27981
- proven_liquidity_gone: 13067
- no_momentum: 6002
- research_failed: 5206
- simulated failed buy: 2055
- proven_low_volume: 1948
- proven_price_collapsed_or_parabolic: 211
- proven: 183
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1267 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
