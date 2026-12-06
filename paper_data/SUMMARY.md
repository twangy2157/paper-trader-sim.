# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T21:40:37Z. Bankroll cash (research-selected trades): 280.4760972515195. Open positions: 30. Pools on watchlist: 43.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4736 | 13% | -62.6% | -64 to -61 | -296899 |
| all momentum | 4764 | 13% | -62.4% | -64 to -61 | -297519 |
| control | 5538 | 6% | -19.5% | -20 to -18 | -108230 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 166 | 28% | -38.2% | -46 to -31 | -6360 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4743, 13%) | -19% (5538, 6%) | -13% (53, 28%) | -38% (166, 28%) |
| wide_sl50_tp100 | -62% (4743, 14%) | -20% (5538, 7%) | -13% (53, 32%) | -39% (166, 28%) |
| sl30_tp50 | -65% (4743, 15%) | -20% (5538, 7%) | -14% (53, 38%) | -38% (166, 28%) |
| sl50_tp50 | -65% (4743, 16%) | -20% (5538, 8%) | -15% (53, 42%) | -39% (166, 28%) |
| no_stop_tp100 | -62% (4743, 15%) | -20% (5538, 7%) | -13% (53, 32%) | -40% (166, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 144635. Outcomes:

- missed_window: 91880
- low_liquidity: 25841
- proven_liquidity_gone: 12283
- no_momentum: 5592
- research_failed: 4755
- simulated failed buy: 1912
- proven_low_volume: 1850
- proven_price_collapsed_or_parabolic: 193
- proven: 166
- proven_no_uptrend: 81
- dip: 53
- research_passed: 29

Warning: 1182 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
