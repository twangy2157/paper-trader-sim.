# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T17:22:26Z. Bankroll cash (research-selected trades): 447.72408457739937. Open positions: 20. Pools on watchlist: 54.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 32 | 31% | -17.1% | -38 to 4 | -552 |
| momentum, not picked | 5778 | 14% | -60.7% | -62 to -59 | -351493 |
| all momentum | 5810 | 14% | -60.5% | -62 to -59 | -352045 |
| control | 6469 | 7% | -19.2% | -20 to -18 | -124467 |
| dip buy | 65 | 26% | -13.4% | -28 to 1 | -877 |
| proven pools | 201 | 24% | -41.4% | -49 to -34 | -8338 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5789, 14%) | -19% (6469, 7%) | -13% (65, 26%) | -41% (201, 24%) |
| wide_sl50_tp100 | -60% (5789, 15%) | -19% (6469, 7%) | -12% (65, 31%) | -42% (201, 24%) |
| sl30_tp50 | -63% (5789, 15%) | -19% (6469, 8%) | -16% (65, 34%) | -41% (201, 24%) |
| sl50_tp50 | -63% (5789, 17%) | -19% (6469, 8%) | -16% (65, 38%) | -42% (201, 25%) |
| no_stop_tp100 | -60% (5789, 15%) | -20% (6469, 7%) | -13% (65, 31%) | -42% (201, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 167276. Outcomes:

- missed_window: 104698
- low_liquidity: 30962
- proven_liquidity_gone: 14352
- no_momentum: 6524
- research_failed: 5784
- simulated failed buy: 2247
- proven_low_volume: 2091
- proven_price_collapsed_or_parabolic: 222
- proven: 204
- proven_no_uptrend: 95
- dip: 65
- research_passed: 32

Warning: 1366 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
