# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-15T15:35:40Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 10. Pools on watchlist: 26.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5475 | 13% | -61.1% | -63 to -60 | -335208 |
| all momentum | 5506 | 13% | -60.9% | -63 to -59 | -335851 |
| control | 6162 | 7% | -19.3% | -20 to -18 | -119275 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 190 | 25% | -40.4% | -48 to -33 | -7692 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5485, 13%) | -19% (6162, 7%) | -13% (63, 27%) | -40% (190, 25%) |
| wide_sl50_tp100 | -61% (5485, 15%) | -19% (6162, 7%) | -11% (63, 32%) | -41% (190, 26%) |
| sl30_tp50 | -64% (5485, 15%) | -19% (6162, 8%) | -15% (63, 35%) | -40% (190, 26%) |
| sl50_tp50 | -63% (5485, 17%) | -20% (6162, 8%) | -15% (63, 40%) | -41% (190, 26%) |
| no_stop_tp100 | -61% (5485, 15%) | -20% (6162, 7%) | -12% (63, 32%) | -41% (190, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 158553. Outcomes:

- missed_window: 99200
- low_liquidity: 29347
- proven_liquidity_gone: 13568
- no_momentum: 6209
- research_failed: 5481
- simulated failed buy: 2141
- proven_low_volume: 2012
- proven_price_collapsed_or_parabolic: 218
- proven: 191
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1315 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
