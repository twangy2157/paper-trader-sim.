# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-17T02:05:30Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 19. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5590 | 13% | -60.9% | -62 to -59 | -341205 |
| all momentum | 5621 | 14% | -60.7% | -62 to -59 | -341847 |
| control | 6252 | 7% | -19.2% | -20 to -18 | -120872 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 196 | 24% | -40.2% | -48 to -33 | -7905 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5600, 14%) | -19% (6252, 7%) | -13% (63, 27%) | -40% (196, 24%) |
| wide_sl50_tp100 | -61% (5600, 15%) | -19% (6252, 7%) | -11% (63, 32%) | -40% (196, 25%) |
| sl30_tp50 | -64% (5600, 15%) | -19% (6252, 8%) | -15% (63, 35%) | -40% (196, 25%) |
| sl50_tp50 | -63% (5600, 17%) | -20% (6252, 8%) | -15% (63, 40%) | -41% (196, 26%) |
| no_stop_tp100 | -61% (5600, 15%) | -20% (6252, 7%) | -12% (63, 32%) | -40% (196, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 161232. Outcomes:

- missed_window: 100800
- low_liquidity: 29902
- proven_liquidity_gone: 13799
- no_momentum: 6304
- research_failed: 5601
- simulated failed buy: 2183
- proven_low_volume: 2041
- proven_price_collapsed_or_parabolic: 219
- proven: 196
- proven_no_uptrend: 93
- dip: 63
- research_passed: 31

Warning: 1336 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
