# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-16T11:07:40Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 16. Pools on watchlist: 44.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5530 | 13% | -61.0% | -63 to -59 | -337808 |
| all momentum | 5561 | 14% | -60.8% | -62 to -59 | -338451 |
| control | 6207 | 7% | -19.3% | -20 to -18 | -120045 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 192 | 25% | -40.5% | -48 to -33 | -7796 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5540, 14%) | -19% (6207, 7%) | -13% (63, 27%) | -41% (192, 25%) |
| wide_sl50_tp100 | -61% (5540, 15%) | -19% (6207, 7%) | -11% (63, 32%) | -41% (192, 26%) |
| sl30_tp50 | -64% (5540, 15%) | -19% (6207, 8%) | -15% (63, 35%) | -41% (192, 26%) |
| sl50_tp50 | -63% (5540, 17%) | -20% (6207, 8%) | -15% (63, 40%) | -41% (192, 26%) |
| no_stop_tp100 | -61% (5540, 15%) | -20% (6207, 7%) | -12% (63, 32%) | -41% (192, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 159596. Outcomes:

- missed_window: 99762
- low_liquidity: 29593
- proven_liquidity_gone: 13660
- no_momentum: 6257
- research_failed: 5539
- simulated failed buy: 2163
- proven_low_volume: 2025
- proven_price_collapsed_or_parabolic: 218
- proven: 193
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1322 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
