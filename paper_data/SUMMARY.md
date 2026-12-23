# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T16:56:43Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 17. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6387 | 14% | -59.8% | -61 to -58 | -382415 |
| all momentum | 6423 | 14% | -59.6% | -61 to -58 | -383106 |
| control | 7152 | 7% | -18.9% | -20 to -18 | -135748 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 230 | 25% | -40.4% | -48 to -33 | -9310 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6402, 14%) | -19% (7152, 7%) | -14% (67, 25%) | -40% (230, 25%) |
| wide_sl50_tp100 | -59% (6402, 15%) | -19% (7152, 7%) | -12% (67, 30%) | -41% (230, 26%) |
| sl30_tp50 | -62% (6402, 16%) | -19% (7152, 8%) | -17% (67, 33%) | -40% (230, 26%) |
| sl50_tp50 | -62% (6402, 17%) | -19% (7152, 8%) | -16% (67, 37%) | -41% (230, 27%) |
| no_stop_tp100 | -59% (6402, 15%) | -19% (7152, 8%) | -13% (67, 30%) | -41% (230, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 184617. Outcomes:

- missed_window: 114167
- low_liquidity: 35038
- proven_liquidity_gone: 16380
- no_momentum: 7209
- research_failed: 6391
- simulated failed buy: 2481
- proven_low_volume: 2266
- proven_price_collapsed_or_parabolic: 242
- proven: 230
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1500 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
