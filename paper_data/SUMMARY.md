# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-05T02:18:37Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 11. Pools on watchlist: 96.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4541 | 13% | -63.2% | -65 to -61 | -287403 |
| all momentum | 4568 | 13% | -63.0% | -65 to -61 | -287981 |
| control | 5384 | 6% | -19.4% | -20 to -18 | -104868 |
| dip buy | 50 | 28% | -13.7% | -30 to 2 | -686 |
| proven pools | 152 | 30% | -34.6% | -43 to -27 | -5278 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4547, 13%) | -19% (5384, 6%) | -14% (50, 28%) | -35% (152, 30%) |
| wide_sl50_tp100 | -63% (4547, 14%) | -20% (5384, 7%) | -14% (50, 32%) | -36% (152, 30%) |
| sl30_tp50 | -65% (4547, 15%) | -20% (5384, 7%) | -17% (50, 34%) | -35% (152, 30%) |
| sl50_tp50 | -65% (4547, 16%) | -20% (5384, 8%) | -18% (50, 38%) | -36% (152, 30%) |
| no_stop_tp100 | -63% (4547, 14%) | -20% (5384, 7%) | -13% (50, 32%) | -36% (152, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 141196. Outcomes:

- missed_window: 90048
- low_liquidity: 25036
- proven_liquidity_gone: 12001
- no_momentum: 5430
- research_failed: 4545
- simulated failed buy: 1846
- proven_low_volume: 1788
- proven_price_collapsed_or_parabolic: 190
- proven: 156
- proven_no_uptrend: 78
- dip: 51
- research_passed: 27

Warning: 1143 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
