# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-31T16:10:16Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 7. Pools on watchlist: 177.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7431 | 14% | -57.5% | -59 to -56 | -427760 |
| all momentum | 7469 | 14% | -57.3% | -59 to -56 | -428528 |
| control | 8038 | 7% | -18.7% | -19 to -18 | -150830 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 296 | 27% | -42.0% | -48 to -36 | -12443 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7448, 14%) | -19% (8038, 7%) | -12% (77, 26%) | -42% (296, 27%) |
| wide_sl50_tp100 | -57% (7448, 15%) | -19% (8038, 8%) | -10% (77, 31%) | -42% (296, 28%) |
| sl30_tp50 | -60% (7448, 16%) | -19% (8038, 8%) | -16% (77, 32%) | -42% (296, 28%) |
| sl50_tp50 | -60% (7448, 17%) | -19% (8038, 8%) | -15% (77, 38%) | -42% (296, 29%) |
| no_stop_tp100 | -57% (7448, 15%) | -19% (8038, 8%) | -10% (77, 31%) | -42% (296, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 218649. Outcomes:

- missed_window: 135442
- low_liquidity: 41897
- proven_liquidity_gone: 19644
- no_momentum: 8085
- research_failed: 7435
- simulated failed buy: 2787
- proven_low_volume: 2538
- proven: 296
- proven_price_collapsed_or_parabolic: 284
- proven_no_uptrend: 126
- dip: 77
- research_passed: 38

Warning: 1673 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
