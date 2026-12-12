# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-12T22:48:38Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 16. Pools on watchlist: 22.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5241 | 13% | -61.3% | -63 to -60 | -321950 |
| all momentum | 5271 | 13% | -61.1% | -63 to -59 | -322639 |
| control | 5985 | 7% | -19.4% | -20 to -18 | -116691 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 186 | 25% | -41.2% | -49 to -34 | -7679 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5250, 13%) | -19% (5985, 7%) | -13% (61, 28%) | -41% (186, 25%) |
| wide_sl50_tp100 | -61% (5250, 15%) | -20% (5985, 7%) | -11% (61, 33%) | -41% (186, 25%) |
| sl30_tp50 | -64% (5250, 15%) | -20% (5985, 8%) | -16% (61, 36%) | -41% (186, 25%) |
| sl50_tp50 | -64% (5250, 17%) | -20% (5985, 8%) | -15% (61, 41%) | -42% (186, 26%) |
| no_stop_tp100 | -61% (5250, 15%) | -20% (5985, 7%) | -12% (61, 33%) | -41% (186, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 154480. Outcomes:

- missed_window: 97141
- low_liquidity: 28273
- proven_liquidity_gone: 13166
- no_momentum: 6036
- research_failed: 5250
- simulated failed buy: 2073
- proven_low_volume: 1962
- proven_price_collapsed_or_parabolic: 212
- proven: 186
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1278 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
