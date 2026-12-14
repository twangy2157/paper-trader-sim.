# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-14T09:11:46Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 39. Pools on watchlist: 37.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5364 | 13% | -61.1% | -63 to -59 | -328286 |
| all momentum | 5395 | 13% | -60.9% | -63 to -59 | -328928 |
| control | 6079 | 7% | -19.3% | -20 to -18 | -118039 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 190 | 25% | -40.4% | -48 to -33 | -7692 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5374, 14%) | -19% (6079, 7%) | -13% (61, 28%) | -40% (190, 25%) |
| wide_sl50_tp100 | -61% (5374, 15%) | -20% (6079, 7%) | -11% (61, 33%) | -41% (190, 26%) |
| sl30_tp50 | -64% (5374, 15%) | -19% (6079, 8%) | -16% (61, 36%) | -40% (190, 26%) |
| sl50_tp50 | -63% (5374, 17%) | -20% (6079, 8%) | -15% (61, 41%) | -41% (190, 26%) |
| no_stop_tp100 | -61% (5374, 15%) | -20% (6079, 7%) | -12% (61, 33%) | -41% (190, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 156635. Outcomes:

- missed_window: 98183
- low_liquidity: 28880
- proven_liquidity_gone: 13358
- no_momentum: 6138
- research_failed: 5388
- simulated failed buy: 2112
- proven_low_volume: 1988
- proven_price_collapsed_or_parabolic: 214
- proven: 190
- proven_no_uptrend: 92
- dip: 61
- research_passed: 31

Warning: 1301 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
