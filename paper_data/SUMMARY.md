# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-08T04:25:38Z. Bankroll cash (research-selected trades): 346.7171027288113. Open positions: 19. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 29 | 28% | -22.4% | -44 to 0 | -653 |
| momentum, not picked | 4881 | 13% | -62.2% | -64 to -60 | -304243 |
| all momentum | 4910 | 13% | -62.0% | -64 to -60 | -304896 |
| control | 5658 | 7% | -19.4% | -20 to -18 | -110328 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 168 | 27% | -39.0% | -47 to -31 | -6560 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4889, 13%) | -19% (5658, 7%) | -15% (55, 27%) | -39% (168, 27%) |
| wide_sl50_tp100 | -62% (4889, 14%) | -20% (5658, 7%) | -15% (55, 31%) | -40% (168, 27%) |
| sl30_tp50 | -65% (4889, 15%) | -20% (5658, 7%) | -16% (55, 36%) | -39% (168, 28%) |
| sl50_tp50 | -64% (4889, 16%) | -20% (5658, 8%) | -18% (55, 40%) | -40% (168, 28%) |
| no_stop_tp100 | -62% (4889, 15%) | -20% (5658, 7%) | -16% (55, 31%) | -41% (168, 27%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 146934. Outcomes:

- missed_window: 93065
- low_liquidity: 26388
- proven_liquidity_gone: 12508
- no_momentum: 5715
- research_failed: 4887
- simulated failed buy: 1957
- proven_low_volume: 1881
- proven_price_collapsed_or_parabolic: 200
- proven: 168
- proven_no_uptrend: 81
- dip: 55
- research_passed: 29

Warning: 1205 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
