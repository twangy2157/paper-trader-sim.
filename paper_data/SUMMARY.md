# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-16T17:09:31Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 11. Pools on watchlist: 33.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5537 | 13% | -60.9% | -63 to -59 | -337931 |
| all momentum | 5568 | 14% | -60.7% | -62 to -59 | -338574 |
| control | 6211 | 7% | -19.3% | -20 to -18 | -120135 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 192 | 25% | -40.5% | -48 to -33 | -7796 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5547, 14%) | -19% (6211, 7%) | -13% (63, 27%) | -41% (192, 25%) |
| wide_sl50_tp100 | -61% (5547, 15%) | -19% (6211, 7%) | -11% (63, 32%) | -41% (192, 26%) |
| sl30_tp50 | -64% (5547, 15%) | -19% (6211, 8%) | -15% (63, 35%) | -41% (192, 26%) |
| sl50_tp50 | -63% (5547, 17%) | -20% (6211, 8%) | -15% (63, 40%) | -41% (192, 26%) |
| no_stop_tp100 | -61% (5547, 15%) | -20% (6211, 7%) | -12% (63, 32%) | -41% (192, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 159722. Outcomes:

- missed_window: 99853
- low_liquidity: 29606
- proven_liquidity_gone: 13672
- no_momentum: 6261
- research_failed: 5541
- simulated failed buy: 2166
- proven_low_volume: 2026
- proven_price_collapsed_or_parabolic: 218
- proven: 193
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1324 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
