# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-01T01:12:59Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 16. Pools on watchlist: 51.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7457 | 14% | -57.4% | -59 to -56 | -428728 |
| all momentum | 7495 | 14% | -57.2% | -59 to -56 | -429496 |
| control | 8069 | 7% | -18.8% | -20 to -18 | -152087 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 297 | 27% | -42.2% | -48 to -36 | -12543 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7474, 14%) | -19% (8069, 7%) | -12% (77, 26%) | -42% (297, 27%) |
| wide_sl50_tp100 | -57% (7474, 15%) | -19% (8069, 8%) | -10% (77, 31%) | -43% (297, 28%) |
| sl30_tp50 | -60% (7474, 16%) | -19% (8069, 8%) | -16% (77, 32%) | -43% (297, 28%) |
| sl50_tp50 | -60% (7474, 17%) | -19% (8069, 8%) | -15% (77, 38%) | -43% (297, 29%) |
| no_stop_tp100 | -57% (7474, 15%) | -19% (8069, 8%) | -10% (77, 31%) | -42% (297, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 220720. Outcomes:

- missed_window: 136857
- low_liquidity: 42315
- proven_liquidity_gone: 19798
- no_momentum: 8119
- research_failed: 7467
- simulated failed buy: 2793
- proven_low_volume: 2546
- proven: 297
- proven_price_collapsed_or_parabolic: 286
- proven_no_uptrend: 127
- dip: 77
- research_passed: 38

Warning: 1676 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
