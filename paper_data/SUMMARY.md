# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-07T11:53:11Z. Bankroll cash (research-selected trades): 346.7171027288113. Open positions: 33. Pools on watchlist: 33.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 29 | 28% | -22.4% | -44 to 0 | -653 |
| momentum, not picked | 4833 | 13% | -62.3% | -64 to -61 | -301577 |
| all momentum | 4862 | 13% | -62.1% | -64 to -60 | -302231 |
| control | 5610 | 7% | -19.4% | -20 to -18 | -109426 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 166 | 28% | -38.2% | -46 to -31 | -6360 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4841, 13%) | -19% (5610, 7%) | -13% (53, 28%) | -38% (166, 28%) |
| wide_sl50_tp100 | -62% (4841, 14%) | -20% (5610, 7%) | -13% (53, 32%) | -39% (166, 28%) |
| sl30_tp50 | -65% (4841, 15%) | -20% (5610, 7%) | -14% (53, 38%) | -38% (166, 28%) |
| sl50_tp50 | -64% (4841, 16%) | -20% (5610, 8%) | -15% (53, 42%) | -39% (166, 28%) |
| no_stop_tp100 | -62% (4841, 15%) | -20% (5610, 7%) | -13% (53, 32%) | -40% (166, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 146205. Outcomes:

- missed_window: 92688
- low_liquidity: 26211
- proven_liquidity_gone: 12441
- no_momentum: 5672
- research_failed: 4846
- simulated failed buy: 1944
- proven_low_volume: 1873
- proven_price_collapsed_or_parabolic: 199
- proven: 168
- proven_no_uptrend: 81
- dip: 53
- research_passed: 29

Warning: 1196 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
