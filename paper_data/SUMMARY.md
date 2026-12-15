# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-15T11:21:24Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 30. Pools on watchlist: 30.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5424 | 13% | -61.2% | -63 to -60 | -332303 |
| all momentum | 5455 | 13% | -60.9% | -63 to -59 | -332946 |
| control | 6124 | 7% | -19.4% | -20 to -18 | -119054 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 190 | 25% | -40.4% | -48 to -33 | -7692 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5434, 13%) | -19% (6124, 7%) | -13% (61, 28%) | -40% (190, 25%) |
| wide_sl50_tp100 | -61% (5434, 15%) | -20% (6124, 7%) | -11% (61, 33%) | -41% (190, 26%) |
| sl30_tp50 | -64% (5434, 15%) | -19% (6124, 8%) | -16% (61, 36%) | -40% (190, 26%) |
| sl50_tp50 | -63% (5434, 17%) | -20% (6124, 8%) | -15% (61, 41%) | -41% (190, 26%) |
| no_stop_tp100 | -61% (5434, 15%) | -20% (6124, 7%) | -12% (61, 33%) | -41% (190, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 157695. Outcomes:

- missed_window: 98733
- low_liquidity: 29152
- proven_liquidity_gone: 13461
- no_momentum: 6180
- research_failed: 5440
- simulated failed buy: 2134
- proven_low_volume: 2003
- proven_price_collapsed_or_parabolic: 216
- proven: 190
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1310 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
