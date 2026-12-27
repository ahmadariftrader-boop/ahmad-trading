# Premium+5 Expanded Cluster — Monthly Table (Overlap + New York Only)

Muhammad ki request 27 Dec 2026 19:35 PKT. **Premium+5** = Premium 6 (GS-050, GS-053, GS-067, GS-128, GS-139, GS-146) + 5 random setups. Original Premium 6 definition waisi hi hai, ye alag expanded cluster hai, alag monitor hoga.

**Random selection:** 200 setups backtest (9–24 Dec) ke top 30 by net R liye gaye. Premium mein se 5 setups top 30 mein thay (GS-050, GS-053, GS-067, GS-139, GS-146); GS-128 top 30 mein nahi tha (−2.25R), is liye baaki 25 setups mein se Python `random.sample` seed **20261227** se 5 randomly chune gaye, koi cherry-picking nahi: **GS-041, GS-066, GS-097, GS-092, GS-101**.

Rules wahi: sirf overlap (18:00–22:00 PKT) + New York (22:00–02:30 PKT), har month $10,000 start, $25 risk, trend filter H1 EMA50, max 2 open, −$50 daily stop, halal close 02:30 PKT, Friday close-out. August/September summer time hai — PKT windows muqablay ke liye same rakhe gaye. December 1–24 Dec.

## Premium+5 (11 setups)

| Measure | August 2026 | September 2026 | October 2026 | November 2026 | December 2026 (1–24) |
|---|---:|---:|---:|---:|---:|
| Trades | 51 | 46 | 38 | 44 | 46 |
| W/L | 16/35 | 15/31 | 18/20 | 18/26 | 23/23 |
| Win % | 31% | 33% | 47% | 41% | 50% |
| Net R | −3.59R | −10.01R | +4.32R | +3.46R | +10.55R |
| Net $ | −$89.88 | −$250.36 | +$107.96 | +$86.54 | +$263.84 |
| Final balance | $9,910.12 | $9,749.64 | $10,107.96 | $10,086.54 | $10,263.84 |
| Growth % | −0.90% | −2.50% | +1.08% | +0.87% | +2.64% |
| Worst day | −$78.06 (11 Aug) | −$80.52 (14 Sep) | −$55.86 (26 Oct) | −$78.25 (23 Nov) | −$58.72 (8 Dec) |
| Max drawdown | $158.75 | $361.99 | $112.71 | $148.44 | $145.36 |
| Overlap $ | −$151.09 | −$98.73 | +$163.57 | +$59.25 | +$350.62 |
| New York $ | +$61.21 | −$151.63 | −$55.61 | +$27.29 | −$86.78 |

## Muqabla Premium 6 se

| Month | Premium 6 trades | Premium 6 net $ | Premium+5 trades | Premium+5 net $ | Farq $ |
|---|---:|---:|---:|---:|---:|
| August | 35 | −$11.60 | 51 | −$89.88 | −$78.28 |
| September | 21 | −$196.68 | 46 | −$250.36 | −$53.68 |
| October | 22 | −$49.08 | 38 | +$107.96 | +$157.04 |
| November | 23 | +$91.19 | 44 | +$86.54 | −$4.65 |
| December (1–24) | 25 | +$489.64 | 46 | +$263.84 | −$225.80 |
| **Kul Aug–Dec** | **126** | **+$323.47** | **225** | **+$118.10** | **−$205.37** |
| **Unseen Aug–Nov** | **101** | **−$166.17** | **179** | **−$145.74** | **+$20.43** |

## Seedha verdict

Premium+5 ne behtari nahi di. Trades takreeban dugnay ho gaye, lekin unseen months (Aug–Nov) mein net sirf $20 behtar hua (−$146 vs −$166), drawdown aur worst days zyada buray hue, aur December ka munafa aadha reh gaya kyun ke zyada trades cap/daily-stop se premium trades ko rokne lageen aur GS-097 December mein −$149 le gaya. GS-092 aur GS-101 ne paanchon months mein ek bhi trade nahi li. Zyada setups = zyada trades, lekin edge nahi barha.

Limitations: wahi engine/definitions, commission model nahi sirf spread kata, kuch setups proxy hain, December in-sample hai (premium aur top-30 dono December data se aaye), samples chhotay hain.
