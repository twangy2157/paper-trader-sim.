# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T20:25:43Z. Bankroll cash (research-selected trades): 380.4760972515195. Open positions: 16. Pools on watchlist: 36.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4724 | 13% | -62.6% | -64 to -61 | -296046 |
| all momentum | 4752 | 13% | -62.3% | -64 to -61 | -296665 |
| control | 5532 | 6% | -19.5% | -20 to -18 | -108099 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 165 | 28% | -37.8% | -46 to -30 | -6260 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4731, 13%) | -19% (5532, 6%) | -13% (53, 28%) | -38% (165, 28%) |
| wide_sl50_tp100 | -62% (4731, 14%) | -20% (5532, 7%) | -13% (53, 32%) | -39% (165, 28%) |
| sl30_tp50 | -65% (4731, 15%) | -20% (5532, 7%) | -14% (53, 38%) | -38% (165, 28%) |
| sl50_tp50 | -65% (4731, 16%) | -20% (5532, 8%) | -15% (53, 42%) | -39% (165, 28%) |
| no_stop_tp100 | -62% (4731, 15%) | -20% (5532, 7%) | -13% (53, 32%) | -39% (165, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 144423. Outcomes:

- missed_window: 91790
- low_liquidity: 25755
- proven_liquidity_gone: 12283
- no_momentum: 5580
- research_failed: 4735
- simulated failed buy: 1909
- proven_low_volume: 1850
- proven_price_collapsed_or_parabolic: 193
- proven: 166
- proven_no_uptrend: 81
- dip: 53
- research_passed: 28

Warning: 1180 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
