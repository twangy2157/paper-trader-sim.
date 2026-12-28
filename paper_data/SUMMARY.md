# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T21:07:00Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 17. Pools on watchlist: 54.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7121 | 14% | -57.8% | -59 to -56 | -412080 |
| all momentum | 7159 | 14% | -57.6% | -59 to -56 | -412848 |
| control | 7749 | 7% | -18.6% | -19 to -18 | -144973 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 278 | 26% | -42.3% | -49 to -36 | -11791 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7138, 14%) | -19% (7749, 7%) | -11% (74, 27%) | -42% (278, 26%) |
| wide_sl50_tp100 | -57% (7138, 15%) | -19% (7749, 8%) | -8% (74, 32%) | -43% (278, 26%) |
| sl30_tp50 | -60% (7138, 15%) | -19% (7749, 8%) | -15% (74, 34%) | -43% (278, 26%) |
| sl50_tp50 | -60% (7138, 17%) | -19% (7749, 8%) | -14% (74, 39%) | -43% (278, 27%) |
| no_stop_tp100 | -57% (7138, 15%) | -19% (7749, 8%) | -9% (74, 32%) | -43% (278, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 206058. Outcomes:

- missed_window: 127299
- low_liquidity: 39330
- proven_liquidity_gone: 18566
- no_momentum: 7803
- research_failed: 7128
- simulated failed buy: 2696
- proven_low_volume: 2454
- proven: 278
- proven_price_collapsed_or_parabolic: 270
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1616 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
