# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-11T11:58:42Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 16. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5152 | 13% | -61.6% | -63 to -60 | -318064 |
| all momentum | 5182 | 13% | -61.4% | -63 to -60 | -318752 |
| control | 5908 | 7% | -19.5% | -20 to -19 | -115462 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 181 | 25% | -40.1% | -48 to -32 | -7274 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5161, 13%) | -19% (5908, 7%) | -13% (61, 28%) | -40% (181, 25%) |
| wide_sl50_tp100 | -61% (5161, 15%) | -20% (5908, 7%) | -11% (61, 33%) | -40% (181, 26%) |
| sl30_tp50 | -64% (5161, 15%) | -20% (5908, 8%) | -16% (61, 36%) | -40% (181, 26%) |
| sl50_tp50 | -64% (5161, 17%) | -20% (5908, 8%) | -15% (61, 41%) | -40% (181, 27%) |
| no_stop_tp100 | -61% (5161, 15%) | -20% (5908, 7%) | -12% (61, 33%) | -40% (181, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 152813. Outcomes:

- missed_window: 96358
- low_liquidity: 27784
- proven_liquidity_gone: 12990
- no_momentum: 5960
- research_failed: 5160
- simulated failed buy: 2046
- proven_low_volume: 1942
- proven_price_collapsed_or_parabolic: 211
- proven: 181
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1264 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
