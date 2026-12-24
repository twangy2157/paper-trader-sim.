# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T18:01:42Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 16. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6519 | 14% | -59.7% | -61 to -58 | -389871 |
| all momentum | 6555 | 14% | -59.5% | -61 to -58 | -390562 |
| control | 7284 | 7% | -18.8% | -20 to -18 | -137282 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 234 | 25% | -41.1% | -48 to -35 | -9644 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6534, 14%) | -19% (7284, 7%) | -13% (68, 26%) | -41% (234, 25%) |
| wide_sl50_tp100 | -59% (6534, 15%) | -19% (7284, 8%) | -11% (68, 31%) | -42% (234, 25%) |
| sl30_tp50 | -62% (6534, 16%) | -19% (7284, 8%) | -16% (68, 34%) | -41% (234, 26%) |
| sl50_tp50 | -62% (6534, 17%) | -19% (7284, 8%) | -15% (68, 38%) | -42% (234, 26%) |
| no_stop_tp100 | -59% (6534, 15%) | -19% (7284, 8%) | -12% (68, 31%) | -42% (234, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 189511. Outcomes:

- missed_window: 117129
- low_liquidity: 36139
- proven_liquidity_gone: 16871
- no_momentum: 7336
- research_failed: 6525
- simulated failed buy: 2515
- proven_low_volume: 2296
- proven_price_collapsed_or_parabolic: 248
- proven: 236
- proven_no_uptrend: 112
- dip: 68
- research_passed: 36

Warning: 1522 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
