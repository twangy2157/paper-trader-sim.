# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T12:41:13Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 18. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5887 | 14% | -60.6% | -62 to -59 | -357087 |
| all momentum | 5920 | 14% | -60.3% | -62 to -59 | -357694 |
| control | 6581 | 7% | -19.1% | -20 to -18 | -126179 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -917 |
| proven pools | 207 | 25% | -40.3% | -48 to -33 | -8361 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5899, 14%) | -19% (6581, 7%) | -14% (66, 26%) | -40% (207, 25%) |
| wide_sl50_tp100 | -60% (5899, 15%) | -19% (6581, 7%) | -12% (66, 30%) | -41% (207, 25%) |
| sl30_tp50 | -63% (5899, 15%) | -19% (6581, 8%) | -17% (66, 33%) | -41% (207, 25%) |
| sl50_tp50 | -63% (5899, 17%) | -19% (6581, 8%) | -16% (66, 38%) | -41% (207, 26%) |
| no_stop_tp100 | -60% (5899, 15%) | -19% (6581, 7%) | -13% (66, 30%) | -41% (207, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 170107. Outcomes:

- missed_window: 106250
- low_liquidity: 31571
- proven_liquidity_gone: 14716
- no_momentum: 6635
- research_failed: 5894
- simulated failed buy: 2289
- proven_low_volume: 2122
- proven_price_collapsed_or_parabolic: 224
- proven: 208
- proven_no_uptrend: 99
- dip: 66
- research_passed: 33

Warning: 1388 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
