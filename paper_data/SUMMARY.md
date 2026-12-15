# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-15T15:08:12Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 15. Pools on watchlist: 64.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5472 | 13% | -61.1% | -63 to -60 | -335102 |
| all momentum | 5503 | 13% | -60.9% | -63 to -59 | -335744 |
| control | 6157 | 7% | -19.3% | -20 to -18 | -119238 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 190 | 25% | -40.4% | -48 to -33 | -7692 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5482, 13%) | -19% (6157, 7%) | -13% (63, 27%) | -40% (190, 25%) |
| wide_sl50_tp100 | -61% (5482, 15%) | -19% (6157, 7%) | -11% (63, 32%) | -41% (190, 26%) |
| sl30_tp50 | -64% (5482, 15%) | -19% (6157, 8%) | -15% (63, 35%) | -40% (190, 26%) |
| sl50_tp50 | -63% (5482, 17%) | -20% (6157, 8%) | -15% (63, 40%) | -41% (190, 26%) |
| no_stop_tp100 | -61% (5482, 15%) | -20% (6157, 7%) | -12% (63, 32%) | -41% (190, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 158421. Outcomes:

- missed_window: 99115
- low_liquidity: 29321
- proven_liquidity_gone: 13551
- no_momentum: 6208
- research_failed: 5479
- simulated failed buy: 2141
- proven_low_volume: 2011
- proven_price_collapsed_or_parabolic: 218
- proven: 191
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1315 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
