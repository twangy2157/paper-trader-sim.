# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T12:25:42Z. Bankroll cash (research-selected trades): 380.4760972515195. Open positions: 21. Pools on watchlist: 25.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4721 | 13% | -62.6% | -64 to -61 | -296033 |
| all momentum | 4749 | 13% | -62.4% | -64 to -61 | -296653 |
| control | 5525 | 6% | -19.5% | -20 to -18 | -107960 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 164 | 28% | -37.5% | -46 to -29 | -6160 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4728, 13%) | -19% (5525, 6%) | -13% (53, 28%) | -37% (164, 28%) |
| wide_sl50_tp100 | -62% (4728, 14%) | -20% (5525, 7%) | -13% (53, 32%) | -38% (164, 28%) |
| sl30_tp50 | -65% (4728, 15%) | -20% (5525, 7%) | -14% (53, 38%) | -37% (164, 29%) |
| sl50_tp50 | -65% (4728, 16%) | -20% (5525, 8%) | -15% (53, 42%) | -38% (164, 29%) |
| no_stop_tp100 | -62% (4728, 15%) | -20% (5525, 7%) | -13% (53, 32%) | -39% (164, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 144344. Outcomes:

- missed_window: 91739
- low_liquidity: 25738
- proven_liquidity_gone: 12278
- no_momentum: 5579
- research_failed: 4730
- simulated failed buy: 1909
- proven_low_volume: 1850
- proven_price_collapsed_or_parabolic: 193
- proven: 166
- proven_no_uptrend: 81
- dip: 53
- research_passed: 28

Warning: 1180 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
