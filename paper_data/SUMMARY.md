# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-05T00:55:11Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 25. Pools on watchlist: 89.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4527 | 13% | -63.1% | -65 to -61 | -286159 |
| all momentum | 4554 | 13% | -62.9% | -65 to -61 | -286737 |
| control | 5370 | 6% | -19.4% | -20 to -18 | -104748 |
| dip buy | 50 | 28% | -13.7% | -30 to 2 | -686 |
| proven pools | 151 | 30% | -34.2% | -42 to -26 | -5178 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4533, 13%) | -19% (5370, 6%) | -14% (50, 28%) | -34% (151, 30%) |
| wide_sl50_tp100 | -63% (4533, 14%) | -20% (5370, 7%) | -14% (50, 32%) | -35% (151, 30%) |
| sl30_tp50 | -65% (4533, 15%) | -20% (5370, 7%) | -17% (50, 34%) | -34% (151, 30%) |
| sl50_tp50 | -65% (4533, 16%) | -20% (5370, 8%) | -18% (50, 38%) | -35% (151, 30%) |
| no_stop_tp100 | -63% (4533, 15%) | -20% (5370, 7%) | -13% (50, 32%) | -36% (151, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 140814. Outcomes:

- missed_window: 89800
- low_liquidity: 24967
- proven_liquidity_gone: 11956
- no_momentum: 5425
- research_failed: 4538
- simulated failed buy: 1845
- proven_low_volume: 1785
- proven_price_collapsed_or_parabolic: 189
- proven: 154
- proven_no_uptrend: 78
- dip: 50
- research_passed: 27

Warning: 1143 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
