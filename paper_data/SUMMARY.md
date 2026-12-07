# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-07T09:55:42Z. Bankroll cash (research-selected trades): 346.7171027288113. Open positions: 25. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 29 | 28% | -22.4% | -44 to 0 | -653 |
| momentum, not picked | 4816 | 13% | -62.5% | -64 to -61 | -301361 |
| all momentum | 4845 | 13% | -62.2% | -64 to -61 | -302014 |
| control | 5594 | 7% | -19.4% | -20 to -18 | -108977 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 166 | 28% | -38.2% | -46 to -31 | -6360 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4824, 13%) | -19% (5594, 7%) | -13% (53, 28%) | -38% (166, 28%) |
| wide_sl50_tp100 | -62% (4824, 14%) | -20% (5594, 7%) | -13% (53, 32%) | -39% (166, 28%) |
| sl30_tp50 | -65% (4824, 15%) | -20% (5594, 7%) | -14% (53, 38%) | -38% (166, 28%) |
| sl50_tp50 | -65% (4824, 16%) | -20% (5594, 8%) | -15% (53, 42%) | -39% (166, 28%) |
| no_stop_tp100 | -62% (4824, 15%) | -20% (5594, 7%) | -13% (53, 32%) | -40% (166, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 145858. Outcomes:

- missed_window: 92533
- low_liquidity: 26125
- proven_liquidity_gone: 12395
- no_momentum: 5646
- research_failed: 4831
- simulated failed buy: 1937
- proven_low_volume: 1862
- proven_price_collapsed_or_parabolic: 198
- proven: 168
- proven_no_uptrend: 81
- dip: 53
- research_passed: 29

Warning: 1191 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
