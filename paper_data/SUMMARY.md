# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-29T06:46:47Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 13. Pools on watchlist: 47.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7183 | 14% | -57.8% | -59 to -56 | -415744 |
| all momentum | 7221 | 14% | -57.6% | -59 to -56 | -416512 |
| control | 7783 | 7% | -18.6% | -19 to -18 | -145783 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 279 | 25% | -42.5% | -49 to -36 | -11891 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7200, 14%) | -19% (7783, 7%) | -11% (74, 27%) | -43% (279, 25%) |
| wide_sl50_tp100 | -57% (7200, 15%) | -19% (7783, 8%) | -8% (74, 32%) | -43% (279, 26%) |
| sl30_tp50 | -60% (7200, 15%) | -19% (7783, 8%) | -15% (74, 34%) | -43% (279, 26%) |
| sl50_tp50 | -60% (7200, 17%) | -19% (7783, 9%) | -14% (74, 39%) | -43% (279, 27%) |
| no_stop_tp100 | -57% (7200, 15%) | -19% (7783, 8%) | -9% (74, 32%) | -43% (279, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 207487. Outcomes:

- missed_window: 128130
- low_liquidity: 39669
- proven_liquidity_gone: 18714
- no_momentum: 7836
- research_failed: 7184
- simulated failed buy: 2707
- proven_low_volume: 2458
- proven: 282
- proven_price_collapsed_or_parabolic: 271
- proven_no_uptrend: 124
- dip: 74
- research_passed: 38

Warning: 1624 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
