# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T14:41:48Z. Bankroll cash (research-selected trades): 393.2470205887738. Open positions: 26. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5898 | 14% | -60.6% | -62 to -59 | -357803 |
| all momentum | 5931 | 14% | -60.3% | -62 to -59 | -358409 |
| control | 6595 | 7% | -19.1% | -20 to -18 | -126593 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -918 |
| proven pools | 208 | 25% | -40.6% | -48 to -34 | -8461 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5910, 14%) | -19% (6595, 7%) | -14% (66, 26%) | -41% (208, 25%) |
| wide_sl50_tp100 | -60% (5910, 15%) | -19% (6595, 7%) | -12% (66, 30%) | -41% (208, 25%) |
| sl30_tp50 | -63% (5910, 15%) | -19% (6595, 8%) | -17% (66, 33%) | -41% (208, 25%) |
| sl50_tp50 | -63% (5910, 17%) | -19% (6595, 8%) | -16% (66, 38%) | -41% (208, 25%) |
| no_stop_tp100 | -60% (5910, 15%) | -19% (6595, 7%) | -13% (66, 30%) | -41% (208, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 170497. Outcomes:

- missed_window: 106442
- low_liquidity: 31669
- proven_liquidity_gone: 14768
- no_momentum: 6651
- research_failed: 5911
- simulated failed buy: 2298
- proven_low_volume: 2127
- proven_price_collapsed_or_parabolic: 224
- proven: 208
- proven_no_uptrend: 99
- dip: 67
- research_passed: 33

Warning: 1394 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
