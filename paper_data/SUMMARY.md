# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-11T13:23:00Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 19. Pools on watchlist: 50.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5162 | 13% | -61.6% | -63 to -60 | -318676 |
| all momentum | 5192 | 13% | -61.4% | -63 to -60 | -319364 |
| control | 5920 | 7% | -19.5% | -20 to -19 | -115695 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 181 | 25% | -40.1% | -48 to -32 | -7274 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5171, 13%) | -19% (5920, 7%) | -13% (61, 28%) | -40% (181, 25%) |
| wide_sl50_tp100 | -61% (5171, 15%) | -20% (5920, 7%) | -11% (61, 33%) | -40% (181, 26%) |
| sl30_tp50 | -64% (5171, 15%) | -20% (5920, 8%) | -16% (61, 36%) | -40% (181, 26%) |
| sl50_tp50 | -64% (5171, 16%) | -20% (5920, 8%) | -15% (61, 41%) | -40% (181, 27%) |
| no_stop_tp100 | -61% (5171, 15%) | -20% (5920, 7%) | -12% (61, 33%) | -40% (181, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 153073. Outcomes:

- missed_window: 96474
- low_liquidity: 27865
- proven_liquidity_gone: 13021
- no_momentum: 5975
- research_failed: 5170
- simulated failed buy: 2049
- proven_low_volume: 1946
- proven_price_collapsed_or_parabolic: 211
- proven: 181
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1265 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
