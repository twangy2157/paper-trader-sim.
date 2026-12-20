# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T07:28:40Z. Bankroll cash (research-selected trades): 259.2546102404776. Open positions: 17. Pools on watchlist: 27.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 34 | 29% | -18.7% | -40 to 2 | -641 |
| momentum, not picked | 5987 | 14% | -60.4% | -62 to -59 | -362227 |
| all momentum | 6021 | 14% | -60.2% | -62 to -59 | -362868 |
| control | 6703 | 7% | -19.1% | -20 to -18 | -128301 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 211 | 26% | -39.7% | -47 to -32 | -8392 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6000, 14%) | -19% (6703, 7%) | -14% (67, 25%) | -40% (211, 26%) |
| wide_sl50_tp100 | -60% (6000, 15%) | -19% (6703, 7%) | -12% (67, 30%) | -40% (211, 26%) |
| sl30_tp50 | -63% (6000, 15%) | -19% (6703, 8%) | -17% (67, 33%) | -40% (211, 26%) |
| sl50_tp50 | -63% (6000, 17%) | -19% (6703, 8%) | -16% (67, 37%) | -40% (211, 27%) |
| no_stop_tp100 | -60% (6000, 15%) | -19% (6703, 7%) | -13% (67, 30%) | -40% (211, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 172762. Outcomes:

- missed_window: 107601
- low_liquidity: 32231
- proven_liquidity_gone: 15046
- no_momentum: 6753
- research_failed: 5996
- simulated failed buy: 2333
- proven_low_volume: 2157
- proven_price_collapsed_or_parabolic: 230
- proven: 212
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1409 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
