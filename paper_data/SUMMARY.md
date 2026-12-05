# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-05T02:09:36Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 12. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4539 | 13% | -63.2% | -65 to -61 | -287205 |
| all momentum | 4566 | 13% | -62.9% | -65 to -61 | -287783 |
| control | 5382 | 6% | -19.4% | -20 to -18 | -104764 |
| dip buy | 50 | 28% | -13.7% | -30 to 2 | -686 |
| proven pools | 152 | 30% | -34.6% | -43 to -27 | -5278 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4545, 13%) | -19% (5382, 6%) | -14% (50, 28%) | -35% (152, 30%) |
| wide_sl50_tp100 | -63% (4545, 14%) | -20% (5382, 7%) | -14% (50, 32%) | -36% (152, 30%) |
| sl30_tp50 | -65% (4545, 15%) | -20% (5382, 7%) | -17% (50, 34%) | -35% (152, 30%) |
| sl50_tp50 | -65% (4545, 16%) | -20% (5382, 8%) | -18% (50, 38%) | -36% (152, 30%) |
| no_stop_tp100 | -63% (4545, 14%) | -20% (5382, 7%) | -13% (50, 32%) | -36% (152, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 141177. Outcomes:

- missed_window: 90041
- low_liquidity: 25031
- proven_liquidity_gone: 11997
- no_momentum: 5429
- research_failed: 4544
- simulated failed buy: 1846
- proven_low_volume: 1788
- proven_price_collapsed_or_parabolic: 190
- proven: 156
- proven_no_uptrend: 78
- dip: 50
- research_passed: 27

Warning: 1143 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
