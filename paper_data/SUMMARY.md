# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-16T07:35:12Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 19. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5491 | 13% | -61.0% | -63 to -59 | -335625 |
| all momentum | 5522 | 13% | -60.8% | -62 to -59 | -336268 |
| control | 6176 | 7% | -19.3% | -20 to -18 | -119521 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 191 | 25% | -40.2% | -48 to -32 | -7696 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5501, 14%) | -19% (6176, 7%) | -13% (63, 27%) | -40% (191, 25%) |
| wide_sl50_tp100 | -61% (5501, 15%) | -19% (6176, 7%) | -11% (63, 32%) | -40% (191, 26%) |
| sl30_tp50 | -64% (5501, 15%) | -19% (6176, 8%) | -15% (63, 35%) | -40% (191, 26%) |
| sl50_tp50 | -63% (5501, 17%) | -20% (6176, 8%) | -15% (63, 40%) | -41% (191, 26%) |
| no_stop_tp100 | -61% (5501, 15%) | -20% (6176, 7%) | -12% (63, 32%) | -40% (191, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 158838. Outcomes:

- missed_window: 99321
- low_liquidity: 29461
- proven_liquidity_gone: 13568
- no_momentum: 6228
- research_failed: 5502
- simulated failed buy: 2151
- proven_low_volume: 2012
- proven_price_collapsed_or_parabolic: 218
- proven: 191
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1317 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
