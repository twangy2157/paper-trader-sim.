# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-15T10:05:59Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 9. Pools on watchlist: 33.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5416 | 13% | -61.2% | -63 to -60 | -331793 |
| all momentum | 5447 | 13% | -60.9% | -63 to -59 | -332435 |
| control | 6119 | 7% | -19.4% | -20 to -18 | -119044 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 190 | 25% | -40.4% | -48 to -33 | -7692 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5426, 13%) | -19% (6119, 7%) | -13% (61, 28%) | -40% (190, 25%) |
| wide_sl50_tp100 | -61% (5426, 15%) | -20% (6119, 7%) | -11% (61, 33%) | -41% (190, 26%) |
| sl30_tp50 | -64% (5426, 15%) | -19% (6119, 8%) | -16% (61, 36%) | -40% (190, 26%) |
| sl50_tp50 | -63% (5426, 17%) | -20% (6119, 8%) | -15% (61, 41%) | -41% (190, 26%) |
| no_stop_tp100 | -61% (5426, 15%) | -20% (6119, 7%) | -12% (61, 33%) | -41% (190, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 157454. Outcomes:

- missed_window: 98619
- low_liquidity: 29066
- proven_liquidity_gone: 13461
- no_momentum: 6165
- research_failed: 5423
- simulated failed buy: 2127
- proven_low_volume: 2003
- proven_price_collapsed_or_parabolic: 216
- proven: 190
- proven_no_uptrend: 92
- dip: 61
- research_passed: 31

Warning: 1307 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
