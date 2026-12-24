# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T06:58:11Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 22. Pools on watchlist: 61.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6456 | 14% | -59.7% | -61 to -58 | -386281 |
| all momentum | 6492 | 14% | -59.5% | -61 to -58 | -386973 |
| control | 7209 | 7% | -18.9% | -20 to -18 | -136648 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 232 | 25% | -40.6% | -48 to -34 | -9442 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6471, 14%) | -19% (7209, 7%) | -14% (67, 25%) | -41% (232, 25%) |
| wide_sl50_tp100 | -59% (6471, 15%) | -19% (7209, 7%) | -12% (67, 30%) | -41% (232, 25%) |
| sl30_tp50 | -62% (6471, 16%) | -19% (7209, 8%) | -17% (67, 33%) | -41% (232, 26%) |
| sl50_tp50 | -62% (6471, 17%) | -19% (7209, 8%) | -16% (67, 37%) | -41% (232, 27%) |
| no_stop_tp100 | -59% (6471, 15%) | -19% (7209, 8%) | -13% (67, 30%) | -42% (232, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 186927. Outcomes:

- missed_window: 115482
- low_liquidity: 35604
- proven_liquidity_gone: 16632
- no_momentum: 7264
- research_failed: 6467
- simulated failed buy: 2499
- proven_low_volume: 2287
- proven_price_collapsed_or_parabolic: 247
- proven: 232
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1512 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
