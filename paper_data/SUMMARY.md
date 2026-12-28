# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T05:59:15Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 12. Pools on watchlist: 30.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7048 | 14% | -57.8% | -59 to -56 | -408344 |
| all momentum | 7086 | 14% | -57.6% | -59 to -56 | -409112 |
| control | 7671 | 7% | -18.6% | -19 to -18 | -143270 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 274 | 26% | -41.9% | -48 to -35 | -11492 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7065, 14%) | -19% (7671, 7%) | -11% (74, 27%) | -42% (274, 26%) |
| wide_sl50_tp100 | -58% (7065, 15%) | -19% (7671, 8%) | -8% (74, 32%) | -42% (274, 26%) |
| sl30_tp50 | -60% (7065, 15%) | -19% (7671, 8%) | -15% (74, 34%) | -42% (274, 26%) |
| sl50_tp50 | -60% (7065, 17%) | -19% (7671, 8%) | -14% (74, 39%) | -43% (274, 27%) |
| no_stop_tp100 | -57% (7065, 15%) | -19% (7671, 8%) | -9% (74, 32%) | -42% (274, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 203298. Outcomes:

- missed_window: 125653
- low_liquidity: 38685
- proven_liquidity_gone: 18300
- no_momentum: 7723
- research_failed: 7051
- simulated failed buy: 2667
- proven_low_volume: 2441
- proven: 275
- proven_price_collapsed_or_parabolic: 269
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1596 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
