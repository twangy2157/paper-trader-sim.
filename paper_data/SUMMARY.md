# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T01:49:48Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 16. Pools on watchlist: 64.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7031 | 14% | -57.9% | -59 to -56 | -407549 |
| all momentum | 7069 | 14% | -57.7% | -59 to -56 | -408317 |
| control | 7657 | 7% | -18.6% | -19 to -18 | -142970 |
| dip buy | 72 | 28% | -10.2% | -24 to 4 | -739 |
| proven pools | 271 | 25% | -42.3% | -49 to -35 | -11484 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7048, 14%) | -19% (7657, 7%) | -10% (72, 28%) | -42% (271, 25%) |
| wide_sl50_tp100 | -58% (7048, 15%) | -19% (7657, 8%) | -9% (72, 32%) | -43% (271, 25%) |
| sl30_tp50 | -61% (7048, 15%) | -19% (7657, 8%) | -15% (72, 35%) | -43% (271, 26%) |
| sl50_tp50 | -60% (7048, 17%) | -19% (7657, 8%) | -14% (72, 39%) | -43% (271, 27%) |
| no_stop_tp100 | -58% (7048, 15%) | -19% (7657, 8%) | -10% (72, 32%) | -43% (271, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 202831. Outcomes:

- missed_window: 125381
- low_liquidity: 38595
- proven_liquidity_gone: 18239
- no_momentum: 7706
- research_failed: 7039
- simulated failed buy: 2659
- proven_low_volume: 2438
- proven: 273
- proven_price_collapsed_or_parabolic: 268
- proven_no_uptrend: 122
- dip: 73
- research_passed: 38

Warning: 1593 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
