# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-07T13:16:55Z. Bankroll cash (research-selected trades): 346.7171027288113. Open positions: 13. Pools on watchlist: 53.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 29 | 28% | -22.4% | -44 to 0 | -653 |
| momentum, not picked | 4849 | 13% | -62.3% | -64 to -61 | -302488 |
| all momentum | 4878 | 13% | -62.1% | -64 to -60 | -303141 |
| control | 5630 | 7% | -19.4% | -20 to -18 | -109903 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 168 | 27% | -39.0% | -47 to -31 | -6560 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4857, 13%) | -19% (5630, 7%) | -13% (53, 28%) | -39% (168, 27%) |
| wide_sl50_tp100 | -62% (4857, 14%) | -20% (5630, 7%) | -13% (53, 32%) | -40% (168, 27%) |
| sl30_tp50 | -65% (4857, 15%) | -20% (5630, 7%) | -14% (53, 38%) | -39% (168, 28%) |
| sl50_tp50 | -64% (4857, 16%) | -20% (5630, 8%) | -15% (53, 42%) | -40% (168, 28%) |
| no_stop_tp100 | -62% (4857, 15%) | -20% (5630, 7%) | -13% (53, 32%) | -41% (168, 27%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 146489. Outcomes:

- missed_window: 92856
- low_liquidity: 26256
- proven_liquidity_gone: 12485
- no_momentum: 5681
- research_failed: 4855
- simulated failed buy: 1947
- proven_low_volume: 1878
- proven_price_collapsed_or_parabolic: 200
- proven: 168
- proven_no_uptrend: 81
- dip: 53
- research_passed: 29

Warning: 1198 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
