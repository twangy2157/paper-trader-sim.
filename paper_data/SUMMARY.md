# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-12T23:20:51Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 29. Pools on watchlist: 74.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5242 | 13% | -61.3% | -63 to -60 | -322051 |
| all momentum | 5272 | 13% | -61.1% | -63 to -59 | -322739 |
| control | 5987 | 7% | -19.4% | -20 to -19 | -116712 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 186 | 25% | -41.2% | -49 to -34 | -7679 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5251, 13%) | -19% (5987, 7%) | -13% (61, 28%) | -41% (186, 25%) |
| wide_sl50_tp100 | -61% (5251, 15%) | -20% (5987, 7%) | -11% (61, 33%) | -41% (186, 25%) |
| sl30_tp50 | -64% (5251, 15%) | -20% (5987, 8%) | -16% (61, 36%) | -41% (186, 25%) |
| sl50_tp50 | -64% (5251, 17%) | -20% (5987, 8%) | -15% (61, 41%) | -42% (186, 26%) |
| no_stop_tp100 | -61% (5251, 15%) | -20% (5987, 7%) | -12% (61, 33%) | -41% (186, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 154545. Outcomes:

- missed_window: 97150
- low_liquidity: 28311
- proven_liquidity_gone: 13166
- no_momentum: 6042
- research_failed: 5260
- simulated failed buy: 2075
- proven_low_volume: 1962
- proven_price_collapsed_or_parabolic: 212
- proven: 186
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1280 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
