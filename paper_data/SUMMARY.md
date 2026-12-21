# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T07:11:31Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 19. Pools on watchlist: 32.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6113 | 14% | -60.2% | -62 to -59 | -368415 |
| all momentum | 6149 | 14% | -59.9% | -62 to -58 | -369106 |
| control | 6857 | 7% | -19.0% | -20 to -18 | -130968 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 219 | 25% | -41.5% | -48 to -34 | -9097 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6128, 14%) | -19% (6857, 7%) | -14% (67, 25%) | -41% (219, 25%) |
| wide_sl50_tp100 | -60% (6128, 15%) | -19% (6857, 7%) | -12% (67, 30%) | -42% (219, 25%) |
| sl30_tp50 | -63% (6128, 15%) | -19% (6857, 8%) | -17% (67, 33%) | -42% (219, 25%) |
| sl50_tp50 | -63% (6128, 17%) | -19% (6857, 8%) | -16% (67, 37%) | -42% (219, 26%) |
| no_stop_tp100 | -60% (6128, 15%) | -19% (6857, 8%) | -13% (67, 30%) | -42% (219, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 176440. Outcomes:

- missed_window: 109642
- low_liquidity: 33054
- proven_liquidity_gone: 15472
- no_momentum: 6909
- research_failed: 6122
- simulated failed buy: 2388
- proven_low_volume: 2189
- proven_price_collapsed_or_parabolic: 236
- proven: 221
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1440 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
