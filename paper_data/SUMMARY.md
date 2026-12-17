# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-17T02:16:30Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 23. Pools on watchlist: 65.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5591 | 13% | -60.9% | -63 to -59 | -341209 |
| all momentum | 5622 | 14% | -60.7% | -62 to -59 | -341852 |
| control | 6253 | 7% | -19.2% | -20 to -18 | -120874 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 196 | 24% | -40.2% | -48 to -33 | -7905 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5601, 14%) | -19% (6253, 7%) | -13% (63, 27%) | -40% (196, 24%) |
| wide_sl50_tp100 | -61% (5601, 15%) | -19% (6253, 7%) | -11% (63, 32%) | -40% (196, 25%) |
| sl30_tp50 | -64% (5601, 15%) | -19% (6253, 8%) | -15% (63, 35%) | -40% (196, 25%) |
| sl50_tp50 | -63% (5601, 17%) | -20% (6253, 8%) | -15% (63, 40%) | -41% (196, 26%) |
| no_stop_tp100 | -61% (5601, 15%) | -20% (6253, 7%) | -12% (63, 32%) | -40% (196, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 161265. Outcomes:

- missed_window: 100813
- low_liquidity: 29910
- proven_liquidity_gone: 13803
- no_momentum: 6307
- research_failed: 5604
- simulated failed buy: 2184
- proven_low_volume: 2041
- proven_price_collapsed_or_parabolic: 219
- proven: 196
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1336 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
