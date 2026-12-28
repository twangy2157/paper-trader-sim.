# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T02:55:30Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 21. Pools on watchlist: 36.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7039 | 14% | -57.9% | -59 to -56 | -407952 |
| all momentum | 7077 | 14% | -57.7% | -59 to -56 | -408720 |
| control | 7662 | 7% | -18.6% | -19 to -18 | -143217 |
| dip buy | 73 | 27% | -10.5% | -24 to 3 | -773 |
| proven pools | 271 | 25% | -42.3% | -49 to -35 | -11484 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7056, 14%) | -19% (7662, 7%) | -11% (73, 27%) | -42% (271, 25%) |
| wide_sl50_tp100 | -58% (7056, 15%) | -19% (7662, 8%) | -9% (73, 32%) | -43% (271, 25%) |
| sl30_tp50 | -60% (7056, 15%) | -19% (7662, 8%) | -15% (73, 34%) | -43% (271, 26%) |
| sl50_tp50 | -60% (7056, 17%) | -19% (7662, 8%) | -15% (73, 38%) | -43% (271, 27%) |
| no_stop_tp100 | -57% (7056, 15%) | -19% (7662, 8%) | -10% (73, 32%) | -43% (271, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 203109. Outcomes:

- missed_window: 125543
- low_liquidity: 38654
- proven_liquidity_gone: 18267
- no_momentum: 7714
- research_failed: 7048
- simulated failed buy: 2666
- proven_low_volume: 2441
- proven: 274
- proven_price_collapsed_or_parabolic: 268
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1595 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
