# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-29T19:40:36Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 15. Pools on watchlist: 77.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7228 | 14% | -57.8% | -59 to -56 | -418162 |
| all momentum | 7266 | 14% | -57.6% | -59 to -56 | -418929 |
| control | 7827 | 7% | -18.6% | -20 to -18 | -146487 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -806 |
| proven pools | 282 | 26% | -42.5% | -49 to -36 | -11996 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7245, 14%) | -19% (7827, 7%) | -11% (74, 27%) | -42% (282, 26%) |
| wide_sl50_tp100 | -57% (7245, 15%) | -19% (7827, 8%) | -8% (74, 32%) | -43% (282, 26%) |
| sl30_tp50 | -60% (7245, 15%) | -19% (7827, 8%) | -15% (74, 34%) | -43% (282, 26%) |
| sl50_tp50 | -60% (7245, 17%) | -19% (7827, 9%) | -14% (74, 39%) | -43% (282, 27%) |
| no_stop_tp100 | -57% (7245, 15%) | -19% (7827, 8%) | -9% (74, 32%) | -43% (282, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 209000. Outcomes:

- missed_window: 129112
- low_liquidity: 39991
- proven_liquidity_gone: 18806
- no_momentum: 7878
- research_failed: 7235
- simulated failed buy: 2718
- proven_low_volume: 2469
- proven: 283
- proven_price_collapsed_or_parabolic: 272
- proven_no_uptrend: 124
- dip: 74
- research_passed: 38

Warning: 1629 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
