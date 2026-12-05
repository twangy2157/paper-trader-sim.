# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-05T12:45:40Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 20. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4614 | 13% | -63.0% | -65 to -61 | -291093 |
| all momentum | 4641 | 13% | -62.8% | -64 to -61 | -291670 |
| control | 5414 | 6% | -19.4% | -20 to -18 | -105266 |
| dip buy | 51 | 27% | -13.9% | -30 to 3 | -712 |
| proven pools | 157 | 29% | -36.1% | -44 to -28 | -5686 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4620, 13%) | -19% (5414, 6%) | -14% (51, 27%) | -36% (157, 29%) |
| wide_sl50_tp100 | -63% (4620, 14%) | -20% (5414, 7%) | -14% (51, 31%) | -37% (157, 29%) |
| sl30_tp50 | -65% (4620, 15%) | -20% (5414, 7%) | -16% (51, 35%) | -36% (157, 29%) |
| sl50_tp50 | -65% (4620, 16%) | -20% (5414, 8%) | -17% (51, 39%) | -37% (157, 29%) |
| no_stop_tp100 | -63% (4620, 15%) | -20% (5414, 7%) | -13% (51, 31%) | -38% (157, 29%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 142203. Outcomes:

- missed_window: 90563
- low_liquidity: 25269
- proven_liquidity_gone: 12098
- no_momentum: 5469
- research_failed: 4622
- simulated failed buy: 1870
- proven_low_volume: 1808
- proven_price_collapsed_or_parabolic: 190
- proven: 158
- proven_no_uptrend: 78
- dip: 51
- research_passed: 27

Warning: 1157 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
