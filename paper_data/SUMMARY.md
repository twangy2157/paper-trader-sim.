# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-07T07:46:58Z. Bankroll cash (research-selected trades): 346.7171027288113. Open positions: 10. Pools on watchlist: 23.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 29 | 28% | -22.4% | -44 to 0 | -653 |
| momentum, not picked | 4786 | 13% | -62.6% | -64 to -61 | -299967 |
| all momentum | 4815 | 13% | -62.3% | -64 to -61 | -300620 |
| control | 5578 | 6% | -19.4% | -20 to -18 | -108765 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 166 | 28% | -38.2% | -46 to -31 | -6360 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4794, 13%) | -19% (5578, 6%) | -13% (53, 28%) | -38% (166, 28%) |
| wide_sl50_tp100 | -62% (4794, 14%) | -20% (5578, 7%) | -13% (53, 32%) | -39% (166, 28%) |
| sl30_tp50 | -65% (4794, 15%) | -20% (5578, 7%) | -14% (53, 38%) | -38% (166, 28%) |
| sl50_tp50 | -65% (4794, 16%) | -20% (5578, 8%) | -15% (53, 42%) | -39% (166, 28%) |
| no_stop_tp100 | -62% (4794, 15%) | -20% (5578, 7%) | -13% (53, 32%) | -40% (166, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 145526. Outcomes:

- missed_window: 92364
- low_liquidity: 26043
- proven_liquidity_gone: 12385
- no_momentum: 5625
- research_failed: 4793
- simulated failed buy: 1927
- proven_low_volume: 1862
- proven_price_collapsed_or_parabolic: 198
- proven: 166
- proven_no_uptrend: 81
- dip: 53
- research_passed: 29

Warning: 1189 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
