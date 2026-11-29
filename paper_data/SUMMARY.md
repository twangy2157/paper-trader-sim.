# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T08:41:01Z. Bankroll cash (research-selected trades): 503.64224587371893. Open positions: 36. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4132 | 12% | -64.6% | -66 to -63 | -267325 |
| all momentum | 4157 | 12% | -64.3% | -66 to -63 | -267822 |
| control | 4930 | 6% | -19.4% | -20 to -18 | -96271 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4136, 12%) | -19% (4930, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4136, 13%) | -20% (4930, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4136, 14%) | -20% (4930, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4136, 15%) | -20% (4930, 8%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4136, 14%) | -20% (4930, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 131065. Outcomes:

- missed_window: 83975
- low_liquidity: 22929
- proven_liquidity_gone: 11200
- no_momentum: 4997
- research_failed: 4145
- simulated failed buy: 1689
- proven_low_volume: 1663
- proven_price_collapsed_or_parabolic: 174
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1042 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
