# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T01:06:10Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 14. Pools on watchlist: 47.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7028 | 14% | -57.9% | -59 to -56 | -407441 |
| all momentum | 7066 | 14% | -57.7% | -59 to -56 | -408209 |
| control | 7650 | 7% | -18.6% | -19 to -18 | -143022 |
| dip buy | 72 | 28% | -10.2% | -24 to 4 | -739 |
| proven pools | 271 | 25% | -42.3% | -49 to -35 | -11484 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7045, 14%) | -19% (7650, 7%) | -10% (72, 28%) | -42% (271, 25%) |
| wide_sl50_tp100 | -58% (7045, 15%) | -19% (7650, 8%) | -9% (72, 32%) | -43% (271, 25%) |
| sl30_tp50 | -61% (7045, 15%) | -19% (7650, 8%) | -15% (72, 35%) | -43% (271, 26%) |
| sl50_tp50 | -60% (7045, 17%) | -19% (7650, 8%) | -14% (72, 39%) | -43% (271, 27%) |
| no_stop_tp100 | -58% (7045, 15%) | -19% (7650, 8%) | -10% (72, 32%) | -43% (271, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 202677. Outcomes:

- missed_window: 125303
- low_liquidity: 38551
- proven_liquidity_gone: 18225
- no_momentum: 7702
- research_failed: 7033
- simulated failed buy: 2656
- proven_low_volume: 2435
- proven: 272
- proven_price_collapsed_or_parabolic: 268
- proven_no_uptrend: 122
- dip: 72
- research_passed: 38

Warning: 1591 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
