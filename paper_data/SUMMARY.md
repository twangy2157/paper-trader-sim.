# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-17T00:16:37Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 7. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5577 | 13% | -60.9% | -63 to -59 | -340309 |
| all momentum | 5608 | 14% | -60.7% | -62 to -59 | -340951 |
| control | 6240 | 7% | -19.2% | -20 to -18 | -120509 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 195 | 25% | -40.4% | -48 to -33 | -7904 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5587, 14%) | -19% (6240, 7%) | -13% (63, 27%) | -40% (195, 25%) |
| wide_sl50_tp100 | -61% (5587, 15%) | -19% (6240, 7%) | -11% (63, 32%) | -41% (195, 25%) |
| sl30_tp50 | -63% (5587, 15%) | -19% (6240, 8%) | -15% (63, 35%) | -40% (195, 25%) |
| sl50_tp50 | -63% (5587, 17%) | -20% (6240, 8%) | -15% (63, 40%) | -41% (195, 26%) |
| no_stop_tp100 | -61% (5587, 15%) | -20% (6240, 7%) | -12% (63, 32%) | -41% (195, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 160826. Outcomes:

- missed_window: 100584
- low_liquidity: 29801
- proven_liquidity_gone: 13761
- no_momentum: 6287
- research_failed: 5580
- simulated failed buy: 2175
- proven_low_volume: 2038
- proven_price_collapsed_or_parabolic: 218
- proven: 196
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1332 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
