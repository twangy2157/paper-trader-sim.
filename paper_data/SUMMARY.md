# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-08T03:09:31Z. Bankroll cash (research-selected trades): 346.7171027288113. Open positions: 37. Pools on watchlist: 32.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 29 | 28% | -22.4% | -44 to 0 | -653 |
| momentum, not picked | 4860 | 13% | -62.2% | -64 to -60 | -302830 |
| all momentum | 4889 | 13% | -62.0% | -64 to -60 | -303483 |
| control | 5639 | 6% | -19.4% | -20 to -18 | -110082 |
| dip buy | 54 | 28% | -14.2% | -30 to 3 | -769 |
| proven pools | 168 | 27% | -39.0% | -47 to -31 | -6560 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4868, 13%) | -19% (5639, 6%) | -14% (54, 28%) | -39% (168, 27%) |
| wide_sl50_tp100 | -62% (4868, 14%) | -20% (5639, 7%) | -14% (54, 31%) | -40% (168, 27%) |
| sl30_tp50 | -65% (4868, 15%) | -20% (5639, 7%) | -16% (54, 37%) | -39% (168, 28%) |
| sl50_tp50 | -64% (4868, 16%) | -20% (5639, 8%) | -17% (54, 41%) | -40% (168, 28%) |
| no_stop_tp100 | -62% (4868, 15%) | -20% (5639, 7%) | -14% (54, 31%) | -41% (168, 27%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 146730. Outcomes:

- missed_window: 92964
- low_liquidity: 26338
- proven_liquidity_gone: 12485
- no_momentum: 5699
- research_failed: 4880
- simulated failed buy: 1953
- proven_low_volume: 1878
- proven_price_collapsed_or_parabolic: 200
- proven: 168
- proven_no_uptrend: 81
- dip: 55
- research_passed: 29

Warning: 1203 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
