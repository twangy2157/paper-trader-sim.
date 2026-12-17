# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-17T14:32:36Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 25. Pools on watchlist: 44.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5642 | 14% | -60.8% | -62 to -59 | -343650 |
| all momentum | 5673 | 14% | -60.6% | -62 to -59 | -344293 |
| control | 6298 | 7% | -19.2% | -20 to -18 | -121529 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 197 | 24% | -40.5% | -48 to -33 | -8005 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5652, 14%) | -19% (6298, 7%) | -13% (63, 27%) | -41% (197, 24%) |
| wide_sl50_tp100 | -60% (5652, 15%) | -19% (6298, 7%) | -11% (63, 32%) | -41% (197, 25%) |
| sl30_tp50 | -63% (5652, 15%) | -19% (6298, 8%) | -15% (63, 35%) | -41% (197, 25%) |
| sl50_tp50 | -63% (5652, 17%) | -20% (6298, 8%) | -15% (63, 40%) | -41% (197, 25%) |
| no_stop_tp100 | -60% (5652, 15%) | -20% (6298, 7%) | -12% (63, 32%) | -41% (197, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 162436. Outcomes:

- missed_window: 101490
- low_liquidity: 30186
- proven_liquidity_gone: 13890
- no_momentum: 6354
- research_failed: 5655
- simulated failed buy: 2200
- proven_low_volume: 2056
- proven_price_collapsed_or_parabolic: 220
- proven: 197
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1344 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
