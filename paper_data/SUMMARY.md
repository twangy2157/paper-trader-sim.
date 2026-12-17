# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-17T03:00:30Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 20. Pools on watchlist: 44.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5601 | 13% | -60.9% | -63 to -59 | -341670 |
| all momentum | 5632 | 14% | -60.7% | -62 to -59 | -342313 |
| control | 6258 | 7% | -19.3% | -20 to -18 | -121090 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 196 | 24% | -40.2% | -48 to -33 | -7905 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5611, 14%) | -19% (6258, 7%) | -13% (63, 27%) | -40% (196, 24%) |
| wide_sl50_tp100 | -61% (5611, 15%) | -19% (6258, 7%) | -11% (63, 32%) | -40% (196, 25%) |
| sl30_tp50 | -63% (5611, 15%) | -19% (6258, 8%) | -15% (63, 35%) | -40% (196, 25%) |
| sl50_tp50 | -63% (5611, 17%) | -20% (6258, 8%) | -15% (63, 40%) | -41% (196, 26%) |
| no_stop_tp100 | -61% (5611, 15%) | -20% (6258, 7%) | -12% (63, 32%) | -40% (196, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 161457. Outcomes:

- missed_window: 100930
- low_liquidity: 29946
- proven_liquidity_gone: 13823
- no_momentum: 6313
- research_failed: 5610
- simulated failed buy: 2187
- proven_low_volume: 2045
- proven_price_collapsed_or_parabolic: 219
- proven: 196
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1338 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
