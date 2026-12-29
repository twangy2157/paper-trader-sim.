# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-29T03:08:09Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 20. Pools on watchlist: 49.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7133 | 14% | -57.8% | -59 to -56 | -413027 |
| all momentum | 7171 | 14% | -57.6% | -59 to -56 | -413795 |
| control | 7764 | 7% | -18.6% | -19 to -18 | -145368 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 279 | 25% | -42.5% | -49 to -36 | -11891 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7150, 14%) | -19% (7764, 7%) | -11% (74, 27%) | -43% (279, 25%) |
| wide_sl50_tp100 | -57% (7150, 15%) | -19% (7764, 8%) | -8% (74, 32%) | -43% (279, 26%) |
| sl30_tp50 | -60% (7150, 15%) | -19% (7764, 8%) | -15% (74, 34%) | -43% (279, 26%) |
| sl50_tp50 | -60% (7150, 17%) | -19% (7764, 9%) | -14% (74, 39%) | -43% (279, 27%) |
| no_stop_tp100 | -57% (7150, 15%) | -19% (7764, 8%) | -9% (74, 32%) | -43% (279, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 206619. Outcomes:

- missed_window: 127621
- low_liquidity: 39475
- proven_liquidity_gone: 18624
- no_momentum: 7814
- research_failed: 7147
- simulated failed buy: 2699
- proven_low_volume: 2455
- proven: 279
- proven_price_collapsed_or_parabolic: 271
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1620 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
