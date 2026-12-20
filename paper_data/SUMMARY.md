# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T02:33:12Z. Bankroll cash (research-selected trades): 359.2546102404776. Open positions: 19. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 34 | 29% | -18.7% | -40 to 2 | -641 |
| momentum, not picked | 5965 | 14% | -60.4% | -62 to -59 | -360647 |
| all momentum | 5999 | 14% | -60.1% | -62 to -59 | -361287 |
| control | 6672 | 7% | -19.1% | -20 to -18 | -127798 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 209 | 25% | -40.3% | -48 to -33 | -8431 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5978, 14%) | -19% (6672, 7%) | -14% (67, 25%) | -40% (209, 25%) |
| wide_sl50_tp100 | -60% (5978, 15%) | -19% (6672, 7%) | -12% (67, 30%) | -40% (209, 25%) |
| sl30_tp50 | -63% (5978, 15%) | -19% (6672, 8%) | -17% (67, 33%) | -41% (209, 25%) |
| sl50_tp50 | -63% (5978, 17%) | -19% (6672, 8%) | -16% (67, 37%) | -41% (209, 26%) |
| no_stop_tp100 | -60% (5978, 15%) | -19% (6672, 7%) | -13% (67, 30%) | -41% (209, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 172163. Outcomes:

- missed_window: 107318
- low_liquidity: 32076
- proven_liquidity_gone: 14964
- no_momentum: 6726
- research_failed: 5972
- simulated failed buy: 2322
- proven_low_volume: 2143
- proven_price_collapsed_or_parabolic: 229
- proven: 211
- proven_no_uptrend: 101
- dip: 67
- research_passed: 34

Warning: 1404 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
