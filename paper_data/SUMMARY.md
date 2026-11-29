# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T07:37:24Z. Bankroll cash (research-selected trades): 503.64224587371893. Open positions: 25. Pools on watchlist: 43.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4117 | 12% | -64.7% | -66 to -63 | -266628 |
| all momentum | 4142 | 12% | -64.4% | -66 to -63 | -267125 |
| control | 4921 | 6% | -19.4% | -21 to -18 | -96124 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -65% (4121, 12%) | -19% (4921, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4121, 13%) | -20% (4921, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4121, 14%) | -20% (4921, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4121, 15%) | -20% (4921, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4121, 14%) | -20% (4921, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 130887. Outcomes:

- missed_window: 83885
- low_liquidity: 22881
- proven_liquidity_gone: 11200
- no_momentum: 4974
- research_failed: 4133
- simulated failed buy: 1684
- proven_low_volume: 1663
- proven_price_collapsed_or_parabolic: 174
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1040 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
