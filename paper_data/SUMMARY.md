# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T23:34:41Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 15. Pools on watchlist: 28.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6533 | 14% | -59.7% | -61 to -58 | -390524 |
| all momentum | 6569 | 14% | -59.5% | -61 to -58 | -391216 |
| control | 7297 | 7% | -18.7% | -20 to -18 | -137372 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 236 | 25% | -40.5% | -48 to -34 | -9578 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6548, 14%) | -19% (7297, 7%) | -13% (68, 26%) | -40% (236, 25%) |
| wide_sl50_tp100 | -59% (6548, 15%) | -19% (7297, 8%) | -11% (68, 31%) | -41% (236, 25%) |
| sl30_tp50 | -62% (6548, 16%) | -19% (7297, 8%) | -16% (68, 34%) | -41% (236, 26%) |
| sl50_tp50 | -62% (6548, 17%) | -19% (7297, 8%) | -15% (68, 38%) | -41% (236, 27%) |
| no_stop_tp100 | -59% (6548, 15%) | -19% (7297, 8%) | -12% (68, 31%) | -42% (236, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 190205. Outcomes:

- missed_window: 117582
- low_liquidity: 36263
- proven_liquidity_gone: 16949
- no_momentum: 7348
- research_failed: 6541
- simulated failed buy: 2519
- proven_low_volume: 2301
- proven_price_collapsed_or_parabolic: 250
- proven: 236
- proven_no_uptrend: 112
- dip: 68
- research_passed: 36

Warning: 1525 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
