# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-12T07:48:42Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 20. Pools on watchlist: 21.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5200 | 13% | -61.4% | -63 to -60 | -319841 |
| all momentum | 5230 | 13% | -61.2% | -63 to -60 | -320530 |
| control | 5952 | 7% | -19.5% | -20 to -19 | -116321 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 183 | 25% | -40.2% | -48 to -33 | -7379 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5209, 13%) | -19% (5952, 7%) | -13% (61, 28%) | -40% (183, 25%) |
| wide_sl50_tp100 | -61% (5209, 15%) | -20% (5952, 7%) | -11% (61, 33%) | -40% (183, 26%) |
| sl30_tp50 | -64% (5209, 15%) | -20% (5952, 8%) | -16% (61, 36%) | -40% (183, 26%) |
| sl50_tp50 | -64% (5209, 17%) | -20% (5952, 8%) | -15% (61, 41%) | -41% (183, 26%) |
| no_stop_tp100 | -61% (5209, 15%) | -20% (5952, 7%) | -12% (61, 33%) | -40% (183, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 153708. Outcomes:

- missed_window: 96807
- low_liquidity: 28033
- proven_liquidity_gone: 13070
- no_momentum: 6005
- research_failed: 5211
- simulated failed buy: 2059
- proven_low_volume: 1948
- proven_price_collapsed_or_parabolic: 211
- proven: 183
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1269 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
