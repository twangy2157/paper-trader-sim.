# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T03:38:13Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 25. Pools on watchlist: 43.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6302 | 14% | -60.0% | -61 to -58 | -378428 |
| all momentum | 6338 | 14% | -59.7% | -61 to -58 | -379119 |
| control | 7082 | 7% | -19.0% | -20 to -18 | -134830 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 225 | 25% | -40.8% | -48 to -33 | -9188 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6317, 14%) | -19% (7082, 7%) | -14% (67, 25%) | -41% (225, 25%) |
| wide_sl50_tp100 | -60% (6317, 15%) | -19% (7082, 7%) | -12% (67, 30%) | -41% (225, 25%) |
| sl30_tp50 | -63% (6317, 15%) | -19% (7082, 8%) | -17% (67, 33%) | -41% (225, 25%) |
| sl50_tp50 | -62% (6317, 17%) | -19% (7082, 8%) | -16% (67, 37%) | -42% (225, 26%) |
| no_stop_tp100 | -60% (6317, 15%) | -19% (7082, 8%) | -13% (67, 30%) | -41% (225, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 182282. Outcomes:

- missed_window: 112841
- low_liquidity: 34538
- proven_liquidity_gone: 16091
- no_momentum: 7139
- research_failed: 6314
- simulated failed buy: 2442
- proven_low_volume: 2240
- proven_price_collapsed_or_parabolic: 239
- proven: 225
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1476 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
