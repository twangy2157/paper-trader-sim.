# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-05T07:24:29Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 5. Pools on watchlist: 36.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4544 | 13% | -63.2% | -65 to -61 | -287703 |
| all momentum | 4571 | 13% | -63.0% | -65 to -61 | -288281 |
| control | 5385 | 6% | -19.4% | -20 to -18 | -104874 |
| dip buy | 50 | 28% | -13.7% | -30 to 2 | -686 |
| proven pools | 156 | 29% | -36.3% | -44 to -28 | -5679 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4550, 13%) | -19% (5385, 6%) | -14% (50, 28%) | -36% (156, 29%) |
| wide_sl50_tp100 | -63% (4550, 14%) | -20% (5385, 7%) | -14% (50, 32%) | -37% (156, 29%) |
| sl30_tp50 | -65% (4550, 15%) | -20% (5385, 7%) | -17% (50, 34%) | -36% (156, 29%) |
| sl50_tp50 | -65% (4550, 16%) | -20% (5385, 8%) | -18% (50, 38%) | -37% (156, 29%) |
| no_stop_tp100 | -63% (4550, 14%) | -20% (5385, 7%) | -13% (50, 32%) | -38% (156, 29%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 141299. Outcomes:

- missed_window: 90144
- low_liquidity: 25040
- proven_liquidity_gone: 12002
- no_momentum: 5430
- research_failed: 4547
- simulated failed buy: 1846
- proven_low_volume: 1788
- proven_price_collapsed_or_parabolic: 190
- proven: 156
- proven_no_uptrend: 78
- dip: 51
- research_passed: 27

Warning: 1143 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
