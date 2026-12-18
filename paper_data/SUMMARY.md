# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T13:48:41Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 21. Pools on watchlist: 43.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5741 | 14% | -60.7% | -62 to -59 | -349266 |
| all momentum | 5772 | 14% | -60.5% | -62 to -59 | -349909 |
| control | 6423 | 7% | -19.1% | -20 to -18 | -123544 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 201 | 24% | -41.4% | -49 to -34 | -8338 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5751, 14%) | -19% (6423, 7%) | -13% (63, 27%) | -41% (201, 24%) |
| wide_sl50_tp100 | -60% (5751, 15%) | -19% (6423, 7%) | -11% (63, 32%) | -42% (201, 24%) |
| sl30_tp50 | -63% (5751, 15%) | -19% (6423, 8%) | -15% (63, 35%) | -41% (201, 24%) |
| sl50_tp50 | -63% (5751, 17%) | -19% (6423, 8%) | -15% (63, 40%) | -42% (201, 25%) |
| no_stop_tp100 | -60% (5751, 15%) | -20% (6423, 7%) | -12% (63, 32%) | -42% (201, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 166300. Outcomes:

- missed_window: 104125
- low_liquidity: 30748
- proven_liquidity_gone: 14266
- no_momentum: 6483
- research_failed: 5746
- simulated failed buy: 2235
- proven_low_volume: 2085
- proven_price_collapsed_or_parabolic: 222
- proven: 201
- proven_no_uptrend: 95
- dip: 63
- research_passed: 31

Warning: 1362 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
