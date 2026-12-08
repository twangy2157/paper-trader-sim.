# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-08T02:58:41Z. Bankroll cash (research-selected trades): 346.7171027288113. Open positions: 30. Pools on watchlist: 27.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 29 | 28% | -22.4% | -44 to 0 | -653 |
| momentum, not picked | 4858 | 13% | -62.2% | -64 to -61 | -302821 |
| all momentum | 4887 | 13% | -62.0% | -64 to -60 | -303475 |
| control | 5639 | 6% | -19.4% | -20 to -18 | -110081 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 168 | 27% | -39.0% | -47 to -31 | -6560 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4866, 13%) | -19% (5639, 6%) | -13% (53, 28%) | -39% (168, 27%) |
| wide_sl50_tp100 | -62% (4866, 14%) | -20% (5639, 7%) | -13% (53, 32%) | -40% (168, 27%) |
| sl30_tp50 | -65% (4866, 15%) | -20% (5639, 7%) | -14% (53, 38%) | -39% (168, 28%) |
| sl50_tp50 | -64% (4866, 16%) | -20% (5639, 8%) | -15% (53, 42%) | -40% (168, 28%) |
| no_stop_tp100 | -62% (4866, 15%) | -20% (5639, 7%) | -13% (53, 32%) | -41% (168, 27%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 146706. Outcomes:

- missed_window: 92958
- low_liquidity: 26331
- proven_liquidity_gone: 12485
- no_momentum: 5692
- research_failed: 4877
- simulated failed buy: 1952
- proven_low_volume: 1878
- proven_price_collapsed_or_parabolic: 200
- proven: 168
- proven_no_uptrend: 81
- dip: 55
- research_passed: 29

Warning: 1202 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
