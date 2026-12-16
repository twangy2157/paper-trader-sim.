# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-16T21:23:16Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 23. Pools on watchlist: 49.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5552 | 13% | -61.0% | -63 to -59 | -338929 |
| all momentum | 5583 | 14% | -60.7% | -62 to -59 | -339572 |
| control | 6228 | 7% | -19.2% | -20 to -18 | -120334 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 193 | 25% | -40.8% | -48 to -34 | -7896 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5562, 14%) | -19% (6228, 7%) | -13% (63, 27%) | -41% (193, 25%) |
| wide_sl50_tp100 | -61% (5562, 15%) | -19% (6228, 7%) | -11% (63, 32%) | -41% (193, 25%) |
| sl30_tp50 | -64% (5562, 15%) | -19% (6228, 8%) | -15% (63, 35%) | -41% (193, 25%) |
| sl50_tp50 | -63% (5562, 17%) | -20% (6228, 8%) | -15% (63, 40%) | -41% (193, 26%) |
| no_stop_tp100 | -61% (5562, 15%) | -20% (6228, 7%) | -12% (63, 32%) | -41% (193, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 160470. Outcomes:

- missed_window: 100363
- low_liquidity: 29744
- proven_liquidity_gone: 13718
- no_momentum: 6279
- research_failed: 5566
- simulated failed buy: 2172
- proven_low_volume: 2029
- proven_price_collapsed_or_parabolic: 218
- proven: 195
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1329 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
