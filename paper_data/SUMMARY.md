# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T01:14:42Z. Bankroll cash (research-selected trades): 503.64224587371893. Open positions: 12. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4109 | 12% | -64.7% | -66 to -63 | -266115 |
| all momentum | 4134 | 12% | -64.4% | -66 to -63 | -266612 |
| control | 4914 | 6% | -19.5% | -20 to -18 | -96069 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -65% (4113, 12%) | -19% (4914, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4113, 13%) | -20% (4914, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4113, 14%) | -20% (4914, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4113, 15%) | -20% (4914, 8%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4113, 14%) | -20% (4914, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 130701. Outcomes:

- missed_window: 83789
- low_liquidity: 22835
- proven_liquidity_gone: 11191
- no_momentum: 4965
- research_failed: 4114
- simulated failed buy: 1679
- proven_low_volume: 1662
- proven_price_collapsed_or_parabolic: 173
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1036 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
