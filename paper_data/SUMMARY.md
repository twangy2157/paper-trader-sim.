# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-16T18:54:10Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 8. Pools on watchlist: 39.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5541 | 13% | -61.0% | -63 to -59 | -338230 |
| all momentum | 5572 | 14% | -60.7% | -62 to -59 | -338873 |
| control | 6221 | 7% | -19.2% | -20 to -18 | -120110 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 193 | 25% | -40.8% | -48 to -34 | -7896 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5551, 14%) | -19% (6221, 7%) | -13% (63, 27%) | -41% (193, 25%) |
| wide_sl50_tp100 | -61% (5551, 15%) | -19% (6221, 7%) | -11% (63, 32%) | -41% (193, 25%) |
| sl30_tp50 | -64% (5551, 15%) | -19% (6221, 8%) | -15% (63, 35%) | -41% (193, 25%) |
| sl50_tp50 | -63% (5551, 17%) | -20% (6221, 8%) | -15% (63, 40%) | -41% (193, 26%) |
| no_stop_tp100 | -61% (5551, 15%) | -20% (6221, 7%) | -12% (63, 32%) | -41% (193, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 159993. Outcomes:

- missed_window: 100058
- low_liquidity: 29657
- proven_liquidity_gone: 13672
- no_momentum: 6269
- research_failed: 5545
- simulated failed buy: 2169
- proven_low_volume: 2026
- proven_price_collapsed_or_parabolic: 218
- proven: 193
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1326 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
