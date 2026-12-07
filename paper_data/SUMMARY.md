# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-07T12:57:11Z. Bankroll cash (research-selected trades): 346.7171027288113. Open positions: 14. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 29 | 28% | -22.4% | -44 to 0 | -653 |
| momentum, not picked | 4846 | 13% | -62.3% | -64 to -61 | -302511 |
| all momentum | 4875 | 13% | -62.1% | -64 to -60 | -303164 |
| control | 5628 | 7% | -19.4% | -20 to -18 | -109883 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 168 | 27% | -39.0% | -47 to -31 | -6560 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4854, 13%) | -19% (5628, 7%) | -13% (53, 28%) | -39% (168, 27%) |
| wide_sl50_tp100 | -62% (4854, 14%) | -20% (5628, 7%) | -13% (53, 32%) | -40% (168, 27%) |
| sl30_tp50 | -65% (4854, 15%) | -20% (5628, 7%) | -14% (53, 38%) | -39% (168, 28%) |
| sl50_tp50 | -64% (4854, 16%) | -20% (5628, 8%) | -15% (53, 42%) | -40% (168, 28%) |
| no_stop_tp100 | -62% (4854, 15%) | -20% (5628, 7%) | -13% (53, 32%) | -41% (168, 27%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 146425. Outcomes:

- missed_window: 92825
- low_liquidity: 26241
- proven_liquidity_gone: 12474
- no_momentum: 5679
- research_failed: 4853
- simulated failed buy: 1945
- proven_low_volume: 1877
- proven_price_collapsed_or_parabolic: 200
- proven: 168
- proven_no_uptrend: 81
- dip: 53
- research_passed: 29

Warning: 1197 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
