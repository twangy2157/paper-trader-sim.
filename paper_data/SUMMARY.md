# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T08:12:34Z. Bankroll cash (research-selected trades): 380.4760972515195. Open positions: 36. Pools on watchlist: 32.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4673 | 13% | -62.8% | -65 to -61 | -294032 |
| all momentum | 4701 | 13% | -62.6% | -64 to -61 | -294651 |
| control | 5475 | 6% | -19.5% | -20 to -18 | -107072 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 163 | 28% | -37.1% | -46 to -29 | -6060 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4680, 13%) | -19% (5475, 6%) | -13% (53, 28%) | -37% (163, 28%) |
| wide_sl50_tp100 | -62% (4680, 14%) | -20% (5475, 7%) | -13% (53, 32%) | -38% (163, 28%) |
| sl30_tp50 | -65% (4680, 15%) | -20% (5475, 7%) | -14% (53, 38%) | -37% (163, 29%) |
| sl50_tp50 | -65% (4680, 16%) | -20% (5475, 8%) | -15% (53, 42%) | -38% (163, 29%) |
| no_stop_tp100 | -62% (4680, 15%) | -20% (5475, 7%) | -13% (53, 32%) | -39% (163, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 143520. Outcomes:

- missed_window: 91274
- low_liquidity: 25586
- proven_liquidity_gone: 12196
- no_momentum: 5536
- research_failed: 4692
- simulated failed buy: 1898
- proven_low_volume: 1824
- proven_price_collapsed_or_parabolic: 192
- proven: 163
- proven_no_uptrend: 78
- dip: 53
- research_passed: 28

Warning: 1172 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
