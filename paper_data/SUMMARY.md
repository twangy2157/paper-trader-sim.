# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-14T12:01:43Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 23. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5399 | 13% | -61.1% | -63 to -59 | -330542 |
| all momentum | 5430 | 13% | -60.9% | -63 to -59 | -331185 |
| control | 6103 | 7% | -19.4% | -20 to -18 | -118809 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 190 | 25% | -40.4% | -48 to -33 | -7692 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5409, 13%) | -19% (6103, 7%) | -13% (61, 28%) | -40% (190, 25%) |
| wide_sl50_tp100 | -61% (5409, 15%) | -20% (6103, 7%) | -11% (61, 33%) | -41% (190, 26%) |
| sl30_tp50 | -64% (5409, 15%) | -20% (6103, 8%) | -16% (61, 36%) | -40% (190, 26%) |
| sl50_tp50 | -63% (5409, 17%) | -20% (6103, 8%) | -15% (61, 41%) | -41% (190, 26%) |
| no_stop_tp100 | -61% (5409, 15%) | -20% (6103, 7%) | -12% (61, 33%) | -41% (190, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 157163. Outcomes:

- missed_window: 98453
- low_liquidity: 29007
- proven_liquidity_gone: 13424
- no_momentum: 6157
- research_failed: 5412
- simulated failed buy: 2124
- proven_low_volume: 1998
- proven_price_collapsed_or_parabolic: 214
- proven: 190
- proven_no_uptrend: 92
- dip: 61
- research_passed: 31

Warning: 1305 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
