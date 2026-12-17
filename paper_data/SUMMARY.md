# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-17T04:48:42Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 27. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5614 | 14% | -60.9% | -62 to -59 | -342260 |
| all momentum | 5645 | 14% | -60.7% | -62 to -59 | -342903 |
| control | 6275 | 7% | -19.2% | -20 to -18 | -121209 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 196 | 24% | -40.2% | -48 to -33 | -7905 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5624, 14%) | -19% (6275, 7%) | -13% (63, 27%) | -40% (196, 24%) |
| wide_sl50_tp100 | -61% (5624, 15%) | -19% (6275, 7%) | -11% (63, 32%) | -40% (196, 25%) |
| sl30_tp50 | -63% (5624, 15%) | -19% (6275, 8%) | -15% (63, 35%) | -40% (196, 25%) |
| sl50_tp50 | -63% (5624, 17%) | -20% (6275, 8%) | -15% (63, 40%) | -41% (196, 26%) |
| no_stop_tp100 | -61% (5624, 15%) | -20% (6275, 7%) | -12% (63, 32%) | -40% (196, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 161860. Outcomes:

- missed_window: 101151
- low_liquidity: 30036
- proven_liquidity_gone: 13864
- no_momentum: 6328
- research_failed: 5631
- simulated failed buy: 2192
- proven_low_volume: 2053
- proven_price_collapsed_or_parabolic: 220
- proven: 197
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1340 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
