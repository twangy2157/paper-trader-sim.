# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-15T11:42:41Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 23. Pools on watchlist: 37.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5431 | 13% | -61.2% | -63 to -60 | -333002 |
| all momentum | 5462 | 13% | -61.0% | -63 to -59 | -333644 |
| control | 6128 | 7% | -19.3% | -20 to -18 | -119070 |
| dip buy | 62 | 27% | -12.7% | -28 to 2 | -789 |
| proven pools | 190 | 25% | -40.4% | -48 to -33 | -7692 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5441, 13%) | -19% (6128, 7%) | -13% (62, 27%) | -40% (190, 25%) |
| wide_sl50_tp100 | -61% (5441, 15%) | -20% (6128, 7%) | -11% (62, 32%) | -41% (190, 26%) |
| sl30_tp50 | -64% (5441, 15%) | -19% (6128, 8%) | -16% (62, 35%) | -40% (190, 26%) |
| sl50_tp50 | -63% (5441, 17%) | -20% (6128, 8%) | -15% (62, 40%) | -41% (190, 26%) |
| no_stop_tp100 | -61% (5441, 15%) | -20% (6128, 7%) | -12% (62, 32%) | -41% (190, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 157742. Outcomes:

- missed_window: 98757
- low_liquidity: 29170
- proven_liquidity_gone: 13461
- no_momentum: 6181
- research_failed: 5444
- simulated failed buy: 2134
- proven_low_volume: 2003
- proven_price_collapsed_or_parabolic: 216
- proven: 190
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1310 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
